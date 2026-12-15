# OSI layer network troubleshooting guide

A field guide for mid-level network engineers that finds where traffic stops, one OSI layer at a time, from the cable to the application. Every layer has commands for **Windows**, **Linux**, and **macOS**, plus switch-side checks. Separate sections cover **VMware ESXi**, **pfSense**, and **Proxmox VE**.

The guide is written in ASD-STE100 Simplified Technical English (Issue 9). Commands, options, and product names are left as they are.

> **[Read the guide](docs/osi-network-troubleshooting-guide.md)**: start with the decision flow, then jump to the layer it points to.

## What's inside

| Section | Covers |
| --- | --- |
| Introduction and method | Placeholders, method selection (divide and conquer, bottom-up, top-down), general rules |
| Decision flow | Mermaid diagram: symptom to layer in two checks |
| Quick reference | One primary command per layer and OS |
| Layers 1-4 | Link and errors, ARP/VLAN/MTU, routing and traceroute, port tests (connected vs refused vs timeout) |
| Firewall detection | Host firewalls (WFP, nftables/iptables, pf), finding the filtering hop, forged RSTs, vendor packet tracers |
| Layers 5-7 | DNS, TLS inspection, HTTP, proxies, session-layer protocols |
| Packet capture | Two-point capture method, pktmon, tcpdump, pktap, Wireshark filters |
| VMware ESXi | esxcli, vmkping, vSwitch security policy, ESXi firewall, pktcap-uw |
| pfSense | pfctl rules and states, pflog0, tables, GUI diagnostics |
| Proxmox VE | Bridges, bonds, VLAN-aware bridges, pve-firewall, corosync and Ceph networks |
| Troubleshooting procedures | Step-by-step runbooks for six common symptoms |

## Using the commands

Commands use placeholders in angle brackets. Replace each one before you run the command.

| Placeholder | Value |
| --- | --- |
| `<machines_ip>` | IP address of the machine you run the command on |
| `<target_ip_local>` | IP address of a target on the local or internal network |
| `<target_ip_internet>` | IP address of a target on the internet |
| `<gateway_ip>` | Default gateway of the machine |
| `<network_card>` | Network interface name (`eth0`, `vmnic0`, `igb0`, ...) |

The full list, including the ESXi, pfSense, and Proxmox placeholders, is in the guide's Placeholders section.

## Status and caveats

- Commands target Windows 10/11 with PowerShell 5.1+, modern Linux with iproute2, and macOS Ventura or later.
- Vendor and hypervisor commands (Cisco, Palo Alto, Fortinet, ESXi, pfSense, Proxmox) change between releases. Confirm them against your platform's CLI reference before you rely on them.
- Several commands need Administrator or `sudo`.

## References

- [ASD-STE100 Simplified Technical English][1] - the writing standard for the guide
- [Pktmon command syntax][2] - Windows packet capture and drop reporting
- [traceroute(8) Linux manual page][3] - TCP, ICMP, and UDP trace modes

[1]: https://asd-europe.org/standards-specifications/simplified-technical-english
[2]: https://learn.microsoft.com/en-us/windows-server/networking/technologies/pktmon/pktmon-syntax
[3]: https://man7.org/linux/man-pages/man8/traceroute.8.html
