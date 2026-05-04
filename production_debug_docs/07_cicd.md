# 07 — CI/CD cho Embedded + Android Automotive

> Internal production guide — Build pipeline, incremental build, test automation  
> Target: AOSP build system, NXP i.MX95

---

## 1. AOSP Build Pipeline

### Cấu trúc CI pipeline

```
┌──────────────────────────────────────────────────────────┐
│  GitLab CI / Jenkins Pipeline                            │
│                                                           │
│  Trigger: merge request → main/develop branch            │
│                                                           │
│  Stage 1: STATIC ANALYSIS (5 min)                        │
│    - clang-tidy cho HAL code                             │
│    - checkpatch.pl cho kernel patches                    │
│                                                           │
│  Stage 2: BUILD (40-90 min)                              │
│    - AOSP full build (first time)                        │
│    - Incremental build (sau lần đầu: 5-15 min)          │
│                                                           │
│  Stage 3: UNIT TESTS (10 min)                            │
│    - HAL unit tests (gtest)                              │
│    - Kernel module tests                                 │
│                                                           │
│  Stage 4: INTEGRATION TEST (30 min, nếu có hardware)    │
│    - Deploy to EVK95 via fastboot                        │
│    - Audio smoke tests                                   │
│    - ANR/crash detection                                 │
│                                                           │
│  Stage 5: ARTIFACT PUBLISH                               │
│    - Upload images to artifact store                     │
│    - Tag build                                           │
└──────────────────────────────────────────────────────────┘
```

### GitLab CI config mẫu

```yaml
# .gitlab-ci.yml

variables:
  PRODUCT: evk95
  TARGET: aosp_evk95-eng
  ARTIFACT_DIR: $CI_PROJECT_DIR/artifacts
  OUT_DIR: /build/out  # shared build cache NFS mount

stages:
  - lint
  - build
  - test
  - deploy

# ─────────────── STAGE 1: LINT ───────────────
clang_tidy:
  stage: lint
  image: aosp-builder:latest
  script:
    - cd $ANDROID_BUILD_TOP
    - python3 run-clang-tidy.py -p out/compile_commands.json \
        hardware/interfaces/audio/aidl/default/ \
        vendor/nxp/evk95/audio/
  rules:
    - changes:
        - hardware/interfaces/audio/**/*
        - vendor/nxp/evk95/audio/**/*

kernel_checkpatch:
  stage: lint
  script:
    - cd kernel/
    - git diff origin/main...HEAD | ./scripts/checkpatch.pl --no-tree -

# ─────────────── STAGE 2: BUILD ───────────────
build_aosp:
  stage: build
  tags:
    - high-mem-builder  # 128GB RAM runner
  script:
    - source build/envsetup.sh
    - lunch $TARGET
    - make -j$(nproc) 2>&1 | tee $ARTIFACT_DIR/build.log
    - |
      if [ ${PIPESTATUS[0]} -ne 0 ]; then
        echo "BUILD FAILED"
        grep "error:" $ARTIFACT_DIR/build.log | tail -30
        exit 1
      fi
  artifacts:
    paths:
      - artifacts/build.log
    expire_in: 7 days
  cache:
    key: aosp-build-cache
    paths:
      - out/  # cache build output (ccache)

# ─────────────── STAGE 3: UNIT TEST ───────────────
hal_unit_tests:
  stage: test
  needs: ["build_aosp"]
  script:
    - adb -s $DEVICE_SERIAL wait-for-device
    - adb push out/target/product/evk95/testcases/AudioHalUnitTest/ /data/nativetest64/
    - adb shell /data/nativetest64/AudioHalUnitTest/AudioHalUnitTest \
        --gtest_output=xml:/data/test_results.xml
    - adb pull /data/test_results.xml artifacts/
  artifacts:
    reports:
      junit: artifacts/test_results.xml

# ─────────────── STAGE 4: SMOKE TEST ───────────────
audio_smoke_test:
  stage: test
  needs: ["build_aosp"]
  script:
    - ./scripts/flash_evk95.sh $DEVICE_SERIAL
    - sleep 60  # chờ boot
    - ./scripts/audio_smoke_test.sh $DEVICE_SERIAL
  artifacts:
    paths:
      - artifacts/audio_smoke_*.log
```

---

## 2. Incremental Build — Chỉ Rebuild Module Thay Đổi

### Rebuild chỉ Audio HAL

```bash
# Incremental build — chỉ HAL
source build/envsetup.sh
lunch aosp_evk95-eng

# Chỉ build 1 module (nhanh nhất)
m android.hardware.audio.core-service

# Hoặc target cụ thể
m android.hardware.audio.core-impl  # chỉ .so
m snd_soc_fsl_sai                   # chỉ kernel module

# Push lên device (không cần full flash)
adb remount
adb push out/target/product/evk95/vendor/bin/hw/android.hardware.audio.core-service \
  /vendor/bin/hw/
adb shell setprop ctl.restart android.hardware.audio.core-service
```

### ccache — tăng tốc rebuild

```bash
# Enable ccache
export USE_CCACHE=1
export CCACHE_EXEC=$(which ccache)
ccache -M 50G  # 50GB cache

# Verify ccache hoạt động
ccache -s
# Cache hit rate: 85%  ← tốt
# Cache miss: 15%

# Trong Docker/CI container:
docker run -v /ccache:/ccache \
  -e CCACHE_DIR=/ccache \
  -e USE_CCACHE=1 \
  aosp-builder:latest \
  make -j16 android.hardware.audio.core-service
```

---

## 3. Artifact Management

### Version tagging

```bash
# Sau successful build, tag image
BUILD_ID="${CI_PIPELINE_ID}_${CI_COMMIT_SHORT_SHA}"
ARTIFACT_NAME="evk95_audio_${BUILD_ID}"

# Tạo manifest
cat > $ARTIFACT_DIR/manifest.json << EOF
{
  "build_id": "${BUILD_ID}",
  "commit": "${CI_COMMIT_SHA}",
  "branch": "${CI_COMMIT_BRANCH}",
  "timestamp": "$(date -u +%Y-%m-%dT%H:%M:%SZ)",
  "aosp_version": "15",
  "hal_version": "$(cat vendor/nxp/evk95/audio/version.txt)",
  "kernel_version": "$(make -C kernel kernelversion 2>/dev/null)"
}
EOF

# Upload artifacts
aws s3 cp artifacts/ s3://builds-bucket/evk95/${BUILD_ID}/ --recursive
```

### Artifact retention policy

```
- main branch builds:     90 ngày
- develop branch builds:  30 ngày
- feature branch builds:  7 ngày
- Release tags:           permanent

Script cleanup (chạy hàng ngày):
```

```bash
#!/bin/bash
# scripts/cleanup_artifacts.sh
BUCKET="s3://builds-bucket/evk95"
DAYS_TO_KEEP=30

aws s3 ls $BUCKET/ | while read line; do
    build_date=$(echo $line | awk '{print $1}')
    build_path=$(echo $line | awk '{print $4}')

    age=$(( ($(date +%s) - $(date -d $build_date +%s)) / 86400 ))

    if [ $age -gt $DAYS_TO_KEEP ]; then
        echo "Deleting old artifact: $build_path (${age}d old)"
        aws s3 rm $BUCKET/$build_path --recursive
    fi
done
```

---

## 4. Test Automation

### Audio smoke test script

```bash
#!/system/bin/sh
# scripts/audio_smoke_test.sh — chạy trên device sau boot

DEVICE=$1
PASS=0
FAIL=0

run_test() {
    local name=$1
    local cmd=$2
    if eval "$cmd" > /dev/null 2>&1; then
        echo "PASS: $name"
        PASS=$((PASS + 1))
    else
        echo "FAIL: $name"
        FAIL=$((FAIL + 1))
    fi
}

# 1. ALSA cards
run_test "4 ALSA cards present" \
  "[ \$(adb -s $DEVICE shell cat /proc/asound/cards | wc -l) -ge 4 ]"

# 2. Audio HAL
run_test "Audio HAL alive" \
  "adb -s $DEVICE shell service check android.hardware.audio.core.IConfig/default | grep -q found"

# 3. Playback test per card
for card in 0 1 2 3; do
    run_test "tinyplay card $card" \
      "adb -s $DEVICE shell tinyplay /sdcard/test_1s.wav -D $card -d 0 -p 1024 2>&1 | grep -qv error"
done

# 4. AudioFlinger running
run_test "AudioFlinger alive" \
  "adb -s $DEVICE shell service check media.audio_flinger | grep -q found"

# 5. No crash in logcat
CRASH_COUNT=$(adb -s $DEVICE logcat -d | grep -c "FATAL\|SIGSEGV\|tombstone" || echo 0)
run_test "No crashes in logcat" "[ $CRASH_COUNT -eq 0 ]"

echo "Results: PASS=$PASS FAIL=$FAIL"
[ $FAIL -eq 0 ] && exit 0 || exit 1
```

### Kernel test (kunit integration)

```bash
# Chạy KUnit tests cho audio drivers
adb shell "echo 'audio_sai_test' > /sys/kernel/debug/kunit/run_test"
adb shell cat /sys/kernel/debug/kunit/results

# Mẫu output:
# KTAP version 1
# # Subtest: fsl_sai_test
# ok 1 - fsl_sai_hw_params_valid_rate
# ok 2 - fsl_sai_hw_params_invalid_channels
# not ok 3 - fsl_sai_dma_alloc_recovery  ← test fail!
# 1..3
# # Subtest: fsl_sai_test: 2 passed, 1 failed
```

---

## 5. CI/CD Best Practices cho Embedded

```
[ ] 1. Build:
        [ ] ccache bắt buộc (50-70% thời gian build)
        [ ] Incremental build cho dev branch
        [ ] Full clean build cho main/release
        [ ] Build với -Werror để catch warning

[ ] 2. Test:
        [ ] Unit test KHÔNG cần hardware (mock ALSA)
        [ ] Integration test trên real hardware (EVK95 farm)
        [ ] Nightly stress test (8h overnight)
        [ ] Fail fast: lint → unit → integration

[ ] 3. Artifacts:
        [ ] JSON manifest với commit + version
        [ ] Checksum (SHA256) cho mỗi image
        [ ] Retention policy tự động

[ ] 4. Rollout:
        [ ] Deploy tự động lên dev boards
        [ ] Manual approval cho staging/production
        [ ] Smoke test tự động sau deploy

[ ] 5. Anti-patterns:
        [ ] KHÔNG commit trực tiếp vào main
        [ ] KHÔNG skip unit tests khi "urgent fix"
        [ ] KHÔNG archive artifacts không có manifest
```
