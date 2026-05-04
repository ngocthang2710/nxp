# 06 — Security: TrustZone, SELinux, Secure Boot, Binder Security
> Internal Tier-1 Reference | Android Automotive
> Production security design for IVI/ECU

---

## 1. Secure Boot Chain

```
Power ON
   │
   ▼
BootROM (immutable, on-chip)
   │  verifies signature of →
   ▼
SPL / BL2 (in OCRAM)
   │  signature verified by BootROM public key (fused)
   │  verifies →
   ▼
ATF BL31 + OP-TEE OS (TrustZone setup)
   │  loads Secure OS into secure world
   │  then hands off to →
   ▼
U-Boot (EL2 or EL1)
   │  FIT image: kernel + dtb + ramdisk
   │  signature verified by U-Boot public key (stored in U-Boot)
   │  AVB2.0: hash of each partition verified
   │  verifies →
   ▼
Linux Kernel + Android Verified Boot
   │  dm-verity on /system, /vendor, /product
   │  Keymaster HAL ← TrustZone
   ▼
Android (in Normal World, EL0/EL1)
```

**AVB2.0 on i.MX95**
```bash
# Check AVB state:
adb shell avbctl get-ab-suffix
adb shell avbctl verify

# U-Boot commands for verification:
# avb init 0; avb verify
# Partitions: vbmeta, vbmeta_system, boot, vendor_boot, system, vendor

# Key enrollment:
fastboot flash avb_custom_key oem_key.avbpubkey
# Fuse key with:
# imx_hab_tool (NXP HAB) or
# Renesas: secure_boot_tool
```

---

## 2. TrustZone / OP-TEE

### 2.1 Architecture

```
Normal World (EL1)              Secure World (S-EL1)
┌──────────────────┐            ┌──────────────────────┐
│ Android Keymaster│            │ OP-TEE OS            │
│ Gatekeeper       │            │  ├── Keymaster TA    │
│ StrongBox (SW)   │            │  ├── Gatekeeper TA   │
│                  │            │  └── DRM TA (Widevine)│
└────────┬─────────┘            └──────────────────────┘
         │  SMC (Secure Monitor Call)
         ▼
    ATF BL31 (EL3 — Secure Monitor)
    Routes SMC to correct world
```

### 2.2 TEE Communication (GP TEE API)

```c
// Normal world app → TA via TEE Client API
#include <tee_client_api.h>

TEEC_Context ctx;
TEEC_Session session;
TEEC_UUID ta_uuid = KEY_DERIVATION_TA_UUID;

TEEC_InitializeContext(NULL, &ctx);
TEEC_OpenSession(&ctx, &session, &ta_uuid,
                 TEEC_LOGIN_PUBLIC, NULL, NULL, NULL);

TEEC_Operation op = {};
op.paramTypes = TEEC_PARAM_TYPES(
    TEEC_VALUE_INPUT,      // key_id
    TEEC_MEMREF_TEMP_INPUT,  // input data
    TEEC_MEMREF_TEMP_OUTPUT, // output (derived key)
    TEEC_NONE);

op.params[0].value.a = KEY_ID_VEHICLE_SECRET;
// ... set buffers

TEEC_InvokeCommand(&session, CMD_DERIVE_KEY, &op, NULL);
// derived key now in op.params[2] — never leaves secure world in plaintext
```

### 2.3 Keymaster HAL ↔ OP-TEE

```
Android Keystore (Java) 
    → KeystoreService (system_server)
    → Keymaster AIDL HAL (vendor process)
    → libteec → /dev/tee0 (OP-TEE driver)
    → SMC → OP-TEE OS → Keymaster TA

VehicleKey use case:
  ECU authentication keys stored in OP-TEE secure storage
  Never exposed to normal world
  Operations: sign(ECDSA-P256), verify, derive(HKDF)
```

---

## 3. SELinux for Automotive HAL

### 3.1 Policy Structure

```
/system/sepolicy/          ← AOSP base policy
/vendor/etc/selinux/       ← OEM vendor policy
/product/etc/selinux/      ← product-specific

Key files:
  file_contexts      — label files/devices
  property_contexts  — label Android properties
  service_contexts   — label binder services
  *.te               — type enforcement rules
```

### 3.2 Audio HAL SELinux Policy

```
# vendor/etc/selinux/vendor/hal_audio_impl.te

# Declare type for our HAL process
type hal_audio_default, domain;
type hal_audio_default_exec, exec_type, vendor_file_type, file_type;

# Allow init to start it
init_daemon_domain(hal_audio_default)

# Allow Binder communication with audioserver
binder_call(hal_audio_default, audioserver)
binder_call(audioserver, hal_audio_default)

# Allow access to ALSA devices
allow hal_audio_default audio_device:chr_file { read write ioctl open };

# Allow access to I2C (for codec control)
allow hal_audio_default i2c_device:chr_file { read write ioctl open };

# Allow access to vendor properties
get_prop(hal_audio_default, vendor_audio_prop)

# Allow tinyalsa to access PCM devices
allow hal_audio_default audio_device:chr_file rw_file_perms;
```

**file_contexts**
```
# vendor/etc/selinux/vendor/file_contexts
/vendor/bin/hw/android\.hardware\.audio\.core-service  u:object_r:hal_audio_default_exec:s0
/dev/snd(/.*)?                                         u:object_r:audio_device:s0
/dev/i2c-3                                             u:object_r:i2c_device:s0
```

### 3.3 Debug SELinux Denials

```bash
# Live denial monitoring:
adb shell dmesg | grep "avc: denied"
adb logcat -s "auditd"

# Comprehensive audit:
adb shell cat /proc/kmsg | grep "avc:"

# Generate policy from denials (on device):
adb shell audit2allow -i /data/misc/audit.log

# Most common audio HAL denial:
# avc: denied { write } for path="/dev/snd/pcmC0D0p"
# → need: allow hal_audio_default audio_device:chr_file write;

# Check context of a file:
adb shell ls -Z /dev/snd/
adb shell ls -Z /vendor/bin/hw/

# Enforce mode vs permissive:
adb shell getenforce
adb shell setenforce 0  # permissive (debug only)
```

---

## 4. Binder Security

```cpp
// Multi-layer Binder security:

// Layer 1: UID check
uid_t uid = IPCThreadState::self()->getCallingUid();
if (uid != AID_SYSTEM && uid != AID_AUDIOSERVER) {
    return PERMISSION_DENIED;
}

// Layer 2: Android permission check
if (!checkCallingPermission(
        String16("android.car.permission.CONTROL_AUDIO"))) {
    return PERMISSION_DENIED;
}

// Layer 3: SELinux binder check (automatic, in kernel)
// policy: allow audioserver hal_audio_server binder:call

// Layer 4: Interface token check (anti-spoofing)
CHECK_INTERFACE(IAudioControl, data, reply);
// → verifies descriptor matches expected interface
```

---

## 5. Key Storage — Vehicle Secret Keys

```
┌─────────────────────────────────────────────────────────┐
│  Key Hierarchy for Automotive IVI                       │
│                                                         │
│  Hardware Root Key (fused in BootROM, never readable)   │
│        │                                               │
│        └─ Derived via OP-TEE HKDF                      │
│              │                                         │
│              ├─ ECU Auth Key (ECDSA-P256)              │
│              ├─ SOME/IP TLS Key                        │
│              ├─ OTA Update Verification Key            │
│              └─ DRM Content Key (Widevine L1)          │
└─────────────────────────────────────────────────────────┘
```

**Android Keystore usage (Java)**
```java
// Generate hardware-backed key in TEE:
KeyPairGenerator kpg = KeyPairGenerator.getInstance(
    KeyProperties.KEY_ALGORITHM_EC, "AndroidKeyStore");

kpg.initialize(new KeyGenParameterSpec.Builder(
        "vehicle_ecu_auth_key",
        KeyProperties.PURPOSE_SIGN | KeyProperties.PURPOSE_VERIFY)
    .setAlgorithmParameterSpec(new ECGenParameterSpec("secp256r1"))
    .setDigests(KeyProperties.DIGEST_SHA256)
    .setUserAuthenticationRequired(false)  // background service
    .setIsStrongBoxBacked(true)            // use StrongBox/HSM if available
    .build());

KeyPair keyPair = kpg.generateKeyPair();
// Private key NEVER leaves TEE — all signing done inside TEE
```

---

## 6. OTA Security Considerations

```bash
# Android OTA update verification chain:
# 1. OTA package signed with release key (private)
# 2. RecoverySystem verifies with public key in /system/etc/security/otacerts.zip
# 3. After install: AVB2.0 re-verifies all partition hashes

# Block rollback attacks via anti-rollback counter:
# Fused in eFuse: SECURITY_VERSION counter
# If OTA tries to downgrade below fused version → REFUSED

# Check current rollback index:
adb shell avbctl get-rollback-index --rollback-index-location 0

# In U-Boot (i.MX95 HAB):
# fuse prog 9 0 <avb_rollback_index>  ← one-time, permanent!
```
