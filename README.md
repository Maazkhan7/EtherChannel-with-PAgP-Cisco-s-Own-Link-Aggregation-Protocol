<div align="center">

# 🔗 EtherChannel with PAgP — Cisco's Own Link Aggregation Protocol

### Cisco Packet Tracer · Switching Series · Desirable / Auto Negotiation, Trunking and VTP

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Protocol](https://img.shields.io/badge/Protocol-PAgP%20(Cisco)-orange?style=for-the-badge)
![Links](https://img.shields.io/badge/Bundled%20Links-4%20x%20FastEthernet-success?style=for-the-badge)
![Modes](https://img.shields.io/badge/Modes-Desirable%20%2B%20Auto-blueviolet?style=for-the-badge)
![Trunk](https://img.shields.io/badge/Trunk-802.1Q%20Native%2099-yellow?style=for-the-badge)
![Switches](https://img.shields.io/badge/Switches-2%20x%20Catalyst%203560--24PS-informational?style=for-the-badge)
![Status](https://img.shields.io/badge/Lab-Completed%20%E2%9C%85-brightgreen?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA%20%2F%20CCNP%20SWITCH-darkred?style=for-the-badge)

**Same four cables, same port-channel, different protocol.**
In the previous lab LACP (the open standard) built the bundle. This lab builds it with **PAgP** (Port Aggregation Protocol), the Cisco-proprietary alternative, using `desirable` and `auto`.

</div>

---

## 📑 Table of Contents

1. [Lab Objective](#-lab-objective)
2. [Topology](#-topology)
3. [Addressing and VLANs](#-addressing-and-vlans)
4. [Configuration](#-configuration)
5. [Verification Stage by Stage](#-verification-stage-by-stage)
6. [PAgP Mode Matrix](#-pagp-mode-matrix)
7. [PAgP vs LACP](#-pagp-vs-lacp)
8. [Commands Reference](#-commands-reference)
9. [Troubleshooting Guide](#-troubleshooting-guide)
10. [Key Takeaways](#-key-takeaways)
11. [Next Labs](#-next-labs)
12. [Author](#-author)

---

## 🎯 Lab Objective

| # | Question | Evidence |
|---|----------|----------|
| 1 | Do hosts communicate across the bundle? | `ping` from PC0 to PC2 |
| 2 | Did PAgP form the channel? | `show etherchannel` (Protocol: PAgP) |
| 3 | Are all four ports bundled on both switches? | `show etherchannel summary` (`Po1(SU)`, ports `(P)`) |
| 4 | Which side is desirable and which is auto? | `show etherchannel port-channel` on S-1 and S-2 |
| 5 | Does the port-channel work as a single trunk? | `show interfaces trunk` |
| 6 | Is the VLAN database identical on both switches? | `show vtp status`, `show vlan` |

---

## 🗺️ Topology

```text
   VLAN 10                                                      VLAN 10
 ┌──────────┐                                                 ┌──────────┐
 │   PC0    │                                                 │   PC2    │
 │ 10.1.1.3 │                                                 │ 10.1.1.2 │
 └────┬─────┘                                                 └────┬─────┘
      │ Fa0/1-10                                              Fa0/1-10 │
 ┌────┴──────────┐   ══ Fa0/21 ══════════════ Fa0/21 ══   ┌──────────┴────┐
 │      S-1      │   ══ Fa0/22 ══════════════ Fa0/22 ══   │      S-2      │
 │  3560-24PS    │   ══ Fa0/23 ══════════════ Fa0/23 ══   │  3560-24PS    │
 │ PAgP DESIRABLE│   ══ Fa0/24 ══════════════ Fa0/24 ══   │  PAgP AUTO    │
 └────┬──────────┘          Port-channel 1 (Po1)          └──────────┬────┘
      │ Fa0/11-20           802.1Q trunk, native 99         Fa0/11-20 │
 ┌────┴─────┐                                                 ┌──────┴───┐
 │   PC1    │                                                 │   PC3    │
 │ 20.1.1.3 │                                                 │ 20.1.1.2 │
 └──────────┘                                                 └──────────┘
   VLAN 20                                                      VLAN 20
```

> 📸 `![Topology](images/00-topology.png)`

| Device | Model | PAgP Mode |
|--------|-------|:---------:|
| **S-1** | Catalyst 3560-24PS | **desirable** (initiates) |
| **S-2** | Catalyst 3560-24PS | **auto** (waits and answers) |

---

## 📋 Addressing and VLANs

| Host | VLAN | IP Address | Ports |
|------|:----:|------------|-------|
| PC0 | 10 | 10.1.1.3 | S-1 Fa0/1-10 range |
| PC2 | 10 | 10.1.1.2 | S-2 Fa0/1-10 range |
| PC1 | 20 | 20.1.1.3 | S-1 Fa0/11-20 range |
| PC3 | 20 | 20.1.1.2 | S-2 Fa0/11-20 range |

| VLAN | Name |
|:----:|------|
| 10 | `cisco` |
| 20 | `MS` |

---

## ⚙️ Configuration

### S-1 (PAgP desirable)

```bash
Switch(config)# hostname S-1

S-1(config)# vtp mode server
S-1(config)# vtp domain cisco
S-1(config)# vtp version 2

S-1(config)# vlan 10
S-1(config-vlan)# name cisco
S-1(config)# vlan 20
S-1(config-vlan)# name MS

S-1(config)# interface range fastEthernet 0/1-10
S-1(config-if-range)# switchport mode access
S-1(config-if-range)# switchport access vlan 10

S-1(config)# interface range fastEthernet 0/11-20
S-1(config-if-range)# switchport mode access
S-1(config-if-range)# switchport access vlan 20

S-1(config)# interface range fastEthernet 0/21-24
S-1(config-if-range)# channel-group 1 mode desirable

S-1(config)# interface port-channel 1
S-1(config-if)# switchport trunk encapsulation dot1q
S-1(config-if)# switchport mode trunk
S-1(config-if)# switchport trunk native vlan 99
S-1(config-if)# switchport trunk allowed vlan 1,10,20
```

### S-2 (PAgP auto)

```bash
Switch(config)# hostname S-2

S-2(config)# vtp mode client

S-2(config)# interface range fastEthernet 0/1-10
S-2(config-if-range)# switchport mode access
S-2(config-if-range)# switchport access vlan 10

S-2(config)# interface range fastEthernet 0/11-20
S-2(config-if-range)# switchport mode access
S-2(config-if-range)# switchport access vlan 20

S-2(config)# interface range fastEthernet 0/21-24
S-2(config-if-range)# channel-group 1 mode auto

S-2(config)# interface port-channel 1
S-2(config-if)# switchport trunk encapsulation dot1q
S-2(config-if)# switchport mode trunk
S-2(config-if)# switchport trunk native vlan 99
S-2(config-if)# switchport trunk allowed vlan 1,10,20
```

> The only difference from the LACP lab is the `channel-group` mode: `active/passive` became `desirable/auto`.

---

## 🔍 Verification Stage by Stage

### ✅ Stage 1 — Connectivity Across the Bundle

```text
C:\> ping 10.1.1.2                                   (from PC0)
Reply from 10.1.1.2: bytes=32 time<1ms TTL=128   (x4)
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

- ✅ 0% loss, `<1ms`, TTL 128 (Layer 2 only).
- The topology labels **desirable** on S-1 and **Auto** on S-2.

> 📸 `![Stage 1](images/01-ping.png)`

---

### ✅ Stage 2 — S-1: Channel Overview

```text
S-1# show etherchannel
                Channel-group listing:
Group: 1
----------
Group state = L2
Ports: 4   Maxports = 8
Port-channels: 1 Max Portchannels = 1
Protocol:   PAgP
```

| Field | Value | Meaning |
|-------|:-----:|---------|
| Group state | **L2** | A Layer 2 EtherChannel |
| Ports | **4** | Fa0/21 to Fa0/24 are in the group |
| Maxports | 8 | Up to 8 links can be bundled |
| Protocol | **PAgP** | Cisco's negotiation protocol is in use |

> 📸 `![Stage 2](images/02-s1-etherchannel.png)`

---

### ✅ Stage 3 — S-1: Summary with Flags

```text
S-1# show etherchannel summary
Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------
1      Po1(SU)           PAgP   Fa0/21(P) Fa0/22(P) Fa0/23(P) Fa0/24(P)
```

| Flag | Meaning |
|:----:|---------|
| **S** | Layer 2 port-channel |
| **U** | In use |
| **P** | Port is bundled in the port-channel |

✅ `Po1(SU)`, protocol **PAgP**, and all four ports marked `(P)`.

> 📸 `![Stage 3](images/03-s1-summary.png)`

---

### ✅ Stage 4 — S-1: Port-Channel Detail (Desirable)

```text
S-1# show etherchannel port-channel
Port-channel: Po1

Age of the Port-channel   = 00d:00h:12m:37s
Logical slot/port   = 2/1       Number of ports = 4
HotStandBy port = null
Port state          = Port-channel
Protocol            =   PAgP
Port Security       = Disabled

Index   Load   Port     EC state        No of bits
  0     00     Fa0/24   Desirable-Sl       0
  0     00     Fa0/23   Desirable-Sl       0
  0     00     Fa0/21   Desirable-Sl       0
  0     00     Fa0/22   Desirable-Sl       0
Time since last port bundled:    00d:00h:08m:47s    Fa0/22
```

- All four ports show the **Desirable** PAgP state: S-1 actively asks S-2 to form a channel.
- No hot-standby port, so all four links carry traffic.

> 📸 `![Stage 4](images/04-s1-port-channel.png)`

---

### ✅ Stage 5 — S-2: Overview and Summary

```text
S-2# show etherchannel
Group: 1
Group state = L2
Ports: 4   Maxports = 8
Port-channels: 1 Max Portchannels = 1
Protocol:   PAgP

S-2# show etherchannel summary
Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------
1      Po1(SU)           PAgP   Fa0/21(P) Fa0/22(P) Fa0/23(P) Fa0/24(P)
```

✅ Both ends agree: **Po1 is a Layer 2, in-use, PAgP bundle with four ports.**

> 📸 `![Stage 5](images/05-s2-overview-summary.png)`

---

### ✅ Stage 6 — S-2: Port-Channel Detail (Auto)

```text
S-2# show etherchannel port-channel
Port-channel: Po1

Age of the Port-channel   = 00d:00h:14m:33s
Number of ports = 4
Protocol            =   PAgP

Index   Load   Port     EC state        No of bits
  0     00     Fa0/23   Automatic          0
  0     00     Fa0/24   Automatic          0
  0     00     Fa0/21   Automatic          0
  0     00     Fa0/22   Automatic          0
Time since last port bundled:    00d:00h:10m:20s    Fa0/22
```

**🔎 Analysis**

| Switch | EC state | Behavior |
|:------:|:--------:|----------|
| S-1 | **Desirable** | Sends PAgP packets to start the negotiation |
| S-2 | **Automatic** | Listens and agrees when it receives PAgP packets |

✅ One side being **desirable** is enough for the bundle to form.

> 📸 `![Stage 6](images/06-s2-port-channel.png)`

---

### ✅ Stage 7 — The Port-Channel Is a Single Trunk

```text
S-1# show interfaces trunk                      S-2# show interfaces trunk
Port   Mode  Encapsulation  Status    Native    Port   Mode  Encapsulation  Status    Native
Po1    on    802.1q         trunking  99        Po1    on    802.1q         trunking  99

Vlans allowed on trunk            1,10,20       Vlans allowed on trunk            1,10,20
Vlans allowed and active          1,10,20       Vlans allowed and active          1,10,20
Vlans in STP forwarding state     1,10,20       Vlans in STP forwarding state     1,10,20
```

| Check | S-1 | S-2 |
|-------|:---:|:---:|
| Interface | Po1 | Po1 |
| Encapsulation | 802.1q | 802.1q |
| Native VLAN | 99 | 99 |
| VLANs forwarding | 1, 10, 20 | 1, 10, 20 |

✅ The outputs match the configured allowed list (1, 10, 20) and both ends use native VLAN 99.

> 📸 `![Stage 7a](images/07-s1-trunk.png)` `![Stage 7b](images/08-s2-trunk.png)`

---

### ✅ Stage 8 — VTP and VLAN Database

```text
S-1# show vtp status                          S-2# show vtp status
VTP Domain Name     : cisco                   VTP Domain Name     : cisco
Existing VLANs      : 7                       Existing VLANs      : 7
Config Revision     : 10                      Config Revision     : 10
MD5 digest : 0x98 0x5A 0x09 0xEA ...          MD5 digest : 0x98 0x5A 0x09 0xEA ...
             0xEC 0x88 0xBA 0xBF ...                       0xEC 0x88 0xBA 0xBF ...
```

```text
show vlan  (identical on S-1 and S-2)
VLAN Name       Status    Ports
1    default    active    Gig0/1, Gig0/2
10   cisco      active    Fa0/1 - Fa0/10
20   MS         active    Fa0/11 - Fa0/20
1002-1005       default VLANs
```

| Check | Result |
|-------|:------:|
| Domain | `cisco` on both |
| Revision | **10** on both |
| MD5 digest | **identical** |
| VLAN 10 `cisco`, VLAN 20 `MS` | present on both |

✅ The VLAN database is the same on both switches.

> ⚠️ **Note before publishing:** the diagram lists `vtp version 2` on S-1 and `vtp mode client` on S-2, but the `show vtp status` outputs report VTP version 1 on both and Server mode on S-2. Re-run `show vtp status` after confirming the commands, and replace this note with the final result.

> 📸 `![Stage 8a](images/09-s1-vtp.png)` `![Stage 8b](images/10-s2-vtp.png)` `![Stage 8c](images/11-s1-vlan.png)` `![Stage 8d](images/12-s2-vlan.png)`

---

## 🔀 PAgP Mode Matrix

| S-1 | S-2 | Bundle forms? | Why |
|:---:|:---:|:-------------:|-----|
| **desirable** | **auto** | ✅ **Yes (this lab)** | Desirable starts, auto answers |
| desirable | desirable | ✅ Yes | Both start negotiation |
| auto | auto | ❌ No | Nobody starts, both wait |
| on | on | ✅ Yes | Static bundle, no protocol |
| on | desirable or auto | ❌ No | `on` does not speak PAgP |
| desirable or auto | LACP (active or passive) | ❌ No | Different protocols |

---

## ⚖️ PAgP vs LACP

| | **PAgP** (this lab) | **LACP** (previous lab) |
|---|:---:|:---:|
| Standard | **Cisco proprietary** | **IEEE 802.3ad / 802.1AX** |
| Works with other vendors | ❌ | ✅ |
| Initiating mode | `desirable` | `active` |
| Waiting mode | `auto` | `passive` |
| Static mode | `on` | `on` |
| `show etherchannel summary` protocol column | PAgP | LACP |
| Max active links | 8 | 8 (plus 8 standby on supported hardware) |
| Both sides waiting | auto + auto ❌ | passive + passive ❌ |
| Result in these labs | `Po1(SU)`, 4 ports `(P)` | `Po1(SU)`, 4 ports `(P)` |

> 💡 **Choose LACP** when the other side is not Cisco or when you want an open standard. **PAgP** is only for Cisco-to-Cisco links.

---

## 🛠️ Commands Reference

```bash
! ---- Build the bundle ----
interface range fastEthernet 0/21-24
 channel-group 1 mode desirable          ! or: auto
interface port-channel 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 1,10,20

! ---- Verify ----
show etherchannel
show etherchannel summary
show etherchannel port-channel
show etherchannel detail
show pagp neighbor
show interfaces trunk
show vtp status
show vlan brief

! ---- Tune ----
port-channel load-balance src-dst-mac
```

---

## 🧯 Troubleshooting Guide

| Symptom | Likely cause | Check |
|---------|--------------|-------|
| Ports show `(I)` stand-alone | Other side not configured, or both sides `auto` | `show etherchannel summary` on both |
| Ports show `(s)` suspended | Speed, duplex, VLAN or trunk settings differ between members | `show etherchannel detail` |
| One side PAgP, the other LACP | Protocol mismatch, no bundle | `show etherchannel summary`, protocol column |
| Native VLAN mismatch messages | Different native VLAN on the two ends | `show interfaces trunk` on both |
| A VLAN is missing on the trunk | Not in the allowed list or not created | `show interfaces trunk`, `show vlan` |

---

## 🎓 Key Takeaways

1. 🔗 **PAgP bundles several links into one logical link**, just like LACP.
2. 🏷️ **PAgP is Cisco proprietary.** It only works Cisco to Cisco, so use LACP for multi-vendor links.
3. 🤝 **desirable + auto forms a bundle.** The `desirable` side starts the negotiation and `auto` answers.
4. 🚫 **auto + auto never forms.** Neither side starts, both wait.
5. ✅ **Read the same flags as with LACP:** `Po1(SU)` and `(P)` on every member means a healthy bundle.
6. 🛠️ **Configure the trunk on the port-channel interface** once, and the members inherit it.
7. 🧩 **Settings must match on both ends:** native VLAN 99 and allowed VLANs 1, 10, 20 were the same on S-1 and S-2.
8. 🌳 **STP sees one logical link**, so no member port is blocked and all four links carry traffic.

---

## 👨‍💻 Author

<div align="center">

**Maaz Khan**
CCNA-Certified Network and NOC Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-maazkhanms-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maazkhanms)
[![GitHub](https://img.shields.io/badge/GitHub-maazkhanms-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/maazkhanms)

⭐ If this lab helped you, give the repo a star!

`#CCNA` `#CCNP` `#EtherChannel` `#PAgP` `#LinkAggregation` `#VTP` `#Switching` `#CiscoPacketTracer`

</div>
