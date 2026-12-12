# Network Troubleshooting Lab using Cisco Packet Tracer

## Project Overview

This project demonstrates a structured approach to **network troubleshooting** in Cisco Packet Tracer.

A working network was built first: two VLANs (IT and HR), router-on-a-stick inter-VLAN routing, and a second router acting as a remote site. Five faults were then introduced one at a time, each at a different layer of the network. Every fault was diagnosed from the symptom, fixed, verified and documented.

The project follows a fixed troubleshooting workflow and uses `show` commands, `ping` and `ipconfig` to find the root cause before making any change.

---

## Objectives

* Build a baseline network with VLANs, a trunk and static routing
* Follow a repeatable troubleshooting workflow
* Diagnose faults from the symptom, without being told the cause
* Troubleshoot trunk, VLAN, interface, IP configuration and routing faults
* Use `show` commands, `ping` and `ipconfig` as diagnostic tools
* Verify every fix and document each issue
* Practice Cisco IOS CLI commands

---

## Network Topology

```text
                 10.0.0.0/30
     R1 G0/1 ──────────────────── G0/0 R2
       │                              │
     G0/0                        Loopback0
 (.10 and .20)                   172.16.0.1/32
       │
    trunk
       │
    Fa0/24
      SW1
  ┌─────┬─────┬─────┐
Fa0/1 Fa0/2 Fa0/3 Fa0/4
  │     │     │     │
 PC1   PC2   PC3   PC4
 IT    IT    HR    HR
VLAN10 VLAN10 VLAN20 VLAN20
```

---

## Devices Used

* 2 × Cisco 2911 Routers (R1, R2)
* 1 × Cisco 2960 Switch (SW1)
* 4 × PCs
* Copper Straight-Through Ethernet Cables (switch to router, switch to PCs)
* 1 × Copper Cross-Over Ethernet Cable (router to router)

---

## IP Addressing

| Device | Interface | VLAN | IP Address | Subnet Mask | Gateway |
| ------ | --------- | ---- | ---------- | ----------- | ------- |
| PC1 | Fa0 | 10 (IT) | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC2 | Fa0 | 10 (IT) | 192.168.10.12 | 255.255.255.0 | 192.168.10.1 |
| PC3 | Fa0 | 20 (HR) | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| PC4 | Fa0 | 20 (HR) | 192.168.20.12 | 255.255.255.0 | 192.168.20.1 |
| R1 | G0/0.10 | 10 | 192.168.10.1 | 255.255.255.0 | n/a |
| R1 | G0/0.20 | 20 | 192.168.20.1 | 255.255.255.0 | n/a |
| R1 | G0/1 | n/a | 10.0.0.1 | 255.255.255.252 | n/a |
| R2 | G0/0 | n/a | 10.0.0.2 | 255.255.255.252 | n/a |
| R2 | Loopback0 | n/a | 172.16.0.1 | 255.255.255.255 | n/a |

The loopback on R2 simulates a remote site that the office must be able to reach.

---

## Baseline Configuration

This is the working network before any fault was introduced.

### SW1

```text
hostname SW1

vlan 10
name IT
vlan 20
name HR

interface range fastethernet 0/1 - 2
switchport mode access
switchport access vlan 10

interface range fastethernet 0/3 - 4
switchport mode access
switchport access vlan 20

interface fastethernet 0/24
switchport mode trunk
```

### R1

```text
hostname R1

interface gigabitethernet 0/0
no shutdown

interface gigabitethernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0

interface gigabitethernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0

interface gigabitethernet 0/1
ip address 10.0.0.1 255.255.255.252
no shutdown

ip route 172.16.0.1 255.255.255.255 10.0.0.2
```

### R2

```text
hostname R2

interface gigabitethernet 0/0
ip address 10.0.0.2 255.255.255.252
no shutdown

interface loopback 0
ip address 172.16.0.1 255.255.255.255

ip route 192.168.10.0 255.255.255.0 10.0.0.1
ip route 192.168.20.0 255.255.255.0 10.0.0.1
```

### Baseline Verification

From PC1 and PC3:

```text
ping 172.16.0.1
```

Result:

```text
Packets: Sent = 4, Received = 4, Lost = 0
```

A TTL of 254 in the replies shows the packets crossed two routers.

**Screenshots:**

*Baseline: PC1 pings the remote site 172.16.0.1*

![Baseline: PC1 pings the remote site 172.16.0.1](fault-screenshots/baseline-pc1-ping.png)

*Baseline: PC3 pings the remote site 172.16.0.1*

![Baseline: PC3 pings the remote site 172.16.0.1](fault-screenshots/baseline-pc3-ping.png)

---

## Troubleshooting Workflow

The same workflow was followed for every fault:

```text
1. Identify the problem
        ↓
2. Check physical connectivity
        ↓
3. Check IP configuration
        ↓
4. Check VLAN
        ↓
5. Check trunk
        ↓
6. Check interfaces
        ↓
7. Check routing
        ↓
8. Fix the problem
        ↓
9. Verify connectivity
        ↓
10. Document the issue
```

---

## Fault 1: HR VLAN cannot reach its gateway

**Fault introduced:** `switchport trunk allowed vlan 10` on SW1 Fa0/24

**Symptom:** PC3 and PC4 (VLAN 20, HR) could not ping their gateway 192.168.20.1 or the VLAN 10 gateway. PC1 and PC2 (VLAN 10, IT) worked normally.

**Troubleshooting steps:**

1. `ipconfig` on PC3: IP, mask and gateway were correct.
2. `show vlan brief` on SW1: Fa0/3 and Fa0/4 were in VLAN 20.
3. `show interfaces trunk` on SW1: the trunk on Fa0/24 allowed only VLAN 10.

**Cause:** The trunk between SW1 and R1 allowed only VLAN 10, so VLAN 20 traffic was blocked and never reached the router.

**Fix:**

```text
interface fastethernet 0/24
switchport trunk allowed vlan add 20
```

The `add` keyword keeps VLAN 10 on the trunk.

**Verification:** `show interfaces trunk` showed VLANs 10,20 allowed. PC1 and PC3 could ping both gateways.

**Screenshots:**

*Fault 1 symptom: HR cannot reach its gateway, IT works*

![Fault 1 symptom: HR cannot reach its gateway, IT works](fault-screenshots/fault-1-symptom.png)

*PC3 ipconfig: IP, mask and gateway are correct*

![PC3 ipconfig: IP, mask and gateway are correct](fault-screenshots/fault-1-pc3-ipconfig.png)

*SW1 show vlan brief: Fa0/3 and Fa0/4 are in VLAN 20*

![SW1 show vlan brief: Fa0/3 and Fa0/4 are in VLAN 20](fault-screenshots/fault-1-vlan-brief.png)

*SW1 show interfaces trunk: only VLAN 10 is allowed*

![SW1 show interfaces trunk: only VLAN 10 is allowed](fault-screenshots/fault-1-trunk-before.png)

*Fix applied and trunk now allows VLANs 10,20*

![Fix applied and trunk now allows VLANs 10,20](fault-screenshots/fault-1-fix-and-trunk-after.png)

*Verification: PC1 and PC3 ping 172.16.0.1*

![Verification: PC1 and PC3 ping 172.16.0.1](fault-screenshots/fault-1-verification-ping.png)

---

## Fault 2: IT user has no network access

**Fault introduced:** `switchport access vlan 20` on SW1 Fa0/2

**Symptom:** PC2 (IT) could not ping its gateway 192.168.10.1. PC1 (IT) and the HR PCs worked normally.

**Troubleshooting steps:**

1. `ipconfig` on PC2: IP, mask and gateway were correct.
2. `show vlan brief` on SW1: Fa0/2 was listed under VLAN 20 (HR).

**Cause:** The access port Fa0/2 was assigned to VLAN 20 instead of VLAN 10, so PC2 was in a different network from its gateway.

**Fix:**

```text
interface fastethernet 0/2
switchport access vlan 10
```

**Verification:** `show vlan brief` listed Fa0/2 under VLAN 10. PC2 could ping 192.168.10.1 and 172.16.0.1.

**Screenshots:**

*Fault 2 symptom: PC2 cannot reach its gateway*

![Fault 2 symptom: PC2 cannot reach its gateway](fault-screenshots/fault-2-symptom.png)

*SW1 show vlan brief: Fa0/2 is in VLAN 20*

![SW1 show vlan brief: Fa0/2 is in VLAN 20](fault-screenshots/fault-2-vlan-brief-before.png)

*Fix applied: Fa0/2 is back in VLAN 10*

![Fix applied: Fa0/2 is back in VLAN 10](fault-screenshots/fault-2-fix-vlan-brief-after.png)

*Verification: PC2 and PC3 pings succeed*

![Verification: PC2 and PC3 pings succeed](fault-screenshots/fault-2-verification.png)

---

## Fault 3: Remote site unreachable

**Fault introduced:** `shutdown` on R1 G0/1

**Symptom:** All office PCs could reach each other and their gateways, but nobody could reach the remote site (172.16.0.1). PC1 received "Destination host unreachable" from its gateway 192.168.10.1.

**Troubleshooting steps:**

1. `show ip interface brief` on R1: G0/1 was administratively down.
2. `show ip route` on R1: the 10.0.0.0/30 route and the static route to 172.16.0.1 were missing.
3. `ping 10.0.0.2` from R1: 0 of 5 replies.

**Cause:** Interface G0/1 on R1, the link to R2, was administratively shut down, so R1 had no route to the remote network.

**Fix:**

```text
interface gigabitethernet 0/1
no shutdown
```

**Verification:** `ping 10.0.0.2` from R1 succeeded 5/5. PC1 and PC3 could ping 172.16.0.1. `show cdp neighbors` confirmed R2 on Gig 0/1.

**Screenshots:**

*Fault 3 symptom: PC1 reaches its gateway but not 172.16.0.1*

![Fault 3 symptom: PC1 reaches its gateway but not 172.16.0.1](fault-screenshots/fault-3-symptom.png)

*R1 show ip interface brief, show ip route and ping 10.0.0.2*

![R1 show ip interface brief, show ip route and ping 10.0.0.2](fault-screenshots/fault-3-diagnosis.png)

*Fix applied: no shutdown on G0/1*

![Fix applied: no shutdown on G0/1](fault-screenshots/fault-3-fix-no-shutdown.png)

*show cdp neighbors confirms R2 on Gig 0/1*

![show cdp neighbors confirms R2 on Gig 0/1](fault-screenshots/fault-3-cdp-neighbors.png)

*Verification: PC1 and PC3 ping 172.16.0.1*

![Verification: PC1 and PC3 ping 172.16.0.1](fault-screenshots/fault-3-verification-ping.png)

*Verification: R1 pings 10.0.0.2 with 100% success*

![Verification: R1 pings 10.0.0.2 with 100% success](fault-screenshots/fault-3-verification-r1-ping.png)

---

## Fault 4: HR user cannot reach other networks

**Fault introduced:** default gateway on PC3 changed to 192.168.20.254

**Symptom:** PC3 could ping its own gateway 192.168.20.1, but pings to the IT gateway 192.168.10.1 and the remote site 172.16.0.1 timed out.

**Troubleshooting steps:**

1. Compared the pings: only the same-subnet ping worked, so the problem was outside the local subnet.
2. `ipconfig` on PC3: IP and mask were correct, but the default gateway was 192.168.20.254 instead of 192.168.20.1.

**Cause:** PC3 had the wrong default gateway. No device owned 192.168.20.254, so traffic leaving the subnet was lost.

**Fix:** Changed the default gateway on PC3 to 192.168.20.1 in Desktop → IP Configuration.

**Verification:** `ipconfig` showed the gateway 192.168.20.1. PC3 could ping 192.168.10.1 and 172.16.0.1.

**Screenshots:**

*Fault 4 symptom: PC3 reaches only its own subnet*

![Fault 4 symptom: PC3 reaches only its own subnet](fault-screenshots/fault-4-symptom.png)

*ipconfig on PC3 before (192.168.20.254) and after (192.168.20.1)*

![ipconfig on PC3 before (192.168.20.254) and after (192.168.20.1)](fault-screenshots/fault-4-ipconfig-before-after.png)

*Verification: PC3 pings both gateways and 172.16.0.1*

![Verification: PC3 pings both gateways and 172.16.0.1](fault-screenshots/fault-4-verification-ping.png)

---

## Fault 5: HR cannot reach the remote site

**Fault introduced:** `no ip route 192.168.20.0 255.255.255.0 10.0.0.1` on R2

**Symptom:** PC1 (IT) could ping the remote site 172.16.0.1, but PC3 (HR) timed out. Both PCs could reach their gateways.

**Troubleshooting steps:**

1. `show ip route` on R1: the static route to 172.16.0.1 was present.
2. `show ip route` on R2: only one static route back to the office (192.168.10.0/24). The route to 192.168.20.0/24 was missing.

**Cause:** R2 had no return route to the HR network. HR packets reached 172.16.0.1, but the replies could not get back.

**Fix:**

```text
ip route 192.168.20.0 255.255.255.0 10.0.0.1
```

**Verification:** `show ip route` on R2 listed both static routes. PC3 and PC1 could ping 172.16.0.1 with 0% loss.

**Screenshots:**

*Fault 5 symptom: IT works, HR times out*

![Fault 5 symptom: IT works, HR times out](fault-screenshots/fault-5-symptom.png)

*show ip route on R2 and R1 before the fix*

![show ip route on R2 and R1 before the fix](fault-screenshots/fault-5-diagnosis-routes.png)

*Fix applied: R2 now has both static routes*

![Fix applied: R2 now has both static routes](fault-screenshots/fault-5-fix-r2-routes.png)

*Verification: PC3 and PC1 ping 172.16.0.1*

![Verification: PC3 and PC1 ping 172.16.0.1](fault-screenshots/fault-5-verification-ping.png)

---

## Fault Summary

| Fault | Layer | Symptom | Found with |
| ----- | ----- | ------- | ---------- |
| 1. Trunk allowed only VLAN 10 | Trunk | HR cannot reach gateway | `show interfaces trunk` |
| 2. Port in wrong VLAN | VLAN | One IT PC has no access | `show vlan brief` |
| 3. Interface shut down | Interface | Remote site unreachable | `show ip interface brief` |
| 4. Wrong default gateway | IP configuration | Only local subnet works | `ipconfig` |
| 5. Missing return route | Routing | One VLAN cannot reach remote site | `show ip route` |

---

## Troubleshooting Tips Learned

* If a PC can ping its own subnet but nothing outside it, check the **default gateway** first.
* `administratively down` means someone typed `shutdown`. Plain `down` points to a cable or the other end.
* A plain **Request timed out** means no device answered. **Destination host unreachable** from the gateway means the router has no route.
* A ping needs a path in **both** directions. Missing return routes cause one-way failures.
* The first ping often times out because the PC is still resolving the gateway with ARP.
* A trunk carries several VLANs between switches and routers. A PC port is an access port in exactly one VLAN.
* Use `show cdp neighbors` to see which device is connected to which interface, and `show interfaces description` to read port labels.

---

## Commands Used

```text
enable
configure terminal
hostname
interface
interface range
ip address
no shutdown
shutdown
description
switchport mode access
switchport access vlan
switchport mode trunk
switchport trunk allowed vlan
ip route
no ip route
show ip interface brief
show ip route
show vlan brief
show interfaces trunk
show interfaces description
show cdp neighbors
show mac address-table
show running-config
ping
ipconfig
```

---

## Key Concepts Learned

* Structured Troubleshooting Workflow
* Trunk and Allowed VLAN List
* Access Ports and VLAN Assignment
* Router Interface Status
* Default Gateway
* Static Routing and Return Routes
* Router-on-a-Stick
* CDP Neighbor Discovery
* Reading `show` Command Output
* Verifying and Documenting Fixes

---

## Project Files

* `project-5-troubleshooting.pkt` — Cisco Packet Tracer project
* `README.md` — Project documentation
* `topology.png` — Network topology
* `fault-screenshots/` — Baseline, symptom, diagnosis, fix and verification screenshots for each fault

---

## Learning Outcome

This project provided practical experience in diagnosing and fixing network faults at five different layers, using a fixed workflow instead of guessing.

The complete workflow was:

**Symptom → Check Layers → Find Cause → Fix → Verify → Document**

---

## Future Improvements

* Add more faults (duplicate IP, wrong subnet mask, wrong trunk encapsulation)
* Replace static routes with OSPF
* Add ACLs between IT and HR
* Build the same lab in GNS3

---

**Tool:** Cisco Packet Tracer
**Project:** 05 - Network Troubleshooting Lab
**Level:** Beginner to Intermediate
**Focus:** Troubleshooting, Trunks, VLANs, Routing and Verification
