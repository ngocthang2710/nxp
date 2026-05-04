# 10 — Automotive Architecture
> Internal Tier-1 Reference
> AUTOSAR Classic vs Adaptive, Android Automotive OS, VHAL, CarService

---

## 1. Overall Automotive E/E Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                    High-Speed Backbone (Ethernet 1Gbps)          │
└────┬──────────┬──────────┬──────────┬──────────┬────────────────┘
     │          │          │          │          │
┌────▼──┐  ┌───▼───┐  ┌───▼───┐  ┌───▼───┐  ┌───▼───┐
│ IVI   │  │Cluster│  │ ADAS  │  │ Body  │  │ Power │
│(AAOS) │  │(Linux │  │ DC    │  │  DC   │  │  DC   │
│i.MX95 │  │ RT)   │  │(GPU+  │  │(AUTOSAR  │(AUTOSAR
│       │  │       │  │Camera)│  │Classic)  │Adaptive)
└────┬──┘  └───────┘  └───────┘  └───┬───┘  └───────┘
     │ SOME/IP                        │
     │                           ┌────▼────────────┐
     │                           │  CAN FD network │
     │                           │  (legacy ECUs)  │
     │                           └─────────────────┘
     │
     └── VHAL bridges CAN/SOME/IP signals to Android APIs
```

---

## 2. AUTOSAR Classic vs Adaptive

```
┌──────────────────┬────────────────────────┬───────────────────────┐
│                  │  AUTOSAR Classic        │ AUTOSAR Adaptive      │
├──────────────────┼────────────────────────┼───────────────────────┤
│ Target           │ MCU (16/32-bit, RTOS)   │ MPU (ARM64, POSIX OS) │
│ Scheduling       │ Fixed OSEK tasks        │ C++ async/await       │
│ Communication    │ COM/PDU/SIGNAL (CAN)    │ ara::com (SOME/IP)    │
│ Memory           │ Static, no heap         │ Dynamic (limited)     │
│ Safety           │ ASIL-D certified        │ ASIL-B (in progress)  │
│ Update           │ UDS/SWDL               │ OTA + delta           │
│ Language         │ C (MISRA)              │ C++14/17              │
│ Example          │ Body controller, ABS    │ Central gateway, ADAS │
└──────────────────┴────────────────────────┴───────────────────────┘
```

### 2.1 AUTOSAR Classic Signal Flow → Android

```
[ABS ECU] → CAN frame (0x1A0, speed signal)
     │
     ▼ (CAN bus, 500kbps)
[Gateway ECU] → extracts signal, publishes via SOME/IP
     │
     ▼ (Automotive Ethernet)
[IVI - vsomeip client]
     │
     ▼
[VehicleHAL AIDL] → VehicleProperty.PERF_VEHICLE_SPEED
     │
     ▼
[CarPropertyService] → CarPropertyManager API
     │
     ▼
[Navigation App] → display current speed
```

---

## 3. Android Automotive OS Stack

```
┌──────────────────────────────────────────────────────────────┐
│                    Apps + GAS (Google Automotive Services)   │
│  Android Auto / Navigation / Media / Climate / Phone         │
├──────────────────────────────────────────────────────────────┤
│                    Car APIs                                   │
│  CarAudioManager, CarPropertyManager, CarNavigationManager   │
├──────────────────────────────────────────────────────────────┤
│                    Car Service Layer                          │
│  CarAudioService, CarPropertyService, CarPowerManagementSvc  │
│  CarUserService, CarPackageManager, OccupantZoneService      │
├──────────────────────────────────────────────────────────────┤
│                    Vehicle HAL (VHAL)                         │
│  IVehicle.aidl → vendor implementation                       │
│  VehicleProperty enum (1000+ properties)                     │
├──────────────────────────────────────────────────────────────┤
│                    Vendor Integration                         │
│  vsomeip, SocketCAN, CAN-gateway, UART-bridge               │
└──────────────────────────────────────────────────────────────┘
```

---

## 4. VHAL — Deep Dive

### 4.1 Key Vehicle Properties

```cpp
// hardware/interfaces/automotive/vehicle/aidl/
// android/hardware/automotive/vehicle/VehicleProperty.aidl

// Most used in IVI:
VehicleProperty::PERF_VEHICLE_SPEED           // m/s (float)
VehicleProperty::GEAR_SELECTION               // PRND + sport
VehicleProperty::PARKING_BRAKE_ON             // bool
VehicleProperty::FUEL_LEVEL                   // float 0-100%
VehicleProperty::IGNITION_STATE               // off/acc/on/start
VehicleProperty::HVAC_TEMPERATURE_SET         // float, per zone
VehicleProperty::AUDIO_FOCUS_REQUEST          // audio routing
VehicleProperty::AP_POWER_STATE_REQ           // power management
VehicleProperty::CLUSTER_DISPLAY_STATE        // cluster info
```

### 4.2 VHAL AIDL Implementation

```cpp
// vendor/imx95/vhal/VehicleHalImpl.cpp

class VehicleHalImpl : public BnVehicle {
    // Property store — in-memory mirror of vehicle state
    PropertyHalStore mPropStore;
    
    // SOME/IP client for real ECU data
    std::unique_ptr<VehicleHalSomeipClient> mSomeipClient;
    
    ndk::ScopedAStatus getValues(
        const std::shared_ptr<IVehicleCallback>& callback,
        const std::vector<VehiclePropValue>& requests) override {
        
        std::vector<GetValueResult> results;
        for (auto& req : requests) {
            auto prop = mPropStore.get(req.prop, req.areaId);
            if (prop) {
                results.push_back({.requestId = req.requestId,
                                   .status = StatusCode::OK,
                                   .prop = *prop});
            } else {
                results.push_back({.requestId = req.requestId,
                                   .status = StatusCode::NOT_AVAILABLE});
            }
        }
        callback->onGetValues(results);
        return ndk::ScopedAStatus::ok();
    }
    
    ndk::ScopedAStatus setValues(
        const std::shared_ptr<IVehicleCallback>& callback,
        const std::vector<VehiclePropValue>& values) override {
        
        for (auto& val : values) {
            // Special handling for audio focus:
            if (val.prop == toInt(VehicleProperty::AUDIO_FOCUS_REQUEST)) {
                handleAudioFocusRequest(val);
                continue;
            }
            // Route to SOME/IP:
            mSomeipClient->setProperty(val);
        }
        return ndk::ScopedAStatus::ok();
    }
    
    // Called by SOME/IP client when ECU event arrives:
    void onVehicleEvent(const VehiclePropValue& prop) {
        mPropStore.set(prop);
        // Notify CarPropertyService via callback
        mCallback->onPropertyEvent({prop});
    }
};
```

### 4.3 CarPropertyService → App Flow

```java
// App receives vehicle speed updates:
CarPropertyManager carPropertyMgr = 
    (CarPropertyManager) car.getCarManager(Car.CAR_PROPERTY_SERVICE);

carPropertyMgr.registerCallback(new CarPropertyManager.CarPropertyEventCallback() {
    @Override
    public void onChangeEvent(CarPropertyValue value) {
        if (value.getPropertyId() == VehiclePropertyIds.PERF_VEHICLE_SPEED) {
            float speed = (float) value.getValue();  // m/s
            updateSpeedDisplay(speed * 3.6f);        // → km/h
        }
    }
    @Override
    public void onErrorEvent(int propId, int zone) {
        Log.e(TAG, "Property error: " + propId);
    }
}, VehiclePropertyIds.PERF_VEHICLE_SPEED, 10f);  // 10Hz sampling
```

---

## 5. CarService Internal Architecture

```
packages/services/Car/service/src/com/android/car/

CarService (main service)
  ├── ICarImpl (Binder service entry)
  ├── CarAudioService          — audio routing, focus
  ├── CarPropertyService       — VHAL bridge
  ├── CarPowerManagementService— ignition/shutdown
  ├── CarUserService           — multi-user (driver profiles)
  ├── OccupantZoneService      — zone-based resource management
  ├── ClusterNavigationService — cluster display
  └── CarPackageManagerService — app allowlisting
```

**Key interaction: CarAudioService ↔ VHAL**
```java
// CarAudioService uses VHAL for audio focus signaling:
// When navigation requests audio focus:
// 1. CarAudioService grants focus
// 2. Sets VehicleProperty.AUDIO_FOCUS_REQUEST → VHAL
// 3. VHAL sends SOME/IP to amplifier ECU
// 4. Amplifier ECU ducks other zones
```

---

## 6. Debug Commands — Automotive Specific

```bash
# CarService state:
adb shell dumpsys car_service

# Vehicle properties live:
adb shell dumpsys car_service --services CarPropertyService

# Audio zones:
adb shell dumpsys car_service --services CarAudioService | grep -A5 "Zone"

# VHAL properties:
adb shell dumpsys android.hardware.automotive.vehicle

# Inject vehicle property (for testing without real car):
adb shell cmd car_service inject-vhal-event \
  0x11600207 0 -t 2.78  # PERF_VEHICLE_SPEED = 10 km/h (2.78 m/s)

# Simulate ignition ON:
adb shell cmd car_service power-off --reboot

# Check CarService user state:
adb shell dumpsys car_service --services CarUserService | grep "current"
```
