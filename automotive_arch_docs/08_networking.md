# 08 — Networking Deep Dive
> Internal Tier-1 Reference | Automotive Linux
> TCP/IP stack, Netfilter, eBPF, SOME/IP over Ethernet

---

## 1. Linux Network Stack — Automotive Perspective

```
Application (vsomeip, SOME/IP client)
         │ socket() send()/recv()
         ▼
    Socket layer (SOCK_DGRAM / SOCK_STREAM)
         │
         ▼
    Transport: UDP/TCP
         │
         ▼
    IP layer: routing, src/dst IP
         │
         ▼
    Netfilter hooks (iptables/nftables)
         │
         ▼
    Network device driver (fec, enet_qos on i.MX95)
         │
         ▼
    Hardware: 100BASE-T1 / 1000BASE-T1 (BroadR-Reach)
```

### 1.1 Socket Buffer Tuning for SOME/IP

```bash
# Default buffers too small for high-rate SOME/IP events
# Tune in init.rc or sysctl.conf:

sysctl -w net.core.rmem_max=8388608        # 8MB read buffer
sysctl -w net.core.wmem_max=8388608        # 8MB write buffer
sysctl -w net.core.rmem_default=1048576    # 1MB default
sysctl -w net.core.wmem_default=1048576
sysctl -w net.ipv4.udp_rmem_min=65536

# For high-frequency sensor events (>1000 msg/s):
sysctl -w net.core.netdev_max_backlog=10000

# Check socket buffer usage:
ss -u -n -a --info | grep -A3 vsomeip
```

### 1.2 Multicast for SOME/IP-SD

```bash
# SOME/IP-SD uses multicast 224.224.224.245
# Must configure IGMP snooping on switch/router

# Add multicast route:
ip route add 224.0.0.0/4 dev eth0

# Join multicast group (vsomeip does this automatically via setsockopt):
# IP_ADD_MEMBERSHIP, mreq.imr_multiaddr = 224.224.224.245

# Verify membership:
cat /proc/net/igmp | grep -i "e0e0e0"  # 224.224.224.x in hex

# Common issue: multicast not working on bridge (br0)
# Fix: enable multicast routing on bridge
brctl setmcrouter br0 2
```

---

## 2. Netfilter — Traffic Control for Automotive

### 2.1 iptables for SOME/IP Isolation

```bash
# Isolate SOME/IP traffic to automotive VLAN only
# Android automotive: SOME/IP only on eth0.100 (VLAN 100)

# Allow SOME/IP-SD on VLAN:
iptables -A INPUT -i eth0.100 -p udp --dport 30490 -j ACCEPT
iptables -A INPUT -i eth0.100 -p udp --dport 30500:31000 -j ACCEPT

# Block from other interfaces (security):
iptables -A INPUT -p udp --dport 30490 ! -i eth0.100 -j DROP

# Rate limit SOME/IP events (prevent event storm):
iptables -A INPUT -i eth0.100 -p udp --dport 30500:31000 \
  -m limit --limit 10000/sec --limit-burst 20000 -j ACCEPT
iptables -A INPUT -i eth0.100 -p udp --dport 30500:31000 -j DROP

# Apply on Android (init.rc):
# exec_background - /system/bin/iptables -A INPUT ...
```

### 2.2 tc (Traffic Control) — QoS for Safety

```bash
# Prioritize safety-critical SOME/IP traffic (e.g., brake signals)
# Use DSCP marking from ECU, map to Linux traffic class

# Create HTB qdisc on eth0:
tc qdisc add dev eth0 root handle 1: htb default 30
tc class add dev eth0 parent 1: classid 1:1 htb rate 100mbit

# High priority class (safety signals, DSCP EF):
tc class add dev eth0 parent 1:1 classid 1:10 htb rate 10mbit prio 1
tc filter add dev eth0 parent 1: protocol ip prio 1 \
  u32 match ip dsfield 0xb8 0xfc flowid 1:10  # DSCP EF = 0xB8

# Normal class (infotainment SOME/IP):
tc class add dev eth0 parent 1:1 classid 1:30 htb rate 90mbit prio 3
```

---

## 3. eBPF — High-Performance Packet Processing

### 3.1 XDP for SOME/IP Fast Path

```c
// xdp_someip_filter.c — drop invalid SOME/IP before kernel stack
#include <linux/bpf.h>
#include <bpf/bpf_helpers.h>

// SOME/IP header: 16 bytes
struct someip_hdr {
    __be16 service_id;
    __be16 method_id;
    __be32 length;
    __be16 client_id;
    __be16 session_id;
    __u8   proto_ver;
    __u8   if_ver;
    __u8   msg_type;
    __u8   ret_code;
} __attribute__((packed));

SEC("xdp")
int xdp_someip_filter(struct xdp_md *ctx) {
    void *data     = (void *)(long)ctx->data;
    void *data_end = (void *)(long)ctx->data_end;
    
    // Ethernet + IP + UDP headers = 42 bytes
    struct ethhdr *eth = data;
    if ((void*)(eth + 1) > data_end) return XDP_PASS;
    
    if (eth->h_proto != htons(ETH_P_IP)) return XDP_PASS;
    
    struct iphdr *ip = (void*)(eth + 1);
    if ((void*)(ip + 1) > data_end) return XDP_PASS;
    if (ip->protocol != IPPROTO_UDP) return XDP_PASS;
    
    struct udphdr *udp = (void*)ip + (ip->ihl * 4);
    if ((void*)(udp + 1) > data_end) return XDP_PASS;
    
    // Check SOME/IP SD port
    if (ntohs(udp->dest) < 30490 || ntohs(udp->dest) > 31000)
        return XDP_PASS;
    
    // Parse SOME/IP header
    struct someip_hdr *someip = (void*)(udp + 1);
    if ((void*)(someip + 1) > data_end) return XDP_DROP;  // malformed
    
    // Drop if protocol version invalid
    if (someip->proto_ver != 0x01) return XDP_DROP;
    
    // Pass valid SOME/IP to userspace
    return XDP_PASS;
}

char _license[] SEC("license") = "GPL";
```

**Load XDP program**
```bash
# Compile:
clang -O2 -g -Wall -target bpf -c xdp_someip_filter.c -o xdp_someip_filter.o

# Load on interface:
ip link set dev eth0 xdp obj xdp_someip_filter.o sec xdp

# Verify:
ip link show eth0 | grep xdp

# Stats:
bpftool prog show
bpftool map show
```

### 3.2 eBPF Socket Filter — SOME/IP Monitoring

```c
// Monitor SOME/IP latency with eBPF kprobe
// Trace: udp_sendmsg → udp_rcv for round-trip

BPF_HASH(start, u64, u64);  // session_id → timestamp

int trace_udp_send(struct pt_regs *ctx) {
    u64 session_id = get_someip_session_id(ctx);
    u64 ts = bpf_ktime_get_ns();
    start.update(&session_id, &ts);
    return 0;
}

int trace_udp_recv(struct pt_regs *ctx) {
    u64 session_id = get_someip_session_id(ctx);
    u64 *start_ts = start.lookup(&session_id);
    if (!start_ts) return 0;
    
    u64 latency_us = (bpf_ktime_get_ns() - *start_ts) / 1000;
    bpf_trace_printk("SOME/IP latency: %llu us\n", latency_us);
    start.delete(&session_id);
    return 0;
}
```

---

## 4. VLAN Configuration for Automotive Ethernet

```bash
# Automotive networks often use VLANs to separate:
# VLAN 100: SOME/IP (infotainment ↔ domain controllers)
# VLAN 200: OBD/Diagnostics (DoIP)
# VLAN 300: OTA (restricted access)

# Create VLANs on Android:
ip link add link eth0 name eth0.100 type vlan id 100
ip link add link eth0 name eth0.200 type vlan id 200
ip link set eth0.100 up
ip link set eth0.200 up

ip addr add 192.168.100.10/24 dev eth0.100
ip addr add 192.168.200.10/24 dev eth0.200

# vsomeip.json uses eth0.100 as unicast interface
# DoIP (UDS over IP) uses eth0.200
```

---

## 5. DoIP (Diagnostics over IP) — UDS

```
Diagnostic flow:
  PC (ISTA/ODIS) ──Ethernet──► IVI DoIP gateway ──CAN──► ECUs

DoIP port: UDP 13400 (activation) + TCP 13400 (data)

Android DoIP client:
  /vendor/bin/doip_daemon → listens on TCP 13400
  → forwards UDS to VehicleHAL → CAN frame
```

```bash
# Test DoIP connectivity:
# From PC:
echo -ne '\x02\xfd\x00\x05\x00\x00\x00\x07\x00\x00\x00\x00\x00\x00\x00' \
  | nc -u 192.168.100.10 13400

# Capture DoIP:
tcpdump -i eth0.200 'port 13400' -w /sdcard/doip.pcap
```

---

## 6. Debug Network Issues

```bash
# Socket stats:
ss -s            # summary
ss -tulnp        # listening sockets
ss -u -n -a      # all UDP

# Network interface stats:
ip -s link show eth0
ethtool -S eth0 | grep -i "error\|drop\|miss"

# SOME/IP packet capture:
tcpdump -i eth0 'udp portrange 30490-31000' -nn \
  -w /sdcard/someip.pcap -c 10000

# Multicast debug:
cat /proc/net/igmp

# Route table:
ip route show table all

# ARP table (find ECU MAC):
ip neigh show

# TCP retransmits (SOME/IP reliability):
ss --tcp --info | grep -i "retrans"
netstat -s | grep -i "retransmit"
```
