# Packet Tracer: Verify Single-Area OSPFv2

Cisco Networking Academy Packet Tracer activity. The operation of an existing single-area OSPFv2 network is verified with `show` commands, and then a new branch office LAN behind router R4 is connected to the network and its connectivity is tested.

## Objectives

- Identify and verify the status of OSPF neighbors
- Determine how the routes are being learned in the network
- Explain how the neighbor state is determined
- Examine the settings for the OSPF process
- Add a new LAN into an existing OSPF network and verify connectivity

## Scenario

The branch office network is configured to exchange routes with OSPFv2 in a single area (area 0). There is full access to the IOS on routers R3 and R4, and read-only access to the enterprise LAN routers R1 and R2 with a provided account. The existing OSPF network is verified first. After that, the new branch office LAN (192.168.11.0/24 with a switch and an access point behind R4) is connected and the OSPF routes for it are checked.

## Topology

![Network topology with routers R1 to R4, switches S1 to S4, PC1 to PC3, an access point and a laptop](images/topology.png)

| Network | Devices |
|---|---|
| 172.16.1.0/24 | PC1 (172.16.1.2), S1, R1 (G0/0) |
| 172.16.2.0/24 | PC2 (172.16.2.2), S2, R2 (G0/0) |
| 172.16.3.0/30 | R1 and R2 (serial link) |
| 192.168.10.4/30 | R1 and R3 (serial link) |
| 192.168.10.8/30 | R2 and R3 (serial link) |
| 192.168.1.0/24 | R3 (G0/0), S3, PC3 (192.168.1.3), R4 (G0/0/0, 192.168.1.2) |
| 192.168.11.0/24 | R4 (G0/0/1), S4, access point, laptop (DHCP) |

Link addresses from the routing tables and the lab: R1 S0/0/0 172.16.3.1 and R2 S0/0/0 172.16.3.2, R1 S0/0/1 192.168.10.5 and R3 S0/0/0 192.168.10.6, R2 S0/0/1 192.168.10.9 and R3 S0/0/1 192.168.10.10. R2 has the connection to the ISP network, with the ISP router at 64.100.54.5.

A few rows of the addressing table in the original lab document do not match the topology (for example the ISP link and the PC3 address). This README follows the topology and the command output.

## Part 1: Verify the existing OSPFv2 network operation

Commands used: `show ip interface brief`, `show ip route`, `show ip route ospf`, `show ip ospf neighbor`, `show ip protocols`, `show ip ospf` and `show ip ospf interface`.

### Step 1: Verify OSPFv2 operation on R1

**How did R1 receive the default route?**
Through OSPF. The route is marked `O*E2`: it was learned with OSPF and it is an external type 2 default route.

**From which router did R1 receive the default route?**
From R2. The next hop is 172.16.3.2, which is the S0/0/0 interface of R2, and R2 is the router connected to the ISP.

**How can the output of `show ip route` be filtered to show only the OSPF routes?**
With `show ip route ospf`.

**Which routers have formed adjacencies with R1?**
R2 and R3.

**What are the router IDs and states of the routers in the `show ip ospf neighbor` output?**

| Router ID | State |
|---|---|
| 2.2.2.2 | FULL/ - |
| 3.3.3.3 | FULL/ - |

**Are all of the adjacent routers shown in the output?**
Yes. R4 is not connected yet.

**Is a ping from PC1 to the ISP router successful?**
Yes.

### Step 2: Verify OSPFv2 operation on R2

**How did R2 learn the default route to the ISP?**
With a static route. The last line of the routing table is `S* 0.0.0.0/0 [1/0] via 64.100.54.5`.

**What type of OSPF network is attached to the G0/0 interface of R2?**
Broadcast.

**Are OSPF hello packets being sent out this interface?**
No. G0/0 is configured as a passive interface, so no hello packets are sent out of it.

**Is a ping from PC2 to the S0/0/1 address of R3 successful?**
Yes.

### Step 3: Verify OSPFv2 operation on R3

**Router R3 is routing for which networks (`show ip protocols`)?**

- 192.168.1.0 0.0.0.255 area 0
- 192.168.10.4 0.0.0.3 area 0
- 192.168.10.8 0.0.0.3 area 0

**What is the neighbor priority shown for the OSPF neighbor routers in `show ip ospf neighbor detail`?**
0.

**Is a ping from PC3 to the ISP router successful?**
Yes.

## Part 2: Add the new branch office LAN to the OSPFv2 network

### Step 1: Verify the OSPFv2 configuration on R4

`show run | begin router ospf` was used on R4 to check that the network statements are present for the networks configured on the router.

**Which interface is configured not to send OSPF update packets?**
GigabitEthernet0/0/1, the interface toward the new LAN (passive interface).

### Step 2: Connect R4 to the OSPFv2 network

R4 interface G0/0/0 was connected to interface G0/1 on switch S3 with an Ethernet straight-through cable. After that, `show ip ospf neighbor` was used to verify the adjacency between R4 and R3.

**What state is displayed for R3 on R4?**
FULL/DR.

**Why is the state of R4 different from the state of R1 and R2 (on R3)?**
R1 and R2 are connected to R3 with serial point-to-point links, where no designated router (DR) is elected because there are only two routers on the link. R4 is on the same Ethernet segment as R3, where a DR and a BDR are elected. Because the connection goes through a switch, more routers could join the segment, so a primary router and a backup router are chosen.

**Is a ping from the laptop to PC2 successful?**
Yes. The new LAN behind R4 can reach the rest of the OSPF network, so the routes for 192.168.11.0/24 are being propagated.

## What this activity shows

- Routes learned from OSPF are marked with `O` in the routing table, and the default route that R2 distributes into OSPF appears as `O*E2` on the other routers.
- `show ip ospf neighbor` shows the neighbor router IDs and states: `FULL/ -` on point-to-point links and `FULL/DR` or `FULL/BDR` on Ethernet segments.
- A passive interface does not send OSPF hello packets, so no adjacency can form through it, but its network is still advertised.
- When a new router is connected to an existing OSPF network, the adjacency, the neighbor state and the learned routes can be checked with the `show` commands before testing end-to-end connectivity with ping.
