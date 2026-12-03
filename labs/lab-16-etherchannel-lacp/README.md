# Lab 16 - EtherChannel with LACP (2 Switches)

**CCNP ENCOR Domain:** 3.0 Infrastructure (25%)
**Topics:** EtherChannel, LACP, Link Aggregation, Port-Channel, Trunk Bundling

---

## Topology

![EVE-NG Topology](topology.png)

```
        SW1                              SW2
   Port-channel 10                  Port-channel 15
        |                                |
   e0/0 ================================ e0/0
   e0/1 ================================ e0/1
   e0/2 ================================ e0/2
   e0/3 ================================ e0/3
        |                                |
     4 links bundled via LACP         4 links bundled via LACP
     (active mode)                    (active mode)
     Trunk (dot1q)                    Trunk (dot1q)
```

Both switches bundle 4 Ethernet interfaces into a single logical port-channel using LACP (Link Aggregation Control Protocol).

---

## Objectives

1. Configure a 4-link EtherChannel between two switches using LACP
2. Set the port-channel as a dot1q trunk
3. Verify the bundle is active with all member ports bundled
4. Understand LACP negotiation modes (active vs passive)
5. Understand why channel-group numbers are local to each switch

---

## Switch Table

| Switch | Port-Channel | Member Ports | Mode | Trunk |
|--------|-------------|-------------|------|-------|
| SW1 | Po10 | e0/0 - e0/3 | LACP active | dot1q |
| SW2 | Po15 | e0/0 - e0/3 | LACP active | dot1q |

---

## Config Highlights

### LACP Active-Active

Both sides use `channel-group X mode active`, meaning both actively send LACP packets to negotiate the bundle. This is the most common and reliable mode.

```
interface range ethernet 0/0 - 3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 10 mode active
```

### LACP Negotiation Modes

| SW1 Mode | SW2 Mode | Result |
|----------|----------|--------|
| Active | Active | Channel forms |
| Active | Passive | Channel forms |
| Passive | Passive | Channel does NOT form |

Active sends LACP packets. Passive only responds. At least one side must be active.

### Channel-Group Numbers Are Local

SW1 uses channel-group 10, SW2 uses channel-group 15. These numbers are local to each switch - LACP negotiates the bundle using protocol messages, not matching numbers. The port-channel number just needs to match the channel-group number on the same switch.

### Configure Port-Channel Interface First

Always configure the port-channel interface (trunk settings, etc.) before or alongside the member ports. If you configure member ports first, the port-channel inherits their settings, but doing the port-channel first keeps things clean and predictable.

### Why Trunk on a Port-Channel?

A port-channel is a logical interface that behaves like a single physical port. Setting it as a trunk means all VLANs pass through the entire bundle. Without trunk mode, only the native VLAN would pass.

---

## Verification Commands

### 1. Verify EtherChannel bundle status

```
SW1# show etherchannel summary
```

Expected output flags:
- `SU` = Layer2, in use (port-channel is up and working)
- `P` = bundled in port-channel (member port is active)

```
Group  Port-channel  Protocol    Ports
------+-------------+-----------+------
10     Po10(SU)       LACP      Et0/0(P)  Et0/1(P)  Et0/2(P)  Et0/3(P)
```

If you see `SD` (suspended), `I` (stand-alone), or `D` (down), the bundle did not form correctly.

### 2. Verify LACP neighbor

```
SW1# show lacp neighbor
```
![alt text](image.png)


Expected: Shows the partner (SW2) system ID and port information for each member link.

### 3. Verify port-channel detail

```
SW1# show etherchannel port-channel
```

Expected: Shows the port-channel number, protocol (LACP), and member ports with their status.

### 4. Verify trunk is working on the port-channel

```
SW1# show interfaces port-channel 10 trunk
```

![alt text](image-1.png)

Expected: Port-channel 10 shows as trunking with dot1q encapsulation, allowing all VLANs.

### 5. Verify port-channel interface status

```
SW1# show interfaces port-channel 10 status
```
![alt text](image-2.png)

Expected: Status shows connected, trunk mode.

### 6. Verify from both sides

```
SW2# show etherchannel summary
SW2# show lacp neighbor
```
![alt text](image-3.png)

![alt text](image-4.png)

Expected: SW2 shows Po15 as SU with all 4 ports bundled (P).

---

## Key Concepts

### EtherChannel (Port-Channel)

EtherChannel bundles multiple physical links into one logical link. This provides increased bandwidth (traffic distributed across all member links) and redundancy (if one link fails, the remaining links continue forwarding). The switch treats the bundle as a single interface for STP, so no ports are blocked.

## EtherChannel Negotiation Modes

### LACP (IEEE 802.3ad)

| SW1 Mode | SW2 Mode | Channel Forms? |
|----------|----------|---------------|
| Active   | Active   | Yes           |
| Active   | Passive  | Yes           |
| Passive  | Passive  | No            |

Active sends LACP packets. Passive only listens and responds.
At least one side must be active.

### PAgP (Cisco Proprietary)

| SW1 Mode   | SW2 Mode   | Channel Forms? |
|------------|------------|---------------|
| Desirable  | Desirable  | Yes           |
| Desirable  | Auto       | Yes           |
| Auto       | Auto       | No            |

Desirable actively negotiates. Auto only listens and responds.
At least one side must be desirable.

### Key Rule

Both passive-passive (LACP) and auto-auto (PAgP) will NEVER form a channel.
At least one side must actively initiate negotiation.

### LACP (Link Aggregation Control Protocol)

LACP is the IEEE 802.3ad (now 802.1AX) standard protocol for negotiating EtherChannel. It exchanges LACP Data Units (LACPDUs) between switches to verify both sides agree on the bundle. LACP is preferred over PAgP (Cisco proprietary) because it works across vendors.

### LACP vs PAgP vs Static

| Protocol | Standard | Negotiation | Modes |
|----------|----------|-------------|-------|
| LACP | IEEE 802.3ad | Yes | active / passive |
| PAgP | Cisco proprietary | Yes | desirable / auto |
| Static | None | No | on / on |

Static (`mode on`) forces the channel without negotiation - risky because misconfigurations won't be detected. LACP is the recommended approach.

### Load Balancing

EtherChannel distributes traffic across member links using a hash. Common methods:
- `src-mac` - hash on source MAC
- `dst-mac` - hash on destination MAC
- `src-dst-mac` - hash on both (default on many platforms)
- `src-dst-ip` - hash on source and destination IP

Check with: `show etherchannel load-balance`

### STP and EtherChannel

Without EtherChannel, STP would block redundant links between switches. With EtherChannel, STP sees the bundle as one logical link, so all physical links forward traffic. This is one of the main reasons EtherChannel exists.

### Member Port Requirements

All ports in an EtherChannel must have matching:
- Speed and duplex
- Switchport mode (access or trunk)
- Trunk encapsulation (if trunk)
- Native VLAN and allowed VLANs (if trunk)
- Access VLAN (if access)

A mismatch causes ports to be suspended or the channel to not form.

---

## Design Decisions

- **2-switch topology** - Simplest setup to demonstrate EtherChannel fundamentals without added complexity.
- **4-link bundle** - Shows a realistic multi-link aggregation. Common in real networks for inter-switch links (ISL).
- **LACP active/active** - Most reliable mode. Both sides actively negotiate, catching misconfigurations early.
- **Trunk on port-channel** - Standard practice for switch-to-switch links carrying multiple VLANs.
- **Different channel-group numbers** - Deliberately used 10 and 15 to prove the numbers are locally significant, not matched between peers.

---

## ENCOR Exam Relevance

| Topic | ENCOR Weight | What This Lab Covers |
|-------|-------------|---------------------|
| EtherChannel | 3.0 Infrastructure | LACP bundle with 4 member links as trunk |
| LACP | 3.0 Infrastructure | Active/active negotiation, LACP modes and behavior |
| Link aggregation | 3.0 Infrastructure | Bundling physical links into logical port-channel |
| Trunk configuration | 3.0 Infrastructure | dot1q trunk on port-channel interface |
| STP interaction | 3.0 Infrastructure | EtherChannel as single STP logical link |
| Load balancing | 3.0 Infrastructure | Traffic distribution across member links |

---

## Files

```
lab-16-etherchannel-lacp/
  README.md
  topology.png
  week-16-journal.md
  configs/
    SW1.txt
    SW2.txt
```
