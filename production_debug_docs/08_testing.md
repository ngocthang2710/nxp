# 08 — Testing Strategy

> Internal production guide — Unit, Integration, System, Stress, Fault injection  
> Target: Android Automotive Audio HAL, Kernel Drivers

---

## 1. Unit Test — HAL Layer (GTest)

### Setup

```cpp
// hardware/interfaces/audio/aidl/default/tests/StreamOutTest.cpp
#include <gtest/gtest.h>
#include <gmock/gmock.h>
#include "StreamOut.h"
#include "MockAlsaDevice.h"

class StreamOutTest : public ::testing::Test {
protected:
    void SetUp() override {
        mMockAlsa = std::make_shared<MockAlsaDevice>();
        mStream = std::make_unique<StreamOut>(mMockAlsa, kTestConfig);
    }

    std::shared_ptr<MockAlsaDevice> mMockAlsa;
    std::unique_ptr<StreamOut> mStream;

    static constexpr AudioConfig kTestConfig = {
        .sampleRateHz = 48000,
        .channelMask = AudioChannelLayout::LAYOUT_STEREO,
        .format = AudioFormatDescription{AudioFormatType::PCM, PcmType::INT_16_BIT},
    };
};
```

### Mock ALSA device

```cpp
// MockAlsaDevice.h
class MockAlsaDevice : public IAlsaDevice {
public:
    MOCK_METHOD(int, open, (int card, int device, const pcm_config& config), (override));
    MOCK_METHOD(int, write, (const void* data, size_t bytes), (override));
    MOCK_METHOD(int, close, (), (override));
    MOCK_METHOD(bool, isReady, (), (const, override));
};
```

### Test cases

```cpp
// Test normal write
TEST_F(StreamOutTest, WriteSucceeds) {
    EXPECT_CALL(*mMockAlsa, write(_, 4096)).WillOnce(Return(4096));

    std::vector<uint8_t> data(4096, 0x00);
    int32_t bytesWritten = 0;
    auto status = mStream->write(data, &bytesWritten);

    EXPECT_TRUE(status.isOk());
    EXPECT_EQ(bytesWritten, 4096);
}

// Test ALSA failure → recovery
TEST_F(StreamOutTest, AlsaWriteFailTriggersRecovery) {
    EXPECT_CALL(*mMockAlsa, write(_, _))
        .WillOnce(Return(-EPIPE))  // xrun
        .WillOnce(Return(4096));   // recovery OK

    EXPECT_CALL(*mMockAlsa, open(_, _, _)).WillOnce(Return(0));

    std::vector<uint8_t> data(4096, 0x00);
    int32_t bytesWritten = 0;
    auto status = mStream->write(data, &bytesWritten);

    EXPECT_TRUE(status.isOk());
}

// Test null ALSA device
TEST_F(StreamOutTest, WriteWithNullAlsaReturnsError) {
    auto stream = std::make_unique<StreamOut>(nullptr, kTestConfig);
    std::vector<uint8_t> data(4096);
    int32_t bytesWritten = 0;

    auto status = stream->write(data, &bytesWritten);
    EXPECT_FALSE(status.isOk());
}
```

### Build và chạy

```bash
# Build test binary
m AudioHalUnitTests

# Chạy trên host (nếu mock đủ):
./out/host/linux-x86/bin/AudioHalUnitTests --gtest_filter="StreamOutTest.*"

# Hoặc trên device:
adb push out/target/product/evk95/testcases/AudioHalUnitTests/arm64/ \
  /data/nativetest64/AudioHalUnitTests/
adb shell /data/nativetest64/AudioHalUnitTests/AudioHalUnitTests \
  --gtest_output=xml:/data/results.xml
```

---

## 2. Integration Test — Real Hardware

### ALSA integration test

```bash
#!/system/bin/sh
# test_alsa_integration.sh — chạy trên device

PASS=0; FAIL=0
RESULTS=/data/vendor/test_results.txt

> $RESULTS

# Test 1: Playback TAS5828 (card 2)
echo "=== Test: TAS5828 Playback ===" | tee -a $RESULTS
if tinyplay /sdcard/sine_48k_1s.wav -D 2 -d 0 -p 1024 -n 4; then
    echo "PASS: TAS5828 playback" | tee -a $RESULTS
    PASS=$((PASS+1))
else
    echo "FAIL: TAS5828 playback" | tee -a $RESULTS
    FAIL=$((FAIL+1))
fi

# Test 2: Capture PCM1808 (card 1)
echo "=== Test: PCM1808 Capture ===" | tee -a $RESULTS
timeout 3 tinycap /data/vendor/capture_test.pcm -D 1 -d 0 -c 2 -r 48000 -b 16 -p 1024
CAPTURED=$(stat -c %s /data/vendor/capture_test.pcm 2>/dev/null || echo 0)
if [ $CAPTURED -gt 10000 ]; then
    echo "PASS: PCM1808 capture ($CAPTURED bytes)" | tee -a $RESULTS
    PASS=$((PASS+1))
else
    echo "FAIL: PCM1808 capture (only $CAPTURED bytes)" | tee -a $RESULTS
    FAIL=$((FAIL+1))
fi

# Test 3: BT SCO config (card 0)
echo "=== Test: BT SCO card config ===" | tee -a $RESULTS
BT_RATE=$(cat /proc/asound/card0/pcm0p/info 2>/dev/null | grep rates | awk '{print $2}')
if echo "$BT_RATE" | grep -q "8000\|16000"; then
    echo "PASS: BT SCO rates: $BT_RATE" | tee -a $RESULTS
    PASS=$((PASS+1))
else
    echo "FAIL: BT SCO rates: $BT_RATE" | tee -a $RESULTS
    FAIL=$((FAIL+1))
fi

echo "TOTAL: PASS=$PASS FAIL=$FAIL" | tee -a $RESULTS
[ $FAIL -eq 0 ]
```

---

## 3. System Test — Audio Focus

### Audio focus stress test

```bash
# Gửi audio focus request liên tục từ nhiều app
#!/system/bin/sh

for i in $(seq 1 100); do
    # Request MUSIC focus
    am startservice -n com.test.audiofocus/.FocusService \
      --es usage USAGE_MEDIA --es hint AUDIOFOCUS_GAIN

    sleep 0.2

    # Request NAVIGATION focus (duck MUSIC)
    am startservice -n com.test.audiofocus/.FocusService \
      --es usage USAGE_ASSISTANCE_NAVIGATION_GUIDANCE \
      --es hint AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK

    sleep 0.5

    # Abandon NAVIGATION
    am startservice -n com.test.audiofocus/.FocusService --es action ABANDON

    sleep 0.3

    # Verify MUSIC đã được restore
    FOCUS_STATE=$(dumpsys car_service | grep "MUSIC" | grep -c "GAIN")
    if [ $FOCUS_STATE -ne 1 ]; then
        echo "FAIL at iteration $i: MUSIC focus not restored"
        dumpsys car_service | grep -A10 "AudioFocus" > /data/vendor/focus_fail_$i.txt
    fi
done

echo "Focus stress test complete"
```

### CarAudioService state verification

```bash
# Script verify trạng thái sau mỗi audio event
verify_audio_state() {
    local expected_zone=$1
    local expected_device=$2

    ACTUAL_DEVICE=$(dumpsys audio | grep "device=0x" | head -1 | grep -o "0x[0-9a-f]*")

    if [ "$ACTUAL_DEVICE" = "$expected_device" ]; then
        echo "PASS: device=$ACTUAL_DEVICE"
    else
        echo "FAIL: expected=$expected_device actual=$ACTUAL_DEVICE"
        dumpsys audio > /data/vendor/audio_state_fail.txt
        return 1
    fi
}
```

---

## 4. Stress Test

### 8-hour overnight stress test

```bash
#!/system/bin/sh
# audio_stress_overnight.sh

START_TIME=$(date +%s)
DURATION=$((8 * 3600))  # 8 hours
ITERATION=0
FAILURES=0
LOG=/data/vendor/stress_test.log

echo "Starting overnight stress test at $(date)" > $LOG

while [ $(( $(date +%s) - START_TIME )) -lt $DURATION ]; do
    ITERATION=$((ITERATION + 1))

    # 1. Play 10s audio
    timeout 12 tinyplay /sdcard/test_music.wav -D 2 -d 0 -p 1024 -n 4 2>&1 | \
      grep -v "^$" >> $LOG

    # 2. Check for crashes
    if adb logcat -d | grep -q "FATAL\|tombstone"; then
        echo "[$ITERATION] CRASH DETECTED" >> $LOG
        FAILURES=$((FAILURES + 1))
        # Collect state
        dumpsys audio >> $LOG
        logcat -d -b crash >> $LOG
        # Continue test
    fi

    # 3. Request/abandon focus
    # (simulated bằng setprop triggers hoặc test app)

    # 4. Memory check mỗi 100 iterations
    if [ $((ITERATION % 100)) -eq 0 ]; then
        RSS=$(awk '/VmRSS/{print $2}' \
          /proc/$(pidof android.hardware.audio.core-service)/status 2>/dev/null)
        echo "[$ITERATION] HAL RSS: ${RSS}kB" >> $LOG

        if [ "${RSS:-0}" -gt 102400 ]; then  # 100MB
            echo "[$ITERATION] MEMORY LEAK WARNING: ${RSS}kB" >> $LOG
            FAILURES=$((FAILURES + 1))
        fi
    fi

    sleep 2
done

echo "Stress test complete: $ITERATION iterations, $FAILURES failures" >> $LOG
[ $FAILURES -eq 0 ] && exit 0 || exit 1
```

---

## 5. Fault Injection

### Kernel fault injection

```bash
# Linux kernel có fault injection framework
# CONFIG_FAULT_INJECTION=y
# CONFIG_FAILSLAB=y (slab alloc failures)
# CONFIG_FAIL_PAGE_ALLOC=y

# Inject kmalloc failures (test error paths trong driver)
echo 1 > /sys/kernel/debug/fail_slab/task-filter
echo 100 > /sys/kernel/debug/fail_slab/probability  # 10% fail rate
echo 10 > /sys/kernel/debug/fail_slab/times
echo -1 > /sys/kernel/debug/fail_slab/space

# Chạy test
tinyplay /sdcard/test.wav -D 2 -d 0 &

# Xem driver handle allocation failure đúng không
dmesg | grep -i "sai\|kmalloc\|error\|warning"

# Cleanup
echo 0 > /sys/kernel/debug/fail_slab/times
```

### HAL fault injection

```cpp
// Inject errors vào HAL write để test AudioFlinger recovery
#ifdef ENABLE_FAULT_INJECTION
static std::atomic<int> gFaultCounter{0};
static std::atomic<int> gFaultInterval{0};  // 0 = disabled

ndk::ScopedAStatus StreamOut::write(const std::vector<uint8_t>& data,
                                     int32_t* bytesWritten) {
    if (gFaultInterval > 0 &&
        ++gFaultCounter % gFaultInterval == 0) {
        ALOGW("[FaultInject] Simulating write failure");
        return ndk::ScopedAStatus::fromServiceSpecificError(-EIO);
    }
    // ... normal write
}
#endif
```

```bash
# Kích hoạt fault injection qua sysprop
adb shell setprop vendor.audio.fault_injection.interval 10  # fail mỗi 10 write
# Observe: AudioFlinger phải tự recover, không crash
```

---

## 6. Test Matrix

```
┌─────────────────┬────────────┬──────────────┬──────────────┐
│ Test Type       │ Frequency  │ Duration     │ Blocker?     │
├─────────────────┼────────────┼──────────────┼──────────────┤
│ Unit tests      │ Every MR   │ 10 min       │ YES          │
│ Integration     │ Every MR   │ 30 min       │ YES          │
│ System test     │ Daily      │ 2 hours      │ YES (release)│
│ Stress test     │ Weekly     │ 8 hours      │ YES (release)│
│ Fault injection │ Weekly     │ 1 hour       │ NO (advisory)│
└─────────────────┴────────────┴──────────────┴──────────────┘
```

---

## 7. Testing Checklist

```
Before merge:
[ ] Unit tests pass (gtest)
[ ] No new compiler warnings (-Wall -Werror)
[ ] Static analysis clean (clang-tidy)

Before release:
[ ] Integration test on real hardware (EVK95)
[ ] All 4 ALSA cards tested (play + capture)
[ ] Audio focus stress (100 iterations)
[ ] Memory stable over 2h (no growth > 5MB)
[ ] No ANR in logcat
[ ] Overnight stress test pass (8h, 0 failures)
[ ] Fault injection: error paths handled
[ ] OTA update + audio verify pass
```
