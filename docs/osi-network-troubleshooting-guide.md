# OSI layer network troubleshooting guide

*Last updated: 2026-12-15*

- [Introduction and method](#introduction-and-method)
  - [Placeholders](#placeholders)
  - [Select a method](#select-a-method)
  - [General rules](#general-rules)
- [Decision flow](#decision-flow)
- [Quick reference](#quick-reference)
- [Layer 1: Physical](#layer-1-physical)
  - [Windows](#windows)
  - [Linux](#linux)
  - [macOS](#macos)
  - [Switch side (Cisco IOS example)](#switch-side-cisco-ios-example)
  - [Results and possible causes](#results-and-possible-causes)
- [Layer 2: Data link](#layer-2-data-link)
  - [Windows](#windows-1)
  - [Linux](#linux-1)
  - [macOS](#macos-1)
  - [Switch side (Cisco IOS example)](#switch-side-cisco-ios-example-1)
  - [Results and possible causes](#results-and-possible-causes-1)
- [Layer 3: Network](#layer-3-network)
  - [Reachability sequence](#reachability-sequence)
  - [Windows](#windows-2)
  - [Linux](#linux-2)
  - [macOS](#macos-2)
  - [Traceroute results](#traceroute-results)
  - [Path MTU and asymmetric routing](#path-mtu-and-asymmetric-routing)
- [Layer 4: Transport](#layer-4-transport)
  - [Server side: find the listener](#server-side-find-the-listener)
  - [Client side: TCP port tests](#client-side-tcp-port-tests)
  - [UDP tests](#udp-tests)
  - [Results](#results)
- [Firewall detection](#firewall-detection)
  - [Step 1: Host firewalls](#step-1-host-firewalls)
  - [Step 2: Find the filtering hop](#step-2-find-the-filtering-hop)
  - [Step 3: Make sure of the result on the device](#step-3-make-sure-of-the-result-on-the-device)
- [Layers 5-7: Session, presentation, application](#layers-5-7-session-presentation-application)
  - [DNS](#dns)
  - [TLS](#tls)
  - [HTTP and application checks](#http-and-application-checks)
  - [Proxies](#proxies)
  - [Session-layer protocols](#session-layer-protocols)
- [Packet capture: find where traffic stops](#packet-capture-find-where-traffic-stops)
  - [Two-point capture procedure](#two-point-capture-procedure)
  - [Windows](#windows-3)
  - [Linux](#linux-3)
  - [macOS](#macos-3)
  - [Useful Wireshark display filters](#useful-wireshark-display-filters)
- [VMware ESXi host](#vmware-esxi-host)
  - [Layer 1: Physical uplinks](#layer-1-physical-uplinks)
  - [Layer 2: Virtual switches and VLANs](#layer-2-virtual-switches-and-vlans)
  - [Layer 3: VMkernel interfaces and routes](#layer-3-vmkernel-interfaces-and-routes)
  - [Layer 4 and the ESXi firewall](#layer-4-and-the-esxi-firewall)
  - [Packet capture on ESXi](#packet-capture-on-esxi)
- [pfSense](#pfsense)
  - [Layer 1 and Layer 2](#layer-1-and-layer-2)
  - [Layer 3](#layer-3)
  - [Firewall rules, NAT, and states](#firewall-rules-nat-and-states)
  - [Firewall logs](#firewall-logs)
  - [Packet capture and port tests](#packet-capture-and-port-tests)
  - [GUI equivalents](#gui-equivalents)
- [Proxmox VE](#proxmox-ve)
  - [How VM traffic goes through the node](#how-vm-traffic-goes-through-the-node)
  - [Layer 1 and Layer 2: Bridges, bonds, and VLANs](#layer-1-and-layer-2-bridges-bonds-and-vlans)
  - [Layer 3 and SDN](#layer-3-and-sdn)
  - [Proxmox firewall](#proxmox-firewall)
  - [Cluster and Ceph networks](#cluster-and-ceph-networks)
  - [Packet capture on Proxmox](#packet-capture-on-proxmox)
- [Troubleshooting procedures](#troubleshooting-procedures)
  - [Ping operates, and the TCP port test gives a timeout](#ping-operates-and-the-tcp-port-test-gives-a-timeout)
  - [The connection is refused immediately](#the-connection-is-refused-immediately)
  - [The handshake operates, and TLS or large transfers stop](#the-handshake-operates-and-tls-or-large-transfers-stop)
  - [The connection operates from one subnet and fails from a different subnet](#the-connection-operates-from-one-subnet-and-fails-from-a-different-subnet)
  - [Drops or slow performance occur at intervals](#drops-or-slow-performance-occur-at-intervals)
  - [The connection operates with the IP address and fails with the name](#the-connection-operates-with-the-ip-address-and-fails-with-the-name)
- [References](#references)

## Introduction and method

This guide gives procedures to find where network traffic stops. The procedures examine each OSI layer, from the physical layer to the application layer.

**Writing standard:** This guide uses ASD-STE100 Simplified Technical English, Issue 9. Commands, options, product names, and protocol terms are technical names. They do not change.

**Users:** Network engineers with mid-level skills. The users must know the command line, subnets, and TCP/IP.

**Operating systems:**

- Windows: PowerShell 5.1 or later, or cmd.
- Linux: Distributions with iproute2.
- macOS: Ventura or later.

iOS and iPadOS do not have a command shell. For these devices, examine the network side: the switch port, the access point, and the firewall logs. You can also capture iOS traffic from a Mac with `rvictl` (refer to Packet capture).

### Placeholders

The commands use these placeholders. Replace each placeholder with a real IP address before you use the command.

| Placeholder | Value |
| --- | --- |
| `<machines_ip>` | The IP address of the machine where you use the command |
| `<target_ip_local>` | The IP address of a target on the local or internal network, for example the server under test |
| `<target_ip_internet>` | The IP address of a target on the internet, for example 1.1.1.1 |
| `<gateway_ip>` | The IP address of the default gateway of the machine |
| `<client_ip>` | The IP address of the client. Use this placeholder in server-side captures. |
| `<dns_server_ip>` | The IP address of the DNS server that you test |
| `<network_card>` | The name of the network interface on Linux, for example eth0, ens192, or enp3s0. To show the names, use `ip -br link`. |
| `<vmkernel_nic>` | ESXi only. The name of a VMkernel interface, for example vmk0. To show the names, use `esxcli network ip interface list`. |
| `<switchport_id>` | ESXi only. The virtual switch port ID of a VM NIC. To find the ID, use `net-stats -l`. |
| `<port>` | The TCP or UDP port number of the service that you test, for example 443 |
| `<datastore>` | ESXi only. The name of a datastore with free space for capture files. To show the names, use `ls /vmfs/volumes`. |
| `<rule_number>` | pfSense only. The rule number from a firewall log entry, for example the number after `rule` in pflog0 output |
| `<table_name>` | pfSense only. The name of a pf table or alias, for example bogons. To show the names, use `pfctl -s Tables`. |
| `<vmid>` | Proxmox only. The numeric ID of a VM or container, for example 101. To show the IDs, use `qm list` or `pct list`. |
| `<node_name>` | Proxmox only. The name of a cluster node. To show the names, use `pvecm nodes`. |

**NOTE:** The Layer 3 path tests (traceroute, mtr, pathping, path MTU) use `<target_ip_internet>`. To test an internal path, use `<target_ip_local>` in its place. All other commands operate with the two target placeholders.

### Select a method

| Method | Use this method when | Start at |
| --- | --- | --- |
| **Divide and conquer (default)** | You do not know the location of the fault | Layer 3. Send a ping to the gateway, then to the target. If the ping is satisfactory, layers 1 to 3 operate on that path. If the ping fails, go down to layer 2 and layer 1. |
| Bottom-up | A new installation, a cable change, no link, or one host is unserviceable | Layer 1 |
| Top-down | One application fails and other applications operate correctly | Layer 7. Then go down to the port and the path. |

Use the divide-and-conquer method as the default. One ping divides the stack into two halves in approximately 5 seconds.

### General rules

1. Do the tests in the two directions. A firewall can be stateful in one direction only.
2. Use the same 5-tuple as the application: source IP, destination IP, protocol, source port, and destination port. A satisfactory ICMP test does not show that TCP/443 operates.
3. Change only one variable at a time.
4. Record each result: the command, the time, and the output.
5. Know the difference between a timeout and a refusal. A TCP RST shows that a device replied. No reply shows that a device dropped the packet. Refer to Firewall detection.
6. Use elevated privileges when a procedure tells you. On Windows, use Administrator. On Linux and macOS, use `sudo`.

## Decision flow

**One port test separates dropped, rejected, and app-layer faults.**

```mermaid
flowchart TD
    A[App connection fails] --> B{Gateway ARP + ping OK?}
    B -- no --> C["L1/L2 fault<br/>Link, CRC errors, ARP, VLAN"]
    B -- yes --> D{TCP trace reaches target?}
    D -- no --> E["L3 fault or path filter<br/>Routes, MTU, return path, last hop"]
    D -- yes --> F[TCP test to service port]
    F -- timeout --> G["Timeout = dropped<br/>Host FW, path FW, return route<br/>See Firewall detection"]
    F -- refused --> H["Refused = RST<br/>No listener or reject rule<br/>Examine bind and RST TTL"]
    F -- connected --> I["Connected = L4 OK<br/>Examine DNS, TLS, proxy, app<br/>See Layers 5-7"]
```

For the second decision, use a TCP trace to the service port. Many paths that operate correctly filter ICMP. For the three results of the port test, refer to Layer 4 and Firewall detection.

## Quick reference

Use this table to find the primary command for each layer and operating system. The layer sections give more commands.

| Layer | What the test shows | Windows | Linux | macOS |
| --- | --- | --- | --- | --- |
| L1 Physical | The link is up. The speed and duplex are correct. No errors occur. | `Get-NetAdapter \| fl Name,Status,LinkSpeed,FullDuplex` | `ethtool <network_card>` / `ip -s link` | `ifconfig en0` / `networksetup -getMedia en0` |
| L2 Data link | The neighbor MAC address resolves. The VLAN and MTU are correct. | `Get-NetNeighbor` / `arp -a` | `ip neigh` / `arping -I <network_card> <gateway_ip>` | `arp -an` / `ndp -an` |
| L3 Network | The address, route, reachability, and path are correct. | `Test-NetConnection <target_ip_internet> -TraceRoute` / `tracert -d` | `ip route get <target_ip_local>` / `mtr -n <target_ip_internet>` | `route -n get <target_ip_local>` / `traceroute -n <target_ip_internet>` |
| L4 Transport | The port is open. A listener is present. | `Test-NetConnection <target_ip_local> -Port 443` / `Get-NetTCPConnection -State Listen` | `nc -zv <target_ip_local> 443` / `ss -tulpn` | `nc -zv <target_ip_local> 443` / `lsof -nP -iTCP -sTCP:LISTEN` |
| Host firewall | The local rules let the traffic through. | `Get-NetFirewallProfile` / `Get-NetFirewallRule` | `nft list ruleset` / `iptables -L -nv` / `ufw status` | `/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate` / `pfctl -sr` |
| L5-L7 | The name resolves. TLS completes. The application replies. | `Resolve-DnsName` / `curl.exe -v` | `dig` / `openssl s_client` / `curl -v` | `dig` / `openssl s_client` / `curl -v` |
| Capture | The packet leaves one point and arrives at the next point. | `pktmon` / Wireshark | `tcpdump` | `tcpdump` / `pktap` |

Interface names are different on each system. Linux uses names such as `eth0`, `ens192`, and `enp3s0`. macOS uses `en0` and `en1`. To show the names, use `Get-NetAdapter`, `ip -br link`, or `networksetup -listallhardwareports`.

## Layer 1: Physical

Use this procedure to make sure that the link is up, with the correct speed and duplex. The error counters must not increase. A link that is up with CRC errors that increase can look like a firewall that drops packets.

### Windows

```powershell
# Link state, speed, duplex, driver
Get-NetAdapter | Format-List Name,InterfaceDescription,Status,LinkSpeed,FullDuplex,MediaConnectionState,DriverVersion

# Error and discard counters (do this two times, 60 s apart, then compare)
Get-NetAdapterStatistics -Name "Ethernet" | Format-List *Errors*,*Discard*
netstat -e

# Wi-Fi: signal, radio type, channel, BSSID
netsh wlan show interfaces

# Advanced NIC settings (speed/duplex forcing, offloads, jumbo frames)
Get-NetAdapterAdvancedProperty -Name "Ethernet"
```

### Linux

```bash
# Link detected, speed, duplex, autoneg
sudo ethtool <network_card>

# Brief state of all links, then per-interface counters
ip -br link
ip -s -s link show <network_card>

# NIC-level hardware counters (crc, align, fifo, missed)
sudo ethtool -S <network_card> | grep -Ei 'err|crc|drop|miss|fifo'

# SFP/optic diagnostics: Tx/Rx power, temperature (DOM-capable optics)
sudo ethtool -m <network_card>

# Kernel messages about link flaps or driver resets
sudo dmesg -T | grep -Ei '<network_card>|link (up|down)|reset'

# Wi-Fi
iw dev wlan0 link
```

### macOS

```bash
# Status, media (speed/duplex), MTU
ifconfig en0
networksetup -getMedia en0

# Per-interface error counters (Ierrs / Oerrs / Coll)
netstat -I en0 -b
netstat -i

# Hardware port to device mapping
networksetup -listallhardwareports

# Wi-Fi details (RSSI, noise, channel): hold Option and click the Wi-Fi icon, or:
system_profiler SPAirPortDataType
```

### Switch side (Cisco IOS example)

The host shows only one end of the cable. Examine the other end also.

```text
show interfaces Gi1/0/10                    ! CRC, input errors, runts, late collisions
show interfaces Gi1/0/10 counters errors
show interfaces status                      ! speed/duplex/VLAN per port, err-disabled
show interfaces Gi1/0/10 transceiver detail ! optic Rx/Tx dBm
test cable-diagnostics tdr interface Gi1/0/10
show cable-diagnostics tdr interface Gi1/0/10
show logging | include Gi1/0/10
```

### Results and possible causes

| Symptom | Possible cause |
| --- | --- |
| The number of CRC or FCS errors increases | Bad cable, bad connector, dirty fiber, or electromagnetic interference |
| Late collisions occur, and one end is at half duplex | Duplex mismatch. One end has a fixed setting and one end uses auto-negotiation. |
| The link speed is 100 Mb/s on a gigabit link | A damaged wire pair. Gigabit Ethernet uses all 4 pairs. |
| The port state is `err-disabled` | Port security, BPDU guard, or link-flap detection on the switch |
| The optic Rx power is less than the low-alarm threshold of the module | Dirty or damaged fiber, incorrect optic type, or a cable run that is too long |
| Link flaps show in `dmesg` or in the switch log | Cable, NIC power management, or a defective optic |

**Satisfactory result:**

- The link is up.
- The speed and duplex are the same at the two ends.
- The error counters do not change between two readings under load.

## Layer 2: Data link

Use this procedure to make sure that:

- The host can find the MAC address of its gateway.
- The host is in the correct VLAN.
- Frames of the expected size go across the segment.

If the ARP entry for the gateway is incomplete, layer 3 cannot operate. The firewall rules have no effect on this fault.

### Windows

```powershell
# ARP (IPv4) and NDP (IPv6) neighbor tables; State should be Reachable/Stale, not Incomplete/Unreachable
Get-NetNeighbor -AddressFamily IPv4 | Sort-Object State
arp -a

# Flush and force fresh resolution of the gateway
arp -d *
ping -n 1 <gateway_ip>
Get-NetNeighbor -IPAddress <gateway_ip>

# MAC of local NIC and VLAN ID (if the driver tags)
Get-NetAdapter | Format-Table Name,MacAddress,VlanID

# MTU per interface
netsh interface ipv4 show subinterfaces

# Duplicate IP detection (Windows logs a conflict as event 4199)
Get-WinEvent -FilterHashtable @{LogName='System'; Id=4199} -MaxEvents 5
```

### Linux

```bash
# Neighbor table: REACHABLE/STALE good, INCOMPLETE/FAILED bad
ip neigh show
ip -6 neigh show

# Active ARP probe straight at L2 (bypasses routing table)
sudo arping -I <network_card> -c 3 <gateway_ip>

# Duplicate address detection: any reply means someone else owns this IP
sudo arping -D -I <network_card> -c 3 <machines_ip>

# VLAN sub-interfaces and tags
ip -d link show type vlan
cat /proc/net/vlan/config

# Bridge / MAC forwarding table on a Linux bridge or hypervisor
bridge fdb show
bridge vlan show

# MTU
ip link show <network_card> | grep -o 'mtu [0-9]*'

# Watch ARP on the wire
sudo tcpdump -eni <network_card> arp or icmp6
```

### macOS

```bash
# ARP and NDP tables
arp -an
ndp -an

# Clear ARP cache and re-resolve
sudo arp -a -d
ping -c 1 <gateway_ip>
arp -n <gateway_ip>

# MAC, MTU, VLAN interfaces
ifconfig en0 | grep -E 'ether|mtu'
networksetup -listVLANs

# Watch ARP with link-layer headers
sudo tcpdump -eni en0 arp
```

### Switch side (Cisco IOS example)

```text
show mac address-table address <host_mac>   ! learned on the expected port and VLAN?
show mac address-table interface Gi1/0/10
show vlan brief                             ! access port in the right VLAN?
show interfaces trunk                       ! VLAN allowed and active on the trunk?
show spanning-tree vlan 20                  ! port forwarding, not blocking?
show ip arp <machines_ip>                       ! on the L3 gateway/SVI
show port-security interface Gi1/0/10
show ip dhcp snooping binding               ! DAI / DHCP snooping can silently drop ARP
show ip arp inspection statistics
```

### Results and possible causes

| Symptom | Possible cause |
| --- | --- |
| The gateway entry is `INCOMPLETE` or `Unreachable` | Incorrect VLAN, trunk pruning, STP blocking state, port security, or the gateway is down |
| The gateway MAC address changes frequently | Duplicate IP address or ARP spoofing. Examine the `arping -D` output and the switch logs. |
| The switch learns the MAC address on an incorrect port or VLAN | A patch error, or an incorrect access or trunk port configuration |
| ARP operates, but large transfers stop | MTU mismatch on the segment. Refer to Path MTU in Layer 3. |
| ARP requests get no reply, but only for some hosts | Dynamic ARP Inspection or private VLAN isolation |

**NOTE:** Layer 2 also has filters. Port security, DAI, private VLANs, VACLs, and hypervisor security groups can drop frames. These filters drop frames before an L3 firewall gets them. Many of these filters do not record drops by default.

**Satisfactory result:**

- The gateway IP address resolves to a stable, expected MAC address.
- The switch learns the host MAC address on the correct port and VLAN.

## Layer 3: Network

Use this procedure to make sure that:

- The addresses are correct.
- The host uses the correct route.
- The target is reachable.
- The path MTU is sufficient.

Do the tests from near to far: loopback, own IP address, gateway, a known-good remote host, then the target.

### Reachability sequence

```text
ping 127.0.0.1        -> TCP/IP stack works
ping <machines_ip>          -> interface bound correctly
ping <gateway_ip>         -> L1/L2 to first hop good
ping <target_ip_internet>  -> routing/NAT out works
ping <target_ip_local>          -> target path (ICMP may be filtered; not conclusive)
```

### Windows

```powershell
# Addressing, gateway, DNS servers, DHCP lease
ipconfig /all
Get-NetIPConfiguration -Detailed

# Which route and source IP will be used for this destination?
Find-NetRoute -RemoteIPAddress <target_ip_local>
route print

# Reachability + route trace in one
Test-NetConnection <target_ip_internet> -TraceRoute
tracert -d <target_ip_internet>

# Per-hop loss over time (ICMP; takes ~25 s per hop)
pathping -n <target_ip_internet>

# Path MTU: 1472 payload + 28 header = 1500; lower until it passes
ping -f -l 1472 <target_ip_internet>
```

### Linux

```bash
# Addressing and routes
ip -br addr
ip route show
ip -6 route show

# Exact route, source IP, and interface chosen (honors policy routing)
ip route get <target_ip_local>
ip rule show                     # policy routing tables (VPNs, multi-homed hosts)

# Reverse-path filtering silently drops asymmetric traffic
sysctl net.ipv4.conf.all.rp_filter net.ipv4.conf.<network_card>.rp_filter

# Continuous per-hop loss/latency (ICMP, then TCP to the real service port)
mtr -n -c 100 -r <target_ip_internet>
mtr -n -T -P 443 -c 100 -r <target_ip_internet>

# Traceroute variants: UDP (default), ICMP, TCP SYN to port 443
traceroute -n <target_ip_internet>
sudo traceroute -n -I <target_ip_internet>
sudo traceroute -n -T -p 443 <target_ip_internet>

# Path MTU discovery
ping -M do -s 1472 -c 3 <target_ip_internet>
tracepath -n <target_ip_internet>
```

### macOS

```bash
# Addressing and routes
ifconfig | grep -E '^[a-z]|inet '
netstat -rn -f inet

# Route, interface, and gateway for a destination
route -n get <target_ip_local>

# Traceroute: UDP default, ICMP, or TCP
traceroute -n <target_ip_internet>
traceroute -n -I <target_ip_internet>
sudo traceroute -n -P tcp -p 443 <target_ip_internet>

# Path MTU (-D sets Don't Fragment)
ping -D -s 1472 -c 3 <target_ip_internet>

# mtr via Homebrew
sudo mtr -n -T -P 443 -r <target_ip_internet>
```

### Traceroute results

| Result | Meaning |
| --- | --- |
| `* * *` on one hop in the middle, and the subsequent hops reply | That router limits or ignores TTL-expired replies. This is not a fault. |
| `* * *` from hop N to the end, with all protocols | The traffic stops at hop N or after it. Possible causes: routing hole, ACL, or firewall. |
| The ICMP or UDP trace stops, but the TCP/443 trace completes | A firewall lets the service through but filters probes. The path is serviceable. |
| Loss starts at hop N **and continues to the end** | Real loss occurs at hop N. Loss on one hop only is control-plane deprioritization. |
| The same hops repeat (A, B, A, B) | Routing loop |
| `!H`, `!N`, `!X` (Linux) or `!P` (macOS IPv6) | Host unreachable, network unreachable, or administratively prohibited. An ACL or a firewall rejects the traffic. |
| A large increase in latency continues to the end | Long distance or a congested link at that hop |

### Path MTU and asymmetric routing

**PMTU black hole:** Small pings and the TCP handshake operate. TLS or large transfers stop. A device drops ICMP "fragmentation needed" (type 3, code 4) or IPv6 "packet too big".

To find the fault:

1. Find the largest DF packet size that goes through.
2. Compare that size with the tunnel overhead (IPsec, GRE, VXLAN, WireGuard).
3. To correct the fault, use MSS clamping or let that ICMP type through.

**Asymmetric routing:**

1. Do a `traceroute` from the two ends.
2. Compare the forward path and the return path.

If the return path goes through a different firewall, that firewall did not see the SYN. Thus, it drops the SYN-ACK as out of state. On multi-homed Linux hosts, `rp_filter=1` causes the same result.

**Satisfactory result:**

- The IP address, mask, and gateway are correct.
- `ip route get` (or the equivalent command) selects the expected interface.
- The target, or the last router before it, replies.
- 1500-byte DF packets go through, or you know the reduced MTU.

## Layer 4: Transport

Use this procedure to make sure that the service port is open on the server and reachable from the client. Put each failure into one of three groups: connected, refused, or timeout. This result is the most useful indication of a firewall.

### Server side: find the listener

| OS | Command | Make sure that |
| --- | --- | --- |
| Windows | `Get-NetTCPConnection -State Listen -LocalPort 443` then `Get-Process -Id <OwningProcess>` | The service binds to `0.0.0.0`, `::`, or the correct IP address, not to `127.0.0.1` only |
| Windows | `netstat -ano \| findstr :443` / `Get-NetUDPEndpoint -LocalPort 53` | The expected process owns the port |
| Linux | `sudo ss -tulpn \| grep :443` | The process name and the bind address are correct |
| macOS | `sudo lsof -nP -iTCP:443 -sTCP:LISTEN` / `netstat -anv -p tcp \| grep LISTEN` | The process name and the bind address are correct |

**NOTE:** If a service binds only to `127.0.0.1`, all local tests are satisfactory and all remote tests fail. Examine this condition before you examine the firewalls.

### Client side: TCP port tests

**Windows**

```powershell
# Built in; TcpTestSucceeded True/False, plus the source interface used
Test-NetConnection <target_ip_local> -Port 443 -InformationLevel Detailed

# Faster, with an explicit timeout (Test-NetConnection waits ~21 s on drops)
$c = New-Object Net.Sockets.TcpClient
$c.ConnectAsync('<target_ip_local>',443).Wait(3000); $c.Connected; $c.Close()

# Legacy telnet client (optional feature)
telnet <target_ip_local> 443
```

**Linux**

```bash
nc -zv -w 3 <target_ip_local> 443

# No netcat? Bash built-in
timeout 3 bash -c '</dev/tcp/<target_ip_local>/443' && echo open || echo closed/filtered

# nmap distinguishes open / closed / filtered explicitly
sudo nmap -Pn -sS -p 443,8443 <target_ip_local>

# Retransmits and RTT on live connections (stalls, loss)
ss -ti dst <target_ip_local>
```

**macOS**

```bash
# -G sets connect timeout on macOS netcat
nc -zv -G 3 <target_ip_local> 443

# nmap via Homebrew
sudo nmap -Pn -sS -p 443 <target_ip_local>
```

### UDP tests

UDP does not use a handshake. Thus, no reply can mean that the port is open and silent. It can also mean that a device filters the port. Use a probe for the specific protocol. Do not use only a port test.

| Service | Test |
| --- | --- |
| DNS 53 | `Resolve-DnsName example.com -Server <dns_server_ip>` / `dig @<dns_server_ip> example.com` |
| NTP 123 | `w32tm /stripchart /computer:<target_ip_local> /samples:3` / `ntpdate -q <target_ip_local>` or `chronyc` / `sntp <target_ip_local>` (macOS) |
| SNMP 161 | `snmpget -v2c -c <community> <target_ip_local> sysUpTime.0` |
| Other | Linux/macOS `nc -zuv <target_ip_local> 514`; Windows [PortQry](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/portqry-command-line-port-scanner-v2) `portqry -n <target_ip_local> -e 514 -p udp`; `nmap -sU -p 514 <target_ip_local>` |

An ICMP port-unreachable reply shows that the host is reachable and the port is closed. No reply does not give a result.

### Results

| The client shows | On the wire | Meaning |
| --- | --- | --- |
| Connected | SYN, SYN-ACK, ACK | The path and the port are open. The problem is above layer 4. |
| **Connection refused** (fast) | SYN, then RST | The host received the SYN and no service listens. Or, a firewall *rejects* the SYN with a TCP RST. |
| **Timeout** (slow) | SYN, SYN retransmits, no reply | A device **dropped** the packet or the reply. Possible causes: firewall or ACL drop, routing hole, or asymmetric path. |
| No route, or administratively prohibited | SYN, then ICMP type 3 (code 13 = administratively prohibited) | A router or a firewall *rejects* the traffic. |
| Connects, then resets or stops | The handshake is satisfactory. An RST or a stop occurs after data. | IPS or NGFW App-ID, TLS inspection, PMTU black hole, or the application |

**Satisfactory result:**

- The listener is on the server.
- The client TCP test is satisfactory from the real source subnet.
- The IPv4 and IPv6 results are the same, if the network uses the two.

## Firewall detection

Use these three steps to find the filter:

1. Examine the host firewalls at the two ends.
2. Find the hop where the specific port stops.
3. Make sure of the result with the logs or the policy tracer of that device.

**CAUTION:** DO NOT DISABLE A FIREWALL ON A PRODUCTION HOST TO DO A TEST. IF YOU DISABLE THE FIREWALL, THE HOST IS OPEN TO ATTACK. Add a temporary allow rule for the specific flow, with logging. Remove the rule after the test.

### Step 1: Host firewalls

**Windows (Defender Firewall / WFP)**

```powershell
# Which profile is active, and is it enforcing?
Get-NetConnectionProfile
Get-NetFirewallProfile | Format-Table Name,Enabled,DefaultInboundAction,DefaultOutboundAction,LogBlocked

# Enabled rules touching port 443
Get-NetFirewallPortFilter | Where-Object LocalPort -eq 443 | Get-NetFirewallRule |
  Where-Object Enabled -eq True | Format-Table DisplayName,Direction,Action,Profile

# Turn on drop logging, then read the log
Set-NetFirewallProfile -All -LogBlocked True -LogFileName "%systemroot%\system32\LogFiles\Firewall\pfirewall.log"
Get-Content "$env:SystemRoot\system32\LogFiles\Firewall\pfirewall.log" -Tail 30 -Wait

# WFP-level audit: catches drops from ANY filter (third-party, IPsec, EDR), events 5152/5157
auditpol /set /subcategory:"Filtering Platform Packet Drop" /failure:enable
auditpol /set /subcategory:"Filtering Platform Connection" /failure:enable
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=5152,5157} -MaxEvents 20 | Format-List TimeCreated,Message

# Dump the full WFP filter state (large XML; shows which provider owns each filter)
netsh wfp show state file=wfpstate.xml
```

Event 5157 shows the **Filter Run-Time ID**. Find this ID in `wfpstate.xml`. The entry shows the rule or the third-party product that dropped the connection.

**Linux (nftables / iptables / ufw / firewalld)**

```bash
# Which front end is in use?
sudo nft list ruleset | head -50
sudo iptables -L -nv --line-numbers        # watch the pkts/bytes counters
sudo iptables -t nat -L -nv                # DNAT/SNAT surprises
sudo ufw status verbose
sudo firewall-cmd --get-active-zones && sudo firewall-cmd --list-all

# Find the matching rule: set the counters to zero, do the test, then find the counter that changed
sudo iptables -Z && <run test> && sudo iptables -L -nv | awk '$1>0'

# Log drops for one port (temporary)
sudo iptables -I INPUT 1 -p tcp --dport 443 -j LOG --log-prefix "FW443 "
sudo journalctl -kf | grep FW443

# nftables packet trace through every chain
sudo nft add table inet trace_t
sudo nft add chain inet trace_t pre '{ type filter hook prerouting priority -350; }'
sudo nft add rule inet trace_t pre tcp dport 443 meta nftrace set 1
sudo nft monitor trace
sudo nft delete table inet trace_t        # clean up

# Connection tracking: is the flow known, and in what state?
sudo conntrack -L -p tcp --dport 443
sudo conntrack -S                          # 'insert_failed' / 'drop' = table exhaustion
```

**macOS (Application Firewall + pf)**

```bash
# Application Firewall (per-app, inbound only)
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --getblockall
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --getstealthmode   # stealth = drops ICMP and closed-port probes
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --listapps

# Packet filter (pf): enabled? which rules? which states?
sudo pfctl -s info
sudo pfctl -sr
sudo pfctl -ss | grep <target_ip_local>

# Content filters and network extensions (Little Snitch, LuLu, EDR, VPN clients)
systemextensionsctl list
scutil --nc list

# Application Firewall log stream
log stream --info --predicate 'subsystem == "com.apple.alf"'
```

**NOTE:** Other host components can also stop traffic: EDR network containment, VPN clients with split-tunnel or kill-switch rules, SELinux (`ausearch -m avc -ts recent`), and Windows IPsec policies (`Get-NetIPsecRule`).

### Step 2: Find the filtering hop

```bash
# TCP traceroute to the real port. The last hop that replies is at the filter or immediately before it.
sudo traceroute -n -T -p 443 <target_ip_local>          # Linux
sudo traceroute -n -P tcp -p 443 <target_ip_local>      # macOS
sudo nmap -Pn -sS -p 443 --traceroute --reason <target_ip_local>   # all OSes (nmap for Windows works too)

# Compare an allowed port with the port that fails. The filter is where the paths become different.
sudo traceroute -n -T -p 22 <target_ip_local>

# open / closed / filtered with the reason (syn-ack, reset, no-response, admin-prohibited)
sudo nmap -Pn -sS -p 22,80,443,3389 --reason <target_ip_local>

# ACK scan: 'unfiltered' = no stateful firewall in path; 'filtered' = stateful device present
sudo nmap -Pn -sA -p 443 --reason <target_ip_local>
```

**Find a forged RST.** Many firewalls send an RST in place of the target. Compare the TTL values:

```bash
sudo hping3 -S -p 443 -c 3 <target_ip_local>     # note ttl= on the RST
sudo hping3 -S -p 22  -c 3 <target_ip_local>     # note ttl= on a real SYN-ACK from the host
```

If the TTL of the RST is different from the TTL of real replies from the host (for example, 62 and 52), a nearer device forged the RST. On Windows, read the same field in a Wireshark capture.

### Step 3: Make sure of the result on the device

Use the packet tracer of the firewall with the exact 5-tuple. The tracer shows the rule that matches. It does not send real traffic.

| Platform | Command |
| --- | --- |
| Cisco ASA / FTD | `packet-tracer input inside tcp <machines_ip> 51000 <target_ip_local> 443 detailed` |
| Cisco IOS ACL | `show access-lists` (hit counters) / `show ip interface Gi0/1 \| include access list` |
| Palo Alto PAN-OS | `test security-policy-match from trust to untrust source <machines_ip> destination <target_ip_local> protocol 6 destination-port 443` |
| FortiGate | `diagnose debug flow filter addr <target_ip_local>`, then `diagnose debug flow trace start 20` and `diagnose debug enable` |
| pfSense / OPNsense | Status > System Logs > Firewall; Diagnostics > States; `pfctl -ss` |
| AWS | VPC Reachability Analyzer; VPC Flow Logs `action = REJECT`. Examine the security group and the NACL. NACLs are stateless, thus you must allow the return ports. |
| Azure | Network Watcher **IP flow verify** and **Next hop**; NSG flow logs |
| GCP | Connectivity Tests; firewall rules logging |

**Satisfactory result:** One of these conditions is true:

- You can identify the device and the rule that drop the flow.
- A packet capture shows the packet as it leaves the client and arrives at the server. This result shows that no firewall between them drops the packet.

## Layers 5-7: Session, presentation, application

Use this procedure to make sure that:

- The name resolves to the IP address that you tested.
- TLS completes with the expected certificate.
- The application replies.

If layer 4 is satisfactory and the application fails, the cause is usually DNS, a proxy, TLS inspection, or an NGFW application rule.

### DNS

| Task | Windows | Linux | macOS |
| --- | --- | --- | --- |
| Resolve via OS resolver (hosts file, cache, search suffix) | `Resolve-DnsName app.corp.local` | `getent hosts app.corp.local` | `dscacheutil -q host -a name app.corp.local` |
| Query a specific server directly | `Resolve-DnsName app.corp.local -Server <dns_server_ip> -DnsOnly` | `dig @<dns_server_ip> app.corp.local +short` | `dig @<dns_server_ip> app.corp.local +short` |
| Which DNS servers are in use | `Get-DnsClientServerAddress` | `resolvectl status` / `cat /etc/resolv.conf` | `scutil --dns` |
| Force TCP/53 (tests firewall on TCP DNS) | `nslookup -vc app.corp.local <dns_server_ip>` | `dig +tcp @<dns_server_ip> app.corp.local` | `dig +tcp @<dns_server_ip> app.corp.local` |
| Flush cache | `Clear-DnsClientCache` | `resolvectl flush-caches` | `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder` |
| Hosts file | `C:\Windows\System32\drivers\etc\hosts` | `/etc/hosts` | `/etc/hosts` |

If the OS resolver and a direct `dig` give different answers, examine these possible causes: a hosts file entry, an old cache entry, split DNS, or resolvers from a VPN.

### TLS

```bash
# Handshake, cert chain, negotiated protocol and cipher (Linux, macOS, Windows with OpenSSL/Git Bash)
openssl s_client -connect <target_ip_local>:443 -servername app.example.com -showcerts </dev/null

# Force a protocol version to find a mismatch
openssl s_client -connect <target_ip_local>:443 -servername app.example.com -tls1_2 </dev/null
openssl s_client -connect <target_ip_local>:443 -servername app.example.com -tls1_3 </dev/null

# Expiry and issuer only
openssl s_client -connect <target_ip_local>:443 -servername app.example.com </dev/null 2>/dev/null | openssl x509 -noout -issuer -subject -dates
```

```powershell
# Windows native (curl.exe ships with Windows 10 1803+ and uses Schannel)
curl.exe -v https://app.example.com/ 2>&1 | Select-String 'SSL|TLS|issuer|subject|expire'
```

**TLS inspection:** Examine the certificate issuer. If the issuer is the CA of your company firewall (for example, "Palo Alto Decryption CA"), a middlebox terminates the TLS session. Applications with certificate pinning can fail behind this middlebox and show no error.

### HTTP and application checks

```bash
# Verbose request with timing breakdown
curl -sv -o /dev/null -w 'dns:%{time_namelookup} tcp:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer} total:%{time_total} code:%{http_code}\n' https://app.example.com/

# Bypass DNS and hit a specific backend IP with the right SNI/Host header
curl -v --resolve app.example.com:443:<target_ip_local> https://app.example.com/health

# Bypass any configured proxy
curl -v --noproxy '*' https://app.example.com/
```

On Windows, use `curl.exe`. In PowerShell 5.1, `curl` is an alias for `Invoke-WebRequest`. The `curl.exe` options are the same as on Linux and macOS.

### Proxies

| OS | Show system proxy |
| --- | --- |
| Windows | `netsh winhttp show proxy` (services) and `Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' \| fl ProxyEnable,ProxyServer,AutoConfigURL` (user) |
| Linux | `env \| grep -i _proxy` |
| macOS | `scutil --proxy` / `networksetup -getwebproxy Wi-Fi` |

### Session-layer protocols

```text
SSH:   ssh -vvv user@<target_ip_local>                      (shows where negotiation stops)
RDP:   Test-NetConnection <target_ip_local> -CommonTCPPort RDP
SMB:   Test-NetConnection <target_ip_local> -CommonTCPPort SMB / smbclient -L //<target_ip_local> -U user
LDAP:  ldapsearch -H ldaps://<target_ip_local> -x -b '' -s base   (Linux/macOS)
```

**Satisfactory result:**

- The OS resolver and the authoritative server give the same answer.
- TLS completes with the expected issuer and SNI.
- The application gives a valid response, for example HTTP 200 from a health endpoint.

## Packet capture: find where traffic stops

Capture at the two ends at the same time. If one point sends a packet and the next point does not receive it, the fault is between the two points. This evidence shows if the fault is in the network or on the server.

### Two-point capture procedure

1. Start a capture on the **client**. Use a filter for the client IP address and the service port.
2. At the same time, start a capture on the **server** with the same filter.
3. If possible, also capture between the two hosts. Use a SPAN port, a mirror port, or a firewall capture.
4. Do the operation that fails one time.
5. Stop all captures.
6. Compare the SYN, SYN-ACK, and first data packets.

| Client capture | Server capture | Location of the fault |
| --- | --- | --- |
| The SYN leaves | The SYN does not arrive | **In the path**: network firewall, ACL, routing, or NAT |
| The SYN leaves | The SYN arrives. The server sends no SYN-ACK. | **Server host**: host firewall, WFP or EDR filter, or no listener |
| The SYN leaves | The SYN arrives. The server sends an RST. | **Server**: no service listens on that IP address and port |
| The SYN leaves. An RST comes back. | The SYN does not arrive | **A path device forges the RST** (reject rule) |
| The SYN leaves. No reply comes back. | The server sends a SYN-ACK | **Return path**: asymmetric routing, out-of-state drop, or client host firewall |
| The handshake completes | The server retransmits large packets | PMTU black hole or MSS problem |
| The SYN does not leave | Not applicable | **Client host**: local firewall, incorrect route, proxy, or VPN |

### Windows

```powershell
# pktmon (built in since Windows 10 2004): filter, capture, convert to pcapng for Wireshark
pktmon filter remove
pktmon filter add -i <target_ip_local> -t TCP -p 443
pktmon start --capture -p 0          # -p 0 = full packets; add --type drop to log only dropped packets
# ... reproduce ...
pktmon stop
pktmon pcapng PktMon.etl -o client.pcapng     # older builds: pktmon etl2pcap PktMon.etl

# Per-component counters, including where in the stack packets were dropped
pktmon counters

# Alternative: netsh trace (works on older builds)
netsh trace start capture=yes IPv4.Address=<target_ip_local> tracefile=C:\temp\trace.etl maxsize=512
netsh trace stop

# Wireshark / tshark if installed
tshark -i Ethernet -f "host <target_ip_local> and tcp port 443" -w client.pcapng
```

### Linux

```bash
# Full capture to file
sudo tcpdump -ni any host <client_ip> and tcp port 443 -w server.pcap

# Live: only SYNs and RSTs (quick handshake view)
sudo tcpdump -ni <network_card> 'host <client_ip> and (tcp[tcpflags] & (tcp-syn|tcp-rst) != 0)'

# ICMP errors that explain drops (unreachable, admin prohibited, frag needed)
sudo tcpdump -ni <network_card> 'icmp[icmptype] == icmp-unreach'

# Kernel drop counters (compare before and after the test)
nstat -az | grep -Ei 'drop|overflow|retrans'
```

### macOS

```bash
# Standard capture
sudo tcpdump -ni en0 host <target_ip_local> and tcp port 443 -w client.pcap

# pktap: capture on all interfaces and tag each packet with the process name
sudo tcpdump -i pktap,all -k NP host <target_ip_local>

# iPhone/iPad (Remote Virtual Interface; needs Xcode command line tools, device on USB)
rvictl -s <device-UDID>
sudo tcpdump -ni rvi0 -w ios.pcap
rvictl -x <device-UDID>
```

### Useful Wireshark display filters

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0          # connection attempts
tcp.flags.reset == 1                               # resets (check ip.ttl for forged RSTs)
tcp.analysis.retransmission                        # loss or silent drops
icmp.type == 3                                     # destination unreachable (code 4 = frag needed, 13 = admin prohibited)
tls.handshake.type == 1                            # Client Hello (check SNI)
tls.alert_message                                  # TLS failures
```

## VMware ESXi host

Use these commands in the ESXi Shell or in an SSH session on the host. They examine the physical uplinks, the virtual switches, the VMkernel interfaces, and the ESXi firewall. On ESXi, `<network_card>` is a physical uplink name, for example `vmnic0`.

**NOTE:** A VM can lose traffic in the virtual switch before the traffic gets to a physical port. Examine the host when the physical network is satisfactory and the VM traffic still stops.

### Layer 1: Physical uplinks

```bash
# All physical NICs: link state, speed, duplex, driver, MAC
esxcli network nic list

# One NIC in detail (auto-negotiation, firmware, driver version)
esxcli network nic get -n <network_card>

# Error and drop counters (do this two times, 60 s apart, then compare)
esxcli network nic stats get -n <network_card>

# CDP/LLDP information: the switch name and port at the other end of the cable
vim-cmd hostsvc/net/query_networkhint --pnic-name=<network_card>
```

### Layer 2: Virtual switches and VLANs

```bash
# Standard vSwitches: uplinks, MTU, port groups
esxcli network vswitch standard list

# Port groups and their VLAN IDs (0 = untagged, 4095 = all VLANs)
esxcli network vswitch standard portgroup list

# Distributed switches (vDS)
esxcli network vswitch dvs vmware list

# Security policy: promiscuous mode, MAC address changes, forged transmits
esxcli network vswitch standard policy security get -v vSwitch0

# Teaming and failover policy (active and standby uplinks)
esxcli network vswitch standard policy failover get -v vSwitch0

# Map each VM NIC and VMkernel port to its switch port ID and MAC address
net-stats -l

# ARP table of the VMkernel network stack
esxcli network ip neighbor list
```

**NOTE:** The vSwitch security policy is a layer 2 filter. If "Forged transmits" or "MAC address changes" is set to Reject, the vSwitch drops frames from nested hypervisors, firewall VMs, and VMs that use a virtual MAC address.

### Layer 3: VMkernel interfaces and routes

```bash
# VMkernel interfaces: port group, MTU, netstack
esxcli network ip interface list
esxcli network ip interface ipv4 get

# Routes and network stacks (default, vmotion, provisioning, NSX)
esxcli network ip route ipv4 list
esxcli network ip netstack list

# Ping from a specific VMkernel interface
vmkping -I <vmkernel_nic> <target_ip_local>

# Ping from a different network stack (example: vMotion)
vmkping ++netstack=vmotion -I <vmkernel_nic> <target_ip_local>

# Path MTU with Don't Fragment: 1472 for MTU 1500, 8972 for MTU 9000
vmkping -I <vmkernel_nic> -d -s 1472 <target_ip_local>
vmkping -I <vmkernel_nic> -d -s 8972 <target_ip_local>

# Traceroute from the host
traceroute -n <target_ip_local>
```

### Layer 4 and the ESXi firewall

```bash
# Open connections and listeners on the host
esxcli network ip connection list | grep <port>

# TCP port test from the host
nc -z -w 3 <target_ip_local> <port>

# ESXi firewall state and default action
esxcli network firewall get

# Rulesets: enabled or disabled, and which ones allow all IP addresses
esxcli network firewall ruleset list
esxcli network firewall ruleset allowedip list

# Ports in one ruleset (example: sshServer)
esxcli network firewall ruleset rule list -r sshServer
```

The ESXi firewall controls traffic to and from the host only. It does not filter VM traffic. If NSX is installed, the NSX distributed firewall filters VM traffic. To see the NSX filters on a VM NIC, use `summarize-dvfilter`.

### Packet capture on ESXi

**CAUTION:** WRITE CAPTURE FILES TO A DATASTORE, NOT TO /tmp. A LARGE CAPTURE CAN FILL THE HOST RAMDISK. Use `-c` to limit the number of packets.

```bash
# Capture on a physical uplink, both directions (ESXi 6.7 and later: --dir 2)
pktcap-uw --uplink <network_card> --dir 2 --ip <target_ip_local> -c 1000 -o /vmfs/volumes/<datastore>/uplink.pcap

# Capture on a VM NIC port (port ID from net-stats -l)
pktcap-uw --switchport <switchport_id> --dir 2 -c 1000 -o /vmfs/volumes/<datastore>/vm.pcap

# Capture on a VMkernel interface
pktcap-uw --vmk <vmkernel_nic> --dir 2 -c 1000 -o /vmfs/volumes/<datastore>/vmk.pcap

# Capture only the packets that the host drops
pktcap-uw --capture Drop -c 1000 -o /vmfs/volumes/<datastore>/drops.pcap

# Live view on a VMkernel interface
tcpdump-uw -i <vmkernel_nic> -nn host <target_ip_local>

# Live drop counters: start esxtop, push n for the network view, read %DRPTX and %DRPRX
esxtop
```

To find where the host drops a VM packet, capture at the VM switch port and at the uplink at the same time. If the packet is at the switch port and not at the uplink, the vSwitch, its security policy, or a dvfilter dropped it.

## pfSense

Use these commands in the pfSense shell (console menu option 8, or SSH). pfSense uses FreeBSD and the pf packet filter. On pfSense, `<network_card>` is a FreeBSD interface name, for example `igb0`, `vmx0`, or `igb0.20` for VLAN 20. To match interface names to WAN, LAN, and OPT names, use the console menu or **Interfaces > Assignments**.

**CAUTION:** DO NOT USE `pfctl -d` TO DO A TEST. THIS COMMAND STOPS ALL FILTER RULES AND ALL NAT. Users lose internet access, and the firewall is open.

### Layer 1 and Layer 2

```bash
# Link state, media (speed/duplex), MTU, MAC, VLAN parent
ifconfig <network_card>

# Input and output errors and drops per interface
netstat -I <network_card> -d
netstat -i

# ARP table and NDP table
arp -an
ndp -an

# VLAN interfaces and their tags
ifconfig -g vlan
```

### Layer 3

```bash
# Routing table and gateway for a destination
netstat -rn
route -n get <target_ip_local>

# Ping and traceroute from a specific source address (a specific interface)
ping -S <machines_ip> <target_ip_local>
traceroute -n -s <machines_ip> <target_ip_internet>

# Path MTU with Don't Fragment
ping -D -s 1472 <target_ip_internet>
```

In the pfSense commands, `<machines_ip>` is the IP address of the pfSense interface that you send from. Without `-S`, pfSense uses the address of the interface that has the route, which can give a false result.

### Firewall rules, NAT, and states

```bash
# Filter state and counters
pfctl -si

# Loaded rules with rule numbers and hit counters (Evaluations, Packets, States)
pfctl -vvsr

# Find one rule by its number (from the firewall log)
pfctl -vvsr | grep -A 3 '@<rule_number>'

# NAT and port forward rules
pfctl -vvsn

# Current states for a host
pfctl -ss | grep <target_ip_local>
pfctl -vss | grep -A 2 <target_ip_local>

# Tables (aliases, bogons, blocked hosts from Snort or Suricata)
pfctl -s Tables
pfctl -t <table_name> -T show
pfctl -t <table_name> -T test <target_ip_local>
```

### Firewall logs

```bash
# Live view of packets that the rules log, with the rule number
tcpdump -n -e -ttt -i pflog0

# Live view for one host
tcpdump -n -e -ttt -i pflog0 host <target_ip_local>

# Firewall log file (pfSense 2.5 and later use plain text logs)
tail -f /var/log/filter.log
```

By default, pfSense logs the packets that the default deny rule blocks. It does not log the packets that pass. To log a pass rule, edit the rule and select **Log packets that are handled by this rule**.

### Packet capture and port tests

```bash
# Capture on one interface (write the file to /tmp, then download it)
tcpdump -ni <network_card> host <target_ip_local> -c 1000 -w /tmp/pfsense.pcap

# Capture on the inside and outside interfaces at the same time to see NAT and drops
tcpdump -ni <network_card> host <target_ip_local> and port 443

# TCP port test from the firewall
nc -z -w 3 <target_ip_local> 443
```

### GUI equivalents

| Task | GUI menu |
| --- | --- |
| Find which rule blocked a packet | Status > System Logs > Firewall (click the action icon to see the rule) |
| Show and delete states | Diagnostics > States; Diagnostics > States Summary |
| Capture packets | Diagnostics > Packet Capture |
| Test a TCP port | Diagnostics > Test Port |
| Ping or traceroute from an interface | Diagnostics > Ping; Diagnostics > Traceroute |
| Show routes | Diagnostics > Routes |
| Show the loaded ruleset | Diagnostics > pfTop; Status > Filter Reload |

**NOTE:** If pfSense is a VM on ESXi with `vmx` interfaces, disable hardware checksum offload (**System > Advanced > Networking**). Checksum offload can cause dropped or corrupt packets on some versions. After a rule change, existing states continue. To apply a new block rule to an active connection, delete the states for that host (Diagnostics > States, or `pfctl -k <client_ip>`).

## Proxmox VE

Use these commands in a root shell on the Proxmox node (SSH, or **Node > Shell** in the GUI). Proxmox VE uses Debian Linux. Thus, all the Linux commands in the layer sections also operate on a Proxmox node. This section gives the commands for the Proxmox bridges, the VM interfaces, the Proxmox firewall, and the cluster networks.

### How VM traffic goes through the node

Each VM NIC is a tap interface on the node. The interface name is `tap<vmid>i<n>`, where `<n>` is the NIC number (net0 = 0). Containers use `veth<vmid>i<n>`.

| VM NIC setting | Path on the node |
| --- | --- |
| `firewall=0` | `tap<vmid>i0` > `vmbr0` > physical NIC |
| `firewall=1` (iptables firewall) | `tap<vmid>i0` > `fwbr<vmid>i0` > `fwpr<vmid>p0` / `fwln<vmid>i0` > `vmbr0` > physical NIC |
| `firewall=1` (nftables `proxmox-firewall`, PVE 8.2 and later) | `tap<vmid>i0` > `vmbr0` > physical NIC. No `fwbr` bridge. |

### Layer 1 and Layer 2: Bridges, bonds, and VLANs

```bash
# Network configuration of the node (bridges, bonds, VLANs, MTU)
cat /etc/network/interfaces
pvesh get /nodes/<node_name>/network

# Bridge ports and their state
bridge link show

# VLAN-aware bridges: VLAN filtering on/off, and the VLANs on each port
ip -d link show vmbr0 | grep vlan_filtering
bridge vlan show

# MAC address table of a bridge
bridge fdb show br vmbr0

# Bond state: mode, active slave, LACP partner, link failures
cat /proc/net/bonding/bond0

# Open vSwitch bridges (only if you use OVS)
ovs-vsctl show

# VM network settings: bridge, VLAN tag, firewall flag, MAC, rate limit
qm config <vmid> | grep ^net
pct config <vmid> | grep ^net

# Interfaces of one VM on the node
ip -br link | grep <vmid>
```

**NOTE:** A VLAN tag on a VM NIC operates only if the bridge is VLAN aware, or if the bridge is on a VLAN sub-interface. If `bridge vlan show` does not show the tag on the tap port and the uplink port, the bridge drops the tagged frames.

### Layer 3 and SDN

```bash
# Addresses and routes of the node
ip -br addr
ip route show

# SDN zones and VNets (only if you use Proxmox SDN)
pvesh get /cluster/sdn/zones
pvesh get /cluster/sdn/vnets

# Apply pending network changes without a reboot
ifreload -a
```

### Proxmox firewall

The Proxmox firewall has three levels: datacenter, node, and VM. The datacenter firewall is disabled by default. If it is disabled, the node and VM rules have no effect.

**CAUTION:** BEFORE YOU ENABLE THE DATACENTER FIREWALL, MAKE SURE THAT A RULE ALLOWS TCP 8006 AND TCP 22 FROM YOUR MANAGEMENT NETWORK. IF NO RULE ALLOWS THEM, YOU CAN LOSE ACCESS TO THE NODE.

```bash
# Firewall service state
pve-firewall status
systemctl status pve-firewall
systemctl status proxmox-firewall      # nftables backend, PVE 8.2 and later

# Network that pve-firewall treats as local (management access is always open from it)
pve-firewall localnet

# Show the rules that pve-firewall generates, without applying them
pve-firewall compile

# Rule files: datacenter, node, VM
cat /etc/pve/firewall/cluster.fw
cat /etc/pve/nodes/<node_name>/host.fw
cat /etc/pve/firewall/<vmid>.fw

# Active rules in the kernel (iptables backend)
iptables-save | grep -E 'PVEFW|tap<vmid>'

# Active rules in the kernel (nftables backend)
nft list ruleset | less

# Firewall log of the node
tail -f /var/log/pve-firewall.log

# Firewall log of one VM
pvesh get /nodes/<node_name>/qemu/<vmid>/firewall/log
```

By default, the firewall does not log drops. To log drops, set `log_level_in: info` in the options of the node or the VM, or set a log level on the rule in the GUI.

### Cluster and Ceph networks

```bash
# Cluster membership and quorum
pvecm status

# Corosync link state for each node and each link
corosync-cfgtool -s

# Ceph health and the network of each OSD
ceph -s
ceph health detail
ceph osd dump | grep -E '^osd'

# Jumbo frame test between nodes on the Ceph network (MTU 9000)
ping -M do -s 8972 -c 3 <target_ip_local>
```

Corosync is sensitive to latency and packet loss. A firewall, a congested link, or an MTU mismatch on the corosync network can cause nodes to lose quorum.

### Packet capture on Proxmox

```bash
# Capture at the VM NIC (what the VM sends and receives)
tcpdump -ni tap<vmid>i0 host <target_ip_local>

# Capture at the bridge and at the physical NIC at the same time
tcpdump -ni vmbr0 host <target_ip_local>
tcpdump -ni <network_card> host <target_ip_local>

# With the iptables firewall: capture before and after the firewall bridge
tcpdump -ni fwbr<vmid>i0 host <target_ip_local>

# Show VLAN tags on the uplink
tcpdump -eni <network_card> vlan
```

If a packet is at `tap<vmid>i0` and not at `vmbr0`, the Proxmox firewall or the bridge VLAN filter dropped it. If the packet is at `vmbr0` and not at the physical NIC, examine the bond and the VLAN configuration.

## Troubleshooting procedures

Each procedure is for one frequent symptom. The label at the start of each step shows the layer that the step tests.

### Ping operates, and the TCP port test gives a timeout

1. **L4** Find the listener on the server (`ss -tulpn` or `Get-NetTCPConnection -State Listen`).
2. **L4** Make sure that the bind address is correct.
3. **L4** Do the port test from the server.
4. **L4** Do the port test from a host in the same subnet.
5. **FW** If the local test is satisfactory and the same-subnet test fails, examine the host firewall on the server. Use the drop logs (WFP event 5157, `iptables -L -nv` counters, or `pfctl -sr`).
6. **FW** If the same-subnet test is satisfactory and the remote test fails, find the filtering hop. Use `traceroute -T -p <port>` and `nmap --reason` from the remote client.
7. **FW** Use the packet tracer of the firewall with the exact 5-tuple.
8. **Capture** If the location of the fault is not clear, do a two-point capture.

### The connection is refused immediately

1. **L4** Make sure that a service listens on the exact IP address and port. A bind to `127.0.0.1` only is not sufficient.
2. **FW** Capture on the server. If no SYN arrives and the client gets an RST, a path device rejects the traffic.
3. **FW** Compare the TTL of the RST with `hping3`.
4. **L7** Make sure that the service did not stop or fail to bind. Examine the service logs (`journalctl -u <svc>` or Event Viewer).

### The handshake operates, and TLS or large transfers stop

1. **L3** Do a path MTU test: `ping -f -l 1472`, `ping -M do -s 1472`, or `ping -D -s 1472`.
2. **L3** Decrease the size until the ping is satisfactory. Record the size.
3. **L3** Find the tunnels in the path (VPN, GRE, VXLAN).
4. **L3** Make sure that no device drops ICMP type 3 code 4.
5. **L6** Use `openssl s_client` with `-servername`. Examine the issuer for TLS inspection.
6. **FW** Examine the NGFW App-ID logs and IPS logs for resets on that session.

### The connection operates from one subnet and fails from a different subnet

1. **L3** Do a `traceroute` from each subnet. Record where the paths become different.
2. **FW** Compare the firewall policy match for each source IP address.
3. **L3** On the server, examine the return route to the subnet that fails (`ip route get <client_ip>`). A missing or asymmetric return route causes out-of-state drops.
4. **L3** On Linux servers with more than one NIC, examine `rp_filter`.

### Drops or slow performance occur at intervals

1. **L1** Read the error counters on the host NIC and the switch port. Do this two times under load.
2. **L2** Monitor the gateway MAC address over time (`arping`, `ip neigh`). A change can show a duplicate IP address.
3. **L3** Use `mtr -T -P <port> -c 500`. Find a hop where the loss continues to the end.
4. **L4** Examine the retransmit counts with `ss -ti`.
5. **L4** On Linux firewalls, use `conntrack -S` to find a full connection table. On the network firewall, examine the session table usage.

### The connection operates with the IP address and fails with the name

1. **L7** Compare the OS resolver result (`Resolve-DnsName`, `getent hosts`, or `dscacheutil`) with a direct `dig @<dns_server_ip>` result.
2. **L7** Examine the hosts files, split DNS, and resolvers from a VPN (`scutil --dns`, `resolvectl status`).
3. **FW** Test DNS on TCP/53 and on UDP/53. Large responses (for example, DNSSEC) use TCP.

## References

- [ASD-STE100 Simplified Technical English (ASD)](https://asd-europe.org/standards-specifications/simplified-technical-english) - the writing standard for this guide
- [Pktmon command syntax (Microsoft Learn)](https://learn.microsoft.com/en-us/windows-server/networking/technologies/pktmon/pktmon-syntax) - filters, capture options, drop-only capture, counters
- [PortQry command-line port scanner (Microsoft Learn)](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/portqry-command-line-port-scanner-v2) - UDP and TCP port tests on Windows
- [traceroute(8) Linux manual page](https://man7.org/linux/man-pages/man8/traceroute.8.html) - `-T` TCP mode, `-I` ICMP mode, `!H/!N/!X` annotations
- [traceroute6(8) macOS manual page](https://leancrew.com/all-this/man/man8/traceroute6.html) - macOS annotations, including administratively prohibited
- [Traceroute variants (Datadog)](https://docs.datadoghq.com/network_monitoring/network_path/guide/traceroute_variants/?tab=linux) - why ICMP, UDP, and TCP traces are different on each OS

The vendor commands (Cisco, Palo Alto, Fortinet) are for the current major releases. The syntax can change between versions. Compare the commands with the CLI reference for your platform.
