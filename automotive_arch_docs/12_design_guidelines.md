# 12 — Design Guidelines, Anti-Patterns & Best Practices
> Internal Tier-1 Reference | Android Automotive + Embedded Linux
> Senior/Architect level design decisions

---

## 1. System Design Principles for Automotive IVI

### 1.1 Layered Architecture — Non-Negotiable

```
┌───────────────────────────────────────────────┐
│  Rule: Every layer communicates ONLY with     │
│  the layer directly below it.                 │
│                                               │
│  App → Car API → CarService → VHAL → Kernel  │
│                                               │
│  VIOLATION: App calling kernel ioctl directly │
│  VIOLATION: HAL calling CarService Binder     │
└───────────────────────────────────────────────┘
```

### 1.2 Failure Domain Isolation

```
Design rule: HAL crashes must NOT crash system_server

Implementation:
  ✓ Each HAL in its own process (binderized)
  ✓ system_server has DeathRecipient for all HALs
  ✓ CarService reconnects to HAL after death (max 3 retries, backoff)
  ✓ Fallback mode: CarService operates with cached values when HAL dead

// Reconnect pattern in CarService:
private static final int MAX_HAL_RECONNECT = 3;
private int mHalReconnectCount = 0;

private void onHalDied() {
    if (mHalReconnectCount++ < MAX_HAL_RECONNECT) {
        mHandler.postDelayed(this::reconnectHal,
                             1000L * mHalReconnectCount);  // exponential backoff
    } else {
        Log.e(TAG, "HAL reconnect failed — entering safe mode");
        enterSafeMode();
    }
}
```

---

## 2. HAL Design Decisions

### 2.1 AIDL Interface Design Rules

```
Rule 1: Methods must be non-blocking
  HAL methods should return immediately
  Heavy work: use callbacks, not return values
  
  // BAD: blocks until hardware responds
  AudioBuffer read(int frames);  // 10ms+ latency
  
  // GOOD: async
  oneway void startRead(int frames);
  // Client waits on callback:
  void onReadComplete(in AudioBuffer data);

Rule 2: Version your data structures
  Always add new fields at the END of parcelables
  Never remove or reorder existing fields
  Use @nullable for optional new fields (AIDL v3+)
  
  parcelable AudioCapabilities {
    int maxChannels;
    int maxSampleRate;
    // V2 additions:
    @nullable int[] supportedFormats;  // null = unknown (old HAL)
  }

Rule 3: Error codes must be specific
  // BAD:
  void configure(...) throws ServiceSpecificException;
  
  // GOOD:
  enum ConfigureResult {
    OK = 0,
    INVALID_SAMPLE_RATE = 1,
    DEVICE_NOT_AVAILABLE = 2,
    CONCURRENT_STREAM_LIMIT_REACHED = 3,
  }
```

### 2.2 Thread Model for HAL

```
Recommended HAL thread model:

Main Binder Thread Pool (max 8 threads)
  → Control plane: open/close/configure streams
  → Stateless, fast, no blocking

Dedicated Write Thread (RT priority 80, SCHED_FIFO)
  → PCM data plane
  → Single dedicated thread per stream
  → Never shares with binder pool

Event Thread (priority 60, SCHED_OTHER)
  → Monitoring: underruns, device connect/disconnect
  → Sends callbacks to AudioFlinger

// Implementation:
class StreamOutImpl {
    std::thread mWriteThread;
    std::atomic<bool> mRunning{false};
    
    void startWriteThread() {
        mWriteThread = std::thread([this]() {
            struct sched_param param = {.sched_priority = 80};
            pthread_setschedparam(pthread_self(), SCHED_FIFO, &param);
            
            while (mRunning) {
                writeToAlsa();
            }
        });
    }
};
```

---

## 3. SOME/IP Service Design

### 3.1 Service Granularity

```
Rule: One SOME/IP service per logical subsystem, not per signal

// BAD: fine-grained services
ServiceID 0x1001: VehicleSpeed
ServiceID 0x1002: EngineRPM
ServiceID 0x1003: FuelLevel
// → 3x SD overhead, 3x connection overhead

// GOOD: grouped service
ServiceID 0x1000: VehicleDataService
  EventID 0x8001: VehicleSpeed (10Hz)
  EventID 0x8002: EngineRPM (10Hz)
  EventID 0x8003: FuelLevel (1Hz)
// → 1x SD overhead, batched events
```

### 3.2 Event Rate Limits

```
Rate planning for SOME/IP events:
  Safety signals (speed, brake):  10-20Hz max in SOME/IP
  Comfort signals (temp, doors):  1Hz
  Status signals (fuel, range):   0.1Hz (on-change only)
  
// On-change filtering (prevent event flood):
void on_vehicle_speed_update(float new_speed) {
    static float last_speed = -1.0f;
    if (std::abs(new_speed - last_speed) < 0.1f) return;  // 0.1 m/s deadband
    last_speed = new_speed;
    notify_speed_event(new_speed);
}
```

---

## 4. Anti-Patterns — Embedded

### 4.1 The Polling Anti-Pattern

```c
// BAD: busy-wait / polling loop — destroys CPU budget
while (1) {
    uint8_t status = i2c_read_byte(0x4C, REG_STATUS);
    if (status & STATUS_READY) break;
    usleep(1000);  // 1ms poll — 1000 syscalls/second!
}

// GOOD: interrupt-driven with completion
init_completion(&codec_ready);

// IRQ handler (runs when codec is ready):
irqreturn_t codec_ready_irq(int irq, void *dev_id) {
    complete(&codec_ready);
    return IRQ_HANDLED;
}

// In probe/startup:
wait_for_completion_timeout(&codec_ready, msecs_to_jiffies(500));
```

### 4.2 The God Service Anti-Pattern

```java
// BAD: CarAudioService doing everything
class CarAudioService {
    void requestFocus() { ... }
    void setVolume() { ... }
    void routeAudio() { ... }
    void controlAmplifier() { ... }
    void handleBluetooth() { ... }
    void manageDucking() { ... }
    // 10,000 lines, one class
}

// GOOD: Single responsibility
class CarAudioService {
    CarAudioFocusHandler mFocusHandler;     // focus only
    CarVolumeGroup mVolumeGroup;            // volume only
    CarAudioRouter mRouter;                 // routing only
    CarAudioDuckingHandler mDuckingHandler; // ducking only
}
// Each handler is independently testable, replaceable
```

### 4.3 The Synchronous Vehicle Signal Anti-Pattern

```java
// BAD: synchronous VHAL call on audio focus path
void onAudioFocusGrant() {
    // Blocking call to VHAL (can take 50-200ms if ECU busy!)
    mCarPropertyManager.setProperty(
        VehiclePropertyIds.AUDIO_FOCUS_REQUEST, zoneId, gainType);
    // AudioFlinger is waiting — causes glitch!
}

// GOOD: async, non-blocking
void onAudioFocusGrant() {
    CompletableFuture.runAsync(() ->
        mCarPropertyManager.setProperty(
            VehiclePropertyIds.AUDIO_FOCUS_REQUEST, zoneId, gainType),
        mBgExecutor);
    // Return immediately — audio starts without waiting for ECU
}
```

### 4.4 The Magic Number Anti-Pattern

```c
// BAD (common in embedded):
regmap_write(map, 0x34, 0x88);  // ??? what does this do?
i2c_smbus_write_byte_data(client, 0x0B, (rate << 3) | 0x4);

// GOOD:
#define TAS5828_POWER_CTRL_REG     0x34
#define TAS5828_POWER_STATE_PLAY   0x88  // from datasheet p.45

#define PCM1808_MODE_CTRL_REG      0x0B
#define PCM1808_SINGLE_SPEED_MODE  0x04
#define PCM1808_SAMPLING_RATE_SHIFT 3

regmap_write(map, TAS5828_POWER_CTRL_REG, TAS5828_POWER_STATE_PLAY);
i2c_smbus_write_byte_data(client, PCM1808_MODE_CTRL_REG,
    (rate << PCM1808_SAMPLING_RATE_SHIFT) | PCM1808_SINGLE_SPEED_MODE);
```

---

## 5. BSP Best Practices

### 5.1 DTS Organization

```
Recommended structure:
  arch/arm64/boot/dts/<vendor>/
  ├── imx95.dtsi              ← SoC-level (from silicon vendor, don't touch)
  ├── imx95-evk.dtsi          ← EVK board base (OEM customization starts here)
  ├── imx95-evk-audio.dtsi    ← audio subsystem overlay
  ├── imx95-evk-can.dtsi      ← CAN bus overlay
  └── imx95-evk-prod.dts      ← final product DTS, includes above

Rules:
  ✓ One concern per dtsi file
  ✓ Never modify upstream SoC dtsi — use overlay
  ✓ Use &node notation to override, not duplicate
  ✓ All GPIO/pin usage documented with comments
```

### 5.2 Driver Probe Robustness

```c
// Production-grade probe function:
static int codec_probe(struct i2c_client *client) {
    struct codec_priv *priv;
    int ret;
    
    // 1. Allocate with devm — auto-freed on error
    priv = devm_kzalloc(&client->dev, sizeof(*priv), GFP_KERNEL);
    if (!priv) return -ENOMEM;
    
    // 2. Get required resources — use devm_ variants
    priv->reset_gpio = devm_gpiod_get_optional(&client->dev,
                                                "reset", GPIOD_OUT_HIGH);
    if (IS_ERR(priv->reset_gpio))
        return dev_err_probe(&client->dev,
                             PTR_ERR(priv->reset_gpio),
                             "Failed to get reset GPIO\n");
    
    // 3. Deferred probe — let clocks/regulators settle
    priv->mclk = devm_clk_get(&client->dev, "mclk");
    if (IS_ERR(priv->mclk)) {
        if (PTR_ERR(priv->mclk) == -EPROBE_DEFER)
            return -EPROBE_DEFER;  // retry when clock ready
        return dev_err_probe(&client->dev, PTR_ERR(priv->mclk),
                             "Failed to get MCLK\n");
    }
    
    // 4. Initialize regmap (auto handles cache, logging)
    priv->regmap = devm_regmap_init_i2c(client, &codec_regmap_config);
    if (IS_ERR(priv->regmap))
        return PTR_ERR(priv->regmap);
    
    // 5. Verify chip presence BEFORE registering
    ret = codec_check_chip_id(priv);
    if (ret) return ret;  // don't register if wrong chip
    
    // 6. Register with ASoC
    return devm_snd_soc_register_component(&client->dev,
                                           &codec_component,
                                           &codec_dai, 1);
}
```

---

## 6. Large System Design Guidelines

### 6.1 Configuration vs Code

```
Rule: Behavior that changes per vehicle variant MUST be config, not code.

Good examples:
  audio_policy_configuration.xml  — routing topology
  car_audio_configuration.xml     — zones, volume groups
  vsomeip.json                    — SOME/IP service mapping
  device.mk → ro.* properties     — feature flags

Bad examples (found in real projects):
  if (board_variant == "sedan") { route_to_speaker(); }  // in HAL code!
  → Fix: read from config file or build property
```

### 6.2 Versioned Interfaces Between Subsystems

```
Every interface between major subsystems must have:
  1. Version number
  2. Backward compatibility guarantee (N-1 at minimum)
  3. Negotiation mechanism

Example: SOME/IP service version negotiation
  Server declares: service 0x1234, version 2.3
  Client requests: min_version=2.0
  If server < 2.0: client falls back to v1.x behavior
  → No hard coupling between ECU SW versions
```

### 6.3 Observability by Default

```
Every service/HAL should expose:
  1. Health check endpoint (dumpsys output)
  2. Key metrics as system properties or ATRACE
  3. Error counters (reset on request)

// Mandatory dumpsys for audio HAL:
void ModuleImpl::dump(int fd, ...) {
    dprintf(fd, "AudioHAL state:\n");
    dprintf(fd, "  Active streams: %d\n", mActiveStreams.size());
    dprintf(fd, "  Underrun count: %llu\n", mUnderrunCount.load());
    dprintf(fd, "  Last error: %s\n", mLastError.c_str());
    dprintf(fd, "  ALSA card: %d\n", mAlsaCard);
    for (auto& stream : mActiveStreams) {
        stream->dump(fd);
    }
}
```

### 6.4 Testing Strategy

```
Level 1: Unit tests (in-process)
  → Test individual functions with mock HAL
  → Location: module/tests/
  → Run: atest <module>Test

Level 2: VTS (Vendor Test Suite) — HAL interface conformance
  → Verifies HAL implements AIDL contract correctly
  → Run: atest VtsHalAudioTargetTest

Level 3: Integration tests
  → Test CarService ↔ VehicleHAL ↔ SOME/IP
  → Use emulated ECU (vsomeip server mock)

Level 4: HIL (Hardware-in-the-Loop)
  → Real board + real ECU bench
  → Automated test scenarios: ignition cycle, OTA, audio stress

Rule: If it's not tested, it will break in production.
Automotive field issue cost = 100x development cost.
```
