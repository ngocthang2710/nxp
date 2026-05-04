# 04 — AAOS HAL & Vendor NDK

> **Scope:** Treble HAL init → VHAL (CAN/LIN mapping) → Audio Control HAL (ALSA nodes).  
> Source: `hardware/interfaces/`, `packages/services/Car/`, `frameworks/av/`.

---

## 1. Treble HAL Architecture — Khởi Tạo

### HAL Process Model

```
init.rc:
    service android.hardware.audio.core-service /vendor/bin/hw/android.hardware.audio.core-service
        class hal
        user audioserver
        group audio
        onrestart restart audioserver

    service android.hardware.automotive.vehicle-default-service \
              /vendor/bin/hw/android.hardware.automotive.vehicle-default-service
        class hal
        user vehicle_network
        group vehicle_network inet
```

**HAL service registration (AIDL, Android 13+):**
```cpp
// Ví dụ Audio HAL AIDL service main():
// hardware/interfaces/audio/aidl/default/AudioService.cpp (reference impl)
int main() {
    // 1. Configure binder thread pool
    ABinderProcess_setThreadPoolMaxThreadCount(16);
    ABinderProcess_startThreadPool();
    
    // 2. Create HAL implementation
    auto module = ndk::SharedRefBase::make<ModuleDefault>();
    
    // 3. Register với servicemanager
    const std::string instance = std::string(IModule::descriptor) + "/default";
    binder_status_t status = AServiceManager_addService(
        module->asBinder().get(), instance.c_str());
    
    // 4. Join thread pool (block forever)
    ABinderProcess_joinThreadPool();
    return EXIT_FAILURE;
}
```

### VINTF & Compatibility Matrix

```xml
<!-- /vendor/etc/vintf/manifest.xml -->
<manifest version="2.0" type="device">
    <!-- AIDL VHAL -->
    <hal format="aidl">
        <name>android.hardware.automotive.vehicle</name>
        <version>3</version>
        <fqname>IVehicle/default</fqname>
    </hal>
    
    <!-- AIDL Audio HAL -->
    <hal format="aidl">
        <name>android.hardware.audio.core</name>
        <version>1</version>
        <fqname>IModule/default</fqname>
        <fqname>IConfig/default</fqname>
    </hal>
    
    <!-- AIDL Audio Control HAL (Automotive) -->
    <hal format="aidl">
        <name>android.hardware.automotive.audiocontrol</name>
        <version>2</version>
        <fqname>IAudioControl/default</fqname>
    </hal>
</manifest>

<!-- /system/etc/vintf/compatibility_matrix.device.xml -->
<!-- Framework side declares what it requires -->
```

---

## 2. Vehicle HAL (VHAL)

### Architecture Overview

```
CarService (Java)
    └─► ICarImpl → CarPropertyService
            └─► VehicleHal (Java wrapper)
                    └─► IVehicle AIDL interface
                            └─► VHAL HAL process
                                    ├─► FakeVehicleHardware (emulated)
                                    └─► RealVehicleHardware → CAN/LIN/SOME-IP
```

### AIDL Interface Core

```java
// hardware/interfaces/automotive/vehicle/aidl/android/hardware/automotive/vehicle/IVehicle.aidl
interface IVehicle {
    // Get single property value (async callback pattern)
    void getValues(IVehicleCallback callback, in GetValueRequests requests);
    
    // Set property values
    void setValues(IVehicleCallback callback, in SetValueRequests requests);
    
    // Subscribe to property change events
    void subscribe(IVehicleCallback callback, in SubscribeOptions[] options, int maxSharedMemoryFileCount);
    void unsubscribe(IVehicleCallback callback, in int[] propIds);
    
    // Get all supported properties
    VehiclePropConfigs getAllPropConfigs();
}
```

### CAN Bus Mapping trong VHAL

**CAN → VehicleProperty mapping pattern:**
```cpp
// packages/services/Car/cpp/vhal/fake_vehicle_hardware/FakeVehicleHardware.cpp
// hoặc vendor implementation:
// vendor/$(OEM)/$(DEVICE)/vhal/src/VehicleHardwareImpl.cpp

// Ví dụ map CAN frame → VHAL property:
// CAN ID 0x3B3 → VehicleProperty::HVAC_FAN_SPEED

void VehicleHardwareImpl::handleCanFrame(const can_frame& frame) {
    switch (frame.can_id) {
    case 0x3B3:   // HVAC status frame
        {
            int fanSpeed = (frame.data[0] >> 4) & 0x0F;
            // Map raw value to VHAL range [1..7]
            VehiclePropValue prop;
            prop.prop = toInt(VehicleProperty::HVAC_FAN_SPEED);
            prop.areaId = toInt(VehicleAreaSeat::ROW_1_LEFT);
            prop.value.int32Values.push_back(fanSpeed);
            
            // Notify CarPropertyService
            onPropertyEvent_(std::vector<std::unique_ptr<VehiclePropValue>>{
                std::make_unique<VehiclePropValue>(prop)});
        }
        break;
    case 0x201:   // Vehicle speed
        // ...
    }
}
```

**SocketCAN kernel integration:**
```c
// CAN bus trong kernel:
// drivers/net/can/rcar/rcar_canfd.c (R-Car H3)
// drivers/net/can/flexcan/flexcan-core.c (i.MX95)

// Userspace VHAL đọc CAN qua libsocketcan hoặc raw socket:
int can_fd = socket(PF_CAN, SOCK_RAW, CAN_RAW);
struct ifreq ifr;
strcpy(ifr.ifr_name, "can0");
ioctl(can_fd, SIOCGIFINDEX, &ifr);
struct sockaddr_can addr = {
    .can_family = AF_CAN,
    .can_ifindex = ifr.ifr_ifindex,
};
bind(can_fd, (struct sockaddr*)&addr, sizeof(addr));
// Sau đó read() / write() để nhận/gửi CAN frames
```

**R-Car H3 CAN specifics:**
```
# R-Car H3 CANFD controller:
# - 8 channels CANFD (rcar_canfd.c)
# - DT node: canfd@e66c0000
# - Clock: CANFD ref clock từ CPG (Clock Pulse Generator)
# - DT: arch/arm64/boot/dts/renesas/r8a77951.dtsi → &canfd node

# Typical automotive mapping (R-Car H3):
can0 → CAN-H/CAN-L to Body ECU
can1 → Powertrain CAN bus
can2 → ADAS/Safety bus
```

**i.MX95 CANFD specifics:**
```
# i.MX95 FlexCAN (flexcan.c):
# - 3x FlexCAN instances
# - DT: flexcan@443a0000, flexcan@443b0000, flexcan@443c0000
# - Clock: ipg_clk từ CCM (Clock Controller Module)
```

---

## 3. Audio Control HAL (Automotive)

### Interface Hierarchy

```
IAudioControl (AIDL) — android.hardware.automotive.audiocontrol
├── onAudioFocusChange(usage, zoneId, focusChange)  ← deprecated in v2
├── audioFocusRequest(focusRequest)                  ← v2
├── onDevicesToDuckChange(duckingInfo[])              ← ducking control
├── onDevicesToMuteChange(mutingInfo[])               ← mute control
└── registerFocusListener(IFocusListener)
```

**IAudioControl AIDL definition:**
```java
// hardware/interfaces/automotive/audiocontrol/aidl/
// android/hardware/automotive/audiocontrol/IAudioControl.aidl
interface IAudioControl {
    // v1 (deprecated): direct focus notification
    oneway void onAudioFocusChange(in String usage, in int zoneId,
                                   in AudioFocusChange focusChange);
    
    // v2: full focus request with callback
    void audioFocusRequest(in AudioFocusRequest request,
                           in IFocusListener focusListener);
    
    // Ducking (volume reduction for secondary audio)
    oneway void onDevicesToDuckChange(in DuckingInfo[] duckingInfos);
    
    // Muting
    oneway void onDevicesToMuteChange(in MutingInfo[] mutingInfos);
    
    // HAL-initiated focus (e.g., emergency tone)
    void registerFocusListener(in IFocusListener listener);
}
```

### Luồng Từ CarAudioService → Audio Control HAL → ALSA

```
CarAudioService.requestAudioFocus()
    │
    ▼
CarAudioFocus.evaluateRequest()
    │
    ▼
CarAudioService.notifyAudioFocusChange()
    │
    ▼ AIDL call
AudioControlWrapper.onAudioFocusChange(usage, zoneId, focusChange)
    │  [packages/services/Car/service/src/com/android/car/audio/]
    │  [AudioControlWrapperAidl.java → IAudioControl proxy]
    │
    ▼ crosses to HAL process
AudioControlHAL::onAudioFocusChange(usage, zoneId, focusChange)
    │  [vendor implementation]
    │
    ▼
VolumeManager::setVolume(stream, volume) hoặc
MixerControl::setMixerPath(path, enable)
    │
    ▼ tinyalsa
mixer_ctl_set_value(mixer, ctl_name, value)
    │  [external/tinyalsa/src/mixer.c]
    │  → ioctl(mixer_fd, SNDRV_CTL_IOCTL_ELEM_WRITE, ...)
    │
    ▼ ALSA kernel
snd_ctl_ioctl() [sound/core/control.c]
    └─► kctl->put() [codec driver kcontrol]
```

**Concrete ALSA node mapping (bảng của bạn):**
```cpp
// Vendor AudioControl HAL cho i.MX95 custom board:
// pcmC0D0 → BT SCO
// pcmC1D0 → PCM1808 mic input
// pcmC2D0 → TAS5828 speaker output  ← primary output
// pcmC3D0 → TEF6657A radio tuner

// AudioPolicyManager routing:
// AUDIO_DEVICE_OUT_BUS → maps via audio_policy_configuration.xml:
//   devicePort tagName="BUS0_MEDIA_OUT" → card 2, device 0
//   devicePort tagName="BUS1_CALL_OUT"  → card 0, device 0 (BT SCO)

// Mixer setup cho TAS5828 (pcmC2D0):
struct mixer* mixer = mixer_open(2);  // card 2
struct mixer_ctl* vol_ctl = mixer_get_ctl_by_name(mixer, "Speaker Volume");
mixer_ctl_set_value(vol_ctl, 0, 80);  // 0dB = 80 (TAS5828 register mapping)
```

### Audio HAL Init → ALSA Deep Dive

```cpp
// Vendor IModule implementation (AIDL Audio HAL):
// device/nxp/imx95_evk/audio/AudioHAL/Module.cpp (vendor path)

ndk::ScopedAStatus ModuleImpl::openOutputStream(
    const OpenOutputStreamArguments& args,
    OpenOutputStreamReturn* ret)
{
    // 1. Validate port config
    auto port_config = findPortConfig(args.portConfigId);
    
    // 2. Map to ALSA card/device
    // Lookup trong audio_ports_config (từ audio_policy_configuration.xml):
    // port tagName="BUS0_MEDIA_OUT" → card=2, device=0 (TAS5828)
    AlsaDevice alsa_dev = getAlsaDevice(port_config);
    
    // 3. Open PCM via tinyalsa
    struct pcm_config config = {
        .channels = 2,
        .rate = 48000,
        .period_size = 1024,
        .period_count = 4,
        .format = PCM_FORMAT_S16_LE,
        .start_threshold = 0,
        .stop_threshold = 0,
        .silence_threshold = 0,
    };
    struct pcm* pcm_handle = pcm_open(alsa_dev.card, alsa_dev.device,
                                       PCM_OUT, &config);
    
    // 4. Create StreamOut AIDL object
    auto stream_out = ndk::SharedRefBase::make<StreamOutImpl>(pcm_handle, config);
    ret->stream = stream_out;
    
    return ndk::ScopedAStatus::ok();
}
```

**`StreamOutImpl::write()` → PCM data path:**
```cpp
// Vendor StreamOut::write() implementation:
ndk::ScopedAStatus StreamOutImpl::write(
    const std::vector<uint8_t>& data, int64_t* written)
{
    // Direct write to kernel ALSA via tinyalsa:
    int ret = pcm_write(pcm_handle_, data.data(), data.size());
    // pcm_write → write(pcm_fd, data, size)
    // → kernel: snd_pcm_write() [sound/core/pcm_lib.c]
    //   → snd_pcm_lib_write1()
    //     → copy_from_iter() → DMA transfer via SDMA/EDMA
    
    *written = (ret == 0) ? data.size() : 0;
    return ndk::ScopedAStatus::ok();
}
```

---

## 4. AudioFlinger → HAL Interface

### AudioFlinger PlaybackThread → HAL

```cpp
// frameworks/av/services/audioflinger/PlaybackTracks.h
// frameworks/av/services/audioflinger/Threads.cpp

// MixerThread::threadLoop():
void MixerThread::threadLoop_write() {
    // 1. Mix all active AudioTracks into mSinkBuffer
    mAudioMixer->process();
    
    // 2. Write to HAL via DeviceHalInterface:
    mOutput->write(mSinkBuffer, mNormalFrameCount * mFrameSize, written);
    // mOutput → DeviceHalAidl (Android 13+)
    //         → DeviceHalHidl (Android 11-12)
}

// frameworks/av/media/libaudiohal/impl/DeviceHalAidl.cpp
status_t DeviceHalAidl::createAudioPatch(
    unsigned int num_sources,
    const struct audio_port_config *sources,
    unsigned int num_sinks,
    const struct audio_port_config *sinks,
    audio_patch_handle_t *patch)
{
    // Translate struct audio_port_config → AIDL AudioPatch
    // Call IModule::setAudioPatch() via AIDL
    // This is where ro.android.car.audio.enableaudiopatch matters:
    // CarAudioService.setPortGain() → AudioManager.setAudioPortGain()
    //   → AudioPolicyManager.setAudioPortConfig()
    //     → AudioFlinger.setAudioPortConfig()
    //       → DeviceHalAidl.setAudioPortConfig()
    //         → IModule::setAudioPortConfig() AIDL
}
```

---

## 5. Source Code Quick Reference

```
# VHAL
hardware/interfaces/automotive/vehicle/aidl/
├── android/hardware/automotive/vehicle/IVehicle.aidl
└── android/hardware/automotive/vehicle/VehicleProperty.aidl

packages/services/Car/cpp/vhal/
└── fake_vehicle_hardware/FakeVehicleHardware.cpp

# Audio Control HAL
hardware/interfaces/automotive/audiocontrol/aidl/
└── android/hardware/automotive/audiocontrol/IAudioControl.aidl

packages/services/Car/service/src/com/android/car/audio/
├── CarAudioService.java
├── AudioControlWrapperAidl.java    ← calls IAudioControl
└── CarAudioFocus.java

# Audio HAL (AIDL)
hardware/interfaces/audio/aidl/
└── android/hardware/audio/core/IModule.aidl

frameworks/av/media/libaudiohal/impl/
├── DeviceHalAidl.cpp               ← AudioFlinger ↔ AIDL HAL bridge
└── StreamHalAidl.cpp

# tinyalsa
external/tinyalsa/src/
├── pcm.c                           ← pcm_open(), pcm_write()
└── mixer.c                         ← mixer_open(), mixer_ctl_set_value()

# Kernel ALSA
sound/core/
├── pcm.c                           ← snd_pcm_open()
├── pcm_lib.c                       ← snd_pcm_write(), DMA handling
└── control.c                       ← snd_ctl_ioctl()
```
