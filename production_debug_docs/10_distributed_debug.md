# 10 — Distributed Debug: Multi-ECU + SOME/IP

> Internal production guide — Debug multi-ECU system, SOME/IP tracing, log sync  
> Target: Android IVI + MCU, SOME/IP (VSOMEIP), CAN bus

---

## 1. Architecture — Multi-ECU Automotive

```
┌─────────────────────────────────────────────────────────┐
│  Automotive System                                       │
│                                                          │
│  ┌──────────────┐    SOME/IP     ┌──────────────────┐   │
│  │  Android IVI │ ←──────────→  │  MCU (R7/M7)     │   │
│  │  (NXP i.MX95)│               │  Body Controller │   │
│  │              │               │  Audio Gateway   │   │
│  └──────────────┘               └──────────────────┘   │
│         ↕ CAN                           ↕ CAN           │
│  ┌──────────────┐                ┌──────────────────┐   │
│  │  ADAS ECU    │ ←──Ethernet──→ │  TCU (Telematics)│   │
│  │              │                │                  │   │
│  └──────────────┘                └──────────────────┘   │
│                                                          │
│  Shared: Ethernet switch (100BASE-T1 / 1000BASE-T1)     │
└─────────────────────────────────────────────────────────┘
```

---

## 2. SOME/IP Issue Tracing

### Kiểm tra VSOMEIP trên Android IVI

```bash
# VSOMEIP config location
adb shell ls /etc/vsomeip*.json
# /etc/vsomeip.json              ← main config
# /etc/vsomeip_local.json        ← local services

# Xem VSOMEIP config
adb shell cat /etc/vsomeip.json | python3 -m json.tool | head -50

# VSOMEIP logs
adb logcat | grep -i "vsomeip\|someip" | grep -v " D "

# Xem UDP sockets (SOME/IP sử dụng UDP)
adb shell cat /proc/net/udp6 | head -20
adb shell netstat -anu | grep -E ":3049[0-9]\|:3050[0-9]"  # SOME/IP ports
```

### VSOMEIP verbose logging

```json
// /etc/vsomeip.json — bật debug logging
{
    "unicast": "192.168.1.100",
    "logging": {
        "level": "debug",
        "console": "true",
        "file": {
            "enable": "true",
            "path": "/data/vendor/vsomeip.log"
        }
    },
    "services": [
        {
            "service": "0x1234",
            "instance": "0x0001",
            "unreliable": "30490"
        }
    ]
}
```

### Mẫu VSOMEIP log — service not available

```
2024-12-01 14:23:45.123 [debug] Application(RadioClient) is registering.
2024-12-01 14:23:45.234 [info]  REGISTER EVENT(0x1234.0x0001.0x0001)
2024-12-01 14:23:45.345 [warning] SOME/IP-SD: Request service 0x1234/0x0001
2024-12-01 14:23:46.346 [warning] SOME/IP-SD: Service 0x1234/0x0001 is NOT available (timeout)
2024-12-01 14:23:46.350 [error] Application RadioClient: subscription to 0x1234/0x0001 failed
```

### Capture SOME/IP packets với tcpdump

```bash
# Capture SOME/IP traffic (UDP port 30490 là default SD port)
adb shell tcpdump -i eth0 -n \
  'udp port 30490 or udp port 30491' \
  -w /data/vendor/someip_capture.pcap

adb pull /data/vendor/someip_capture.pcap ./

# Phân tích trong Wireshark (SOME/IP dissector có sẵn)
# Filter: someip || someipsd
```

### Wireshark SOME/IP analysis

```
Frame 1234: SOME/IP Service Discovery
  Service ID: 0x1234
  Instance ID: 0x0001
  Type: OFFER SERVICE
  TTL: 3

Frame 1235: SOME/IP Message
  Service ID: 0x1234
  Instance ID: 0x0001
  Method ID: 0x0801
  Message Type: REQUEST
  Return Code: E_OK
  Payload length: 8 bytes
```

---

## 3. Synchronize Logs Giữa Các Node

### Vấn đề với multi-ECU debugging

```
IVI log:    [14:23:45.123] Audio focus requested
MCU log:    [14:23:45.198] SOME/IP request received     ← 75ms drift!
IVI log:    [14:23:45.456] Audio enabled
MCU log:    [14:23:45.390] SOME/IP response sent

→ Không biết message nào correspond với message nào
→ Cần đồng bộ timestamp giữa các ECU
```

### NTP-based time sync

```bash
# Trên Android IVI — set NTP server (MCU là time server)
adb shell settings put global ntp_server 192.168.1.200
adb shell setprop net.time.server.initial 192.168.1.200

# Force time sync ngay
adb shell date -s "$(date +%Y%m%d%H%M.%S)"

# Kiểm tra offset
adb shell ntpdate -d 192.168.1.200 2>&1 | grep offset
# offset: 0.003 seconds  ← 3ms offset, chấp nhận được
```

### Log collection với synchronized timestamp

```bash
#!/bin/bash
# collect_multi_ecu_logs.sh — chạy từ development PC

IVI_SERIAL=123456789
MCU_IP=192.168.1.200
LOG_DIR=./debug_logs/$(date +%Y%m%d_%H%M%S)
mkdir -p $LOG_DIR

# Timestamp reference
echo "Collection started: $(date -u +%Y-%m-%dT%H:%M:%S.%3NZ)" > $LOG_DIR/meta.txt
echo "IVI serial: $IVI_SERIAL" >> $LOG_DIR/meta.txt

# Collect IVI logs (background)
adb -s $IVI_SERIAL logcat -b all \
  -v threadtime \
  > $LOG_DIR/ivi_logcat.txt &
IVI_PID=$!

adb -s $IVI_SERIAL shell dmesg -w \
  > $LOG_DIR/ivi_dmesg.txt &
DMESG_PID=$!

# Collect MCU logs via SSH (nếu MCU chạy Linux)
ssh root@$MCU_IP "journalctl -f" \
  > $LOG_DIR/mcu_systemd.txt &
MCU_PID=$!

# Collect network capture
adb -s $IVI_SERIAL shell "tcpdump -i eth0 -n udp port 30490 -w /data/someip.pcap" &
TCPDUMP_PID=$!

echo "Collecting logs... Press Ctrl+C to stop"
wait $IVI_PID

# Cleanup
kill $DMESG_PID $MCU_PID $TCPDUMP_PID 2>/dev/null
adb -s $IVI_SERIAL pull /data/someip.pcap $LOG_DIR/

echo "Logs saved to $LOG_DIR"
```

### Correlation tool — ghép log theo timestamp

```python
#!/usr/bin/env python3
# correlate_logs.py — sắp xếp logs từ nhiều ECU theo thời gian

import re
import sys
from datetime import datetime

def parse_android_log(line):
    # Android logcat format: MM-DD HH:MM:SS.mmm PID TID LEVEL TAG: msg
    m = re.match(r'(\d{2}-\d{2} \d{2}:\d{2}:\d{2}\.\d{3})\s+\d+\s+\d+\s+(\w+)\s+(\w+):\s+(.*)', line)
    if m:
        ts = datetime.strptime(f"2024-{m.group(1)}", "%Y-%m-%d %H:%M:%S.%f")
        return ts, f"[IVI/{m.group(2)}] {m.group(3)}: {m.group(4)}"
    return None, None

def parse_mcu_log(line):
    # MCU format: YYYY-MM-DD HH:MM:SS.mmm [LEVEL] module: msg
    m = re.match(r'(\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}\.\d{3})\s+\[(\w+)\]\s+(.*)', line)
    if m:
        ts = datetime.strptime(m.group(1), "%Y-%m-%d %H:%M:%S.%f")
        return ts, f"[MCU/{m.group(2)}] {m.group(3)}"
    return None, None

# Load và merge
entries = []

with open("ivi_logcat.txt") as f:
    for line in f:
        ts, msg = parse_android_log(line.strip())
        if ts:
            entries.append((ts, msg))

with open("mcu_systemd.txt") as f:
    for line in f:
        ts, msg = parse_mcu_log(line.strip())
        if ts:
            entries.append((ts, msg))

# Sort by timestamp
entries.sort(key=lambda x: x[0])

# Output
for ts, msg in entries:
    print(f"{ts.strftime('%H:%M:%S.%f')[:-3]} {msg}")
```

```bash
# Chạy:
python3 correlate_logs.py > merged_timeline.txt

# Output:
# 14:23:45.123 [IVI/I] CarAudioService: requestAudioFocus: usage=USAGE_MEDIA
# 14:23:45.145 [IVI/I] RadioSOMEIP: sending request to MCU
# 14:23:45.156 [MCU/INFO] someip_server: request received: service=0x1234 method=0x0801
# 14:23:45.198 [MCU/INFO] audio_gateway: enabling FM tuner output
# 14:23:45.213 [MCU/INFO] someip_server: sending response OK
# 14:23:45.225 [IVI/I] RadioSOMEIP: response received, enabling audio path
```

---

## 4. CAN Bus Debug

### Kiểm tra CAN messages

```bash
# Nếu Android có CAN interface (socketcan)
adb shell ip link show can0
adb shell ip link set can0 up type can bitrate 500000

# Monitor CAN messages
adb shell candump can0 | grep -E "0x1A[0-9A-F]+\|audio\|radio"

# Decode specific CAN frame
adb shell cansend can0 123#DEADBEEF  # gửi test frame
```

---

## 5. SOME/IP Debug Checklist

```
Khi SOME/IP service không available:

[ ] 1. Verify unicast IP đúng trong vsomeip.json
        adb shell cat /etc/vsomeip.json | grep unicast
        adb shell ip addr show eth0

[ ] 2. Ping giữa các ECU
        adb shell ping -c 3 192.168.1.200

[ ] 3. Kiểm tra multicast routing (Service Discovery dùng multicast)
        adb shell cat /proc/net/igmp | grep -i "E0000001"  # 224.0.0.1

[ ] 4. Check firewall/iptables
        adb shell iptables -L | grep -i udp

[ ] 5. Wireshark capture — verify SD offer/find
        udp.port == 30490 in Wireshark

[ ] 6. Check VSOMEIP log level = debug
        Xem: "REGISTER", "SUBSCRIBE", "OFFER" messages

[ ] 7. Timestamp sync
        ntpdate -d <server> → offset < 10ms
```
