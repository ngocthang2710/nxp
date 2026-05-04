# 04 — SOME/IP & Automotive Communication
> Internal Tier-1 Reference | Android Automotive
> vsomeip integration, VehicleHAL, AUTOSAR Adaptive

---

## 1. SOME/IP Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                     Automotive Ethernet (100BASE-T1)           │
└──────────────────────────┬─────────────────────────┬──────────┘
                           │                         │
               ┌───────────┴──────────┐  ┌──────────┴──────────┐
               │   IVI (i.MX95)       │  │  Body Controller    │
               │   Android 15         │  │  (AUTOSAR Adaptive) │
               │                      │  │                     │
               │  vsomeipd            │  │  ara::com           │
               │  ├── CarService      │  │  ├── DriveMode Svc  │
               │  ├── VehicleHAL      │  │  ├── Climate Svc    │
               │  └── ClusterSvc      │  │  └── DoorLock Svc   │
               └──────────────────────┘  └─────────────────────┘
```

---

## 2. SOME/IP Protocol Fundamentals

### 2.1 Message Types

```
┌────────────────────────────────────────────────────────┐
│ SERVICE_ID(2B) │ METHOD_ID(2B) │ LENGTH(4B) │ ...     │
│ CLIENT_ID(2B)  │ SESSION_ID(2B)│ PROTO(1B)  │ ...     │
│ IF_VER(1B)     │ MSG_TYPE(1B)  │ RET_CODE(1B)│ PAYLOAD│
└────────────────────────────────────────────────────────┘

MSG_TYPE values:
  0x00 REQUEST          — client → server (expects reply)
  0x01 REQUEST_NO_RETURN— client → server (fire & forget)
  0x02 NOTIFICATION     — server → subscribers (event)
  0x80 RESPONSE         — server → client (reply to REQUEST)
  0xFF ERROR            — error response
```

### 2.2 SOME/IP-SD (Service Discovery)

```
SD Flow:
  1. Server starts → sends OFFER_SERVICE multicast (UDP 224.224.224.245:30490)
  2. Client sends FIND_SERVICE
  3. Server replies with OFFER_SERVICE unicast
  4. Client subscribes to EventGroups → SUBSCRIBE_EVENTGROUP
  5. Server sends SUBSCRIBE_EVENTGROUP_ACK
  6. Events flow: server → all subscribers (multicast or unicast)
```

---

## 3. vsomeip Configuration

```json
// /etc/vsomeip/vsomeip.json — IVI Android config
{
    "unicast": "192.168.1.10",
    "logging": {
        "level": "warning",
        "console": "false",
        "file": { "enable": "true", "path": "/data/logs/vsomeip.log" }
    },
    "applications": [
        { "name": "vehicle_hal", "id": "0x1001" },
        { "name": "car_audio_service", "id": "0x1002" }
    ],
    "services": [
        {
            "service": "0x1234",
            "instance": "0x0001",
            "unreliable": "30509",
            "reliable": { "port": "30509", "enable-magic-cookies": "false" }
        }
    ],
    "routing": "vehicle_hal",
    "service-discovery": {
        "enable": "true",
        "multicast": "224.224.224.245",
        "port": "30490",
        "protocol": "udp",
        "initial_delay_min": "10",
        "initial_delay_max": "100",
        "repetitions-max": "3",
        "ttl": "3"
    }
}
```

---

## 4. Client/Server Implementation (vsomeip C++)

### 4.1 Server — DriveMode Service

```cpp
// DriveModeSomeipServer.cpp
#include <vsomeip/vsomeip.hpp>

#define DRIVE_MODE_SERVICE_ID   0x1234
#define DRIVE_MODE_INSTANCE_ID  0x0001
#define METHOD_SET_DRIVE_MODE   0x0001
#define EVENT_DRIVE_MODE_CHANGED 0x8001
#define EVENTGROUP_VEHICLE      0x0001

class DriveModeServer {
    std::shared_ptr<vsomeip::application> app_;
    
public:
    void init() {
        app_ = vsomeip::runtime::get()->create_application("DriveModeSrv");
        app_->init();
        
        // Register request handler
        app_->register_message_handler(
            DRIVE_MODE_SERVICE_ID, DRIVE_MODE_INSTANCE_ID,
            METHOD_SET_DRIVE_MODE,
            std::bind(&DriveModeServer::on_set_drive_mode, this,
                      std::placeholders::_1));
        
        // Offer event
        std::set<vsomeip::eventgroup_t> groups = {EVENTGROUP_VEHICLE};
        app_->offer_event(DRIVE_MODE_SERVICE_ID, DRIVE_MODE_INSTANCE_ID,
                          EVENT_DRIVE_MODE_CHANGED, groups,
                          vsomeip::event_type_e::ET_FIELD);
        
        app_->offer_service(DRIVE_MODE_SERVICE_ID, DRIVE_MODE_INSTANCE_ID);
    }
    
    void on_set_drive_mode(const std::shared_ptr<vsomeip::message>& request) {
        // Parse payload
        auto payload = request->get_payload();
        uint8_t mode = payload->get_data()[0];
        
        // Apply drive mode (call HAL / CAN)
        apply_drive_mode(mode);
        
        // Send response
        auto response = vsomeip::runtime::get()->create_response(request);
        auto resp_payload = vsomeip::runtime::get()->create_payload();
        std::vector<uint8_t> data = {0x00};  // OK
        resp_payload->set_data(data);
        response->set_payload(resp_payload);
        app_->send(response);
        
        // Notify all subscribers
        notify_drive_mode_changed(mode);
    }
    
    void notify_drive_mode_changed(uint8_t mode) {
        auto payload = vsomeip::runtime::get()->create_payload();
        payload->set_data({mode});
        app_->notify(DRIVE_MODE_SERVICE_ID, DRIVE_MODE_INSTANCE_ID,
                     EVENT_DRIVE_MODE_CHANGED, payload);
    }
};
```

### 4.2 Android Client — VehicleHAL Integration

```cpp
// VehicleHalSomeipClient.cpp — bridges SOME/IP → AIDL VehicleHAL

class VehicleHalSomeipClient {
    std::shared_ptr<vsomeip::application> app_;
    
    // AIDL callback to VehicleHAL
    std::function<void(VehiclePropValue)> on_vehicle_event_;
    
    void init() {
        app_ = vsomeip::runtime::get()->create_application("vehicle_hal");
        app_->init();
        
        // Subscribe to drive mode events
        app_->request_service(DRIVE_MODE_SERVICE_ID, DRIVE_MODE_INSTANCE_ID);
        app_->request_event(DRIVE_MODE_SERVICE_ID, DRIVE_MODE_INSTANCE_ID,
                            EVENT_DRIVE_MODE_CHANGED, {EVENTGROUP_VEHICLE});
        
        app_->register_message_handler(
            DRIVE_MODE_SERVICE_ID, DRIVE_MODE_INSTANCE_ID,
            EVENT_DRIVE_MODE_CHANGED,
            std::bind(&VehicleHalSomeipClient::on_drive_mode_event, this,
                      std::placeholders::_1));
        
        app_->subscribe(DRIVE_MODE_SERVICE_ID, DRIVE_MODE_INSTANCE_ID,
                        EVENTGROUP_VEHICLE);
    }
    
    void on_drive_mode_event(const std::shared_ptr<vsomeip::message>& msg) {
        auto data = msg->get_payload()->get_data();
        
        VehiclePropValue prop;
        prop.prop = toInt(VehicleProperty::DRIVE_MODE);
        prop.value.int32Values = {data[0]};
        prop.timestamp = elapsedRealtimeNano();
        
        // Dispatch to Android VehicleHAL AIDL
        on_vehicle_event_(prop);
    }
};
```

---

## 5. Integration with Android Services

### 5.1 SOME/IP → AIDL VehicleHAL → CarService

```
SOME/IP Event (ECU)
       │
       ▼
vsomeipd (routing daemon, native process)
       │  UDS socket
       ▼
VehicleHAL native service (vehicle_hal_service)
       │  AIDL Binder
       ▼
IVehicle.aidl → CarPropertyService
       │  Java Binder
       ▼
CarPropertyManager (app-visible API)
```

**VehicleHAL AIDL callback**
```java
// CarPropertyService receives VehicleHAL events:
// packages/services/Car/service/src/com/android/car/CarPropertyService.java

class VehicleHalCallback extends IVehicleCallback.Stub {
    @Override
    public void onPropertyEvent(ArrayList<VehiclePropValue> propValues) {
        for (VehiclePropValue value : propValues) {
            mCarPropertyService.handleVehiclePropChange(value);
        }
    }
}
```

### 5.2 VehicleInfo — Real Case

```cpp
// Map SOME/IP VehicleSpeed event to Android VehicleHAL

// SOME/IP service spec (from ARXML):
//   ServiceID: 0x0064 (VehicleDataService)
//   EventID:   0x8001 (VehicleSpeed)
//   Payload:   float32 speed_kmh

void on_vehicle_speed(const std::shared_ptr<vsomeip::message>& msg) {
    float speed_kmh;
    auto data = msg->get_payload()->get_data();
    memcpy(&speed_kmh, data.data(), sizeof(float));
    
    VehiclePropValue prop;
    prop.prop    = toInt(VehicleProperty::PERF_VEHICLE_SPEED);
    prop.areaId  = 0;
    prop.value.floatValues = {speed_kmh / 3.6f};  // km/h → m/s
    prop.timestamp = elapsedRealtimeNano();
    
    mCallback->onPropertyEvent({prop});
}
```

---

## 6. Debug SOME/IP

```bash
# vsomeip logging — increase log level
# In vsomeip.json: "level": "debug"

# Check vsomeip process is running:
adb shell ps -A | grep vsomeip

# Socket monitoring:
adb shell cat /proc/net/udp | grep 770A  # 0x770A = 30474 (SD port)
adb shell ss -u -n | grep 30490          # SD multicast

# vsomeip diagnosis:
adb shell logcat -s vsomeip

# Wireshark dissector:
# Filter: someip || someipsd
# Check: service/instance discovery, event notifications

# Test service availability:
# Use vsomeip_hello_world client to verify connectivity
adb shell /vendor/bin/vsomeip_subscribe --service 0x1234 --instance 0x0001

# Capture SOME/IP on Android:
adb shell tcpdump -i eth0 'udp port 30490 or udp portrange 30500-31000' \
  -w /sdcard/someip_capture.pcap
adb pull /sdcard/someip_capture.pcap
# Open in Wireshark with SOME/IP plugin
```

---

## 7. SOME/IP Error Patterns

```
Problem: Service not found (FIND_SERVICE loops)
  → Check: vsomeip routing manager running?
  → Check: unicast IP correct in vsomeip.json?
  → Check: firewall/iptables not blocking UDP 30490
  → Check: ECU on same VLAN/subnet

Problem: Events received but no subscribe ACK
  → Check: EventGroup ID matches between server and client
  → Check: server offers event before client subscribes
  → Fix: Add availability handler, subscribe in available callback

Problem: Payload deserialization error
  → Check: endianness (SOME/IP is big-endian by default)
  → Check: serialization format (big-endian float, aligned structs)

Problem: SOME/IP high latency (>5ms)
  → Check: SD offer interval (reduce initial_delay_max)
  → Check: is routing going through vsomeipd vs local?
  → Enable local routing optimization in vsomeip.json:
     "routing": "true"  (local bypass)
```
