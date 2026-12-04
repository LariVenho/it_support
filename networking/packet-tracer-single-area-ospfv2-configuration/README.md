# Packet Tracer: Single-Area OSPFv2 Configuration

Cisco Networking Academy Packet Tracer activity 2.7.1. Single-area OSPFv2 is configured in a test network that has both point-to-point links (Headquarters) and a broadcast multiaccess network (Data Services). The interfaces and the local LANs are already configured, and the task is to complete the OSPF configuration according to a list of requirements. When the task is complete, all hosts can ping the internet server.

## Objectives

- Implement single-area OSPFv2 in both point-to-point and broadcast multiaccess networks

## Topology

![Network topology with the Headquarters routers P2P-1 to P2P-3 and the Data Services routers BC-1 to BC-3 in OSPF area 0](images/topology.png)

The Packet Tracer activity file is [single-area-ospfv2-configuration.pka](single-area-ospfv2-configuration.pka). It can be opened with Cisco Packet Tracer.

| Network | Devices |
|---|---|
| 10.0.0.0/30 | P2P-1 (S0/1/0) and P2P-2 (S0/1/0) |
| 10.0.0.4/30 | P2P-2 (S0/1/1) and P2P-3 (S0/1/0) |
| 10.0.0.8/30 | P2P-1 (S0/1/1) and P2P-3 (S0/1/1) |
| 10.0.0.12/30 | P2P-1 (S0/2/0) and BC-1 (S0/1/0) |
| 10.0.1.0/29 | BC-1 (G0/0/0), BC-2 (G0/0/1), BC-3 (G0/0/1) and a switch |
| 192.168.1.0/24 | P2P-2 (G0/0/0) and PC 1 |
| 192.168.2.0/24 | P2P-2 (G0/0/1) and Laptop 1 |
| 192.168.3.0/28 | P2P-3 (G0/0/0) and the Workgroup Server |
| 192.168.4.0/24 | BC-2 (G0/0/0) and PC 2 |
| 192.168.5.0/24 | BC-3 (G0/0/0) and PC 3 |
| 64.0.100.0/30 | BC-1 (S0/1/1) and the ISP cloud |

## Addressing table

| Device | Interface | IP address / prefix |
|---|---|---|
| P2P-1 | S0/1/0 | 10.0.0.1/30 |
| P2P-1 | S0/1/1 | 10.0.0.9/30 |
| P2P-1 | S0/2/0 | 10.0.0.13/30 |
| P2P-2 | S0/1/0 | 10.0.0.2/30 |
| P2P-2 | S0/1/1 | 10.0.0.5/30 |
| P2P-2 | G0/0/0 | 192.168.1.1/24 |
| P2P-2 | G0/0/1 | 192.168.2.1/24 |
| P2P-3 | S0/1/0 | 10.0.0.6/30 |
| P2P-3 | S0/1/1 | 10.0.0.10/30 |
| P2P-3 | G0/0/0 | 192.168.3.1/28 |
| BC-1 | S0/1/0 | 10.0.0.14/30 |
| BC-1 | S0/1/1 | 64.0.100.2/30 |
| BC-1 | G0/0/0 | 10.0.1.1/29 |
| BC-2 | G0/0/0 | 192.168.4.1/24 |
| BC-2 | G0/0/1 | 10.0.1.2/29 |
| BC-3 | G0/0/0 | 192.168.5.1/24 |
| BC-3 | G0/0/1 | 10.0.1.3/29 |
| Internet Server | NIC | 203.0.113.100/24 |
| PC 1 | NIC | 192.168.1.10/24 |
| Laptop 1 | NIC | 192.168.2.20/24 |
| Workgroup Server | NIC | 192.168.3.14/28 |
| PC 2 | NIC | 192.168.4.40/24 |
| PC 3 | NIC | 192.168.5.50/24 |

The addressing table in the original activity lists the BC-2 G0/0/0 prefix as /30. This README uses /24, which is the prefix shown in the topology and the one that matches PC 2 (192.168.4.40/24).

## Requirements

OSPF process ID 10 is used on all routers.

- Activate OSPF with network statements and inverse masks on the routers in the Headquarters network.
- Activate OSPF by configuring the interfaces of the devices in the Data Services network, where required.
- Configure the router IDs of the multiaccess network routers: BC-1 6.6.6.6, BC-2 5.5.5.5 and BC-3 4.4.4.4.
- Do not send routing updates into networks where they are not required.
- Give BC-1 the highest OSPF interface priority so that it is always the designated router of the multiaccess network.
- Configure a default route to the ISP cloud using the exit interface argument.
- Distribute the default route automatically to all routers in the network.
- Set the OSPF cost of Gigabit Ethernet interfaces to 10 and of Fast Ethernet interfaces to 100.
- Set the OSPF cost of the P2P-1 interface Serial0/1/1 to 50.
- Set the hello and dead timers on the interfaces that connect P2P-1 and BC-1 to twice the default values.

## Configuration

### How each requirement was met

| Requirement | Configuration |
|---|---|
| Process ID 10, Headquarters | `router ospf 10` with `network` statements and inverse masks in area 0 |
| Process ID 10, Data Services | `router ospf 10` and `ip ospf 10 area 0` on the interfaces that take part in OSPF |
| Router IDs | `router-id` under `router ospf 10` on BC-1, BC-2 and BC-3 |
| No updates into LANs | `passive-interface` on the LAN interfaces |
| BC-1 is always the DR | `ip ospf priority 255` on BC-1 G0/0/0 |
| Default route | `ip route 0.0.0.0 0.0.0.0 Serial0/1/1` on BC-1 |
| Default route to all routers | `default-information originate` on BC-1 |
| Gigabit cost 10, Fast Ethernet cost 100 | `auto-cost reference-bandwidth 10000` on all routers |
| P2P-1 S0/1/1 cost 50 | `ip ospf cost 50` |
| Timers twice the default | `ip ospf hello-interval 20` and `ip ospf dead-interval 80` on P2P-1 S0/2/0 and BC-1 S0/1/0 |

The default timers on a serial point-to-point link are hello 10 seconds and dead 40 seconds, so twice the default is 20 and 80. A reference bandwidth of 10000 Mbps gives a cost of 10 for a Gigabit Ethernet interface (1000 Mbps) and 100 for a Fast Ethernet interface (100 Mbps).

### P2P-1

```
router ospf 10
 auto-cost reference-bandwidth 10000
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.8 0.0.0.3 area 0
 network 10.0.0.12 0.0.0.3 area 0
 exit
interface serial 0/1/1
 ip ospf cost 50
 exit
interface serial 0/2/0
 ip ospf hello-interval 20
 ip ospf dead-interval 80
 exit
```

### P2P-2

```
router ospf 10
 auto-cost reference-bandwidth 10000
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.4 0.0.0.3 area 0
 network 192.168.1.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.255 area 0
 passive-interface g0/0/0
 passive-interface g0/0/1
 exit
```

### P2P-3

```
router ospf 10
 auto-cost reference-bandwidth 10000
 network 10.0.0.4 0.0.0.3 area 0
 network 10.0.0.8 0.0.0.3 area 0
 network 192.168.3.0 0.0.0.15 area 0
 passive-interface g0/0/0
 exit
```

### BC-1

```
router ospf 10
 router-id 6.6.6.6
 auto-cost reference-bandwidth 10000
 default-information originate
 exit
ip route 0.0.0.0 0.0.0.0 serial 0/1/1
interface serial 0/1/0
 ip ospf 10 area 0
 ip ospf hello-interval 20
 ip ospf dead-interval 80
 exit
interface g0/0/0
 ip ospf 10 area 0
 ip ospf priority 255
 exit
```

### BC-2

```
router ospf 10
 router-id 5.5.5.5
 auto-cost reference-bandwidth 10000
 passive-interface g0/0/0
 exit
interface g0/0/0
 ip ospf 10 area 0
 exit
interface g0/0/1
 ip ospf 10 area 0
 exit
```

### BC-3

```
router ospf 10
 router-id 4.4.4.4
 auto-cost reference-bandwidth 10000
 passive-interface g0/0/0
 exit
interface g0/0/0
 ip ospf 10 area 0
 exit
interface g0/0/1
 ip ospf 10 area 0
 exit
```

## Verification

The configuration is checked with these commands:

- `show ip ospf neighbor` to see the adjacencies and the DR and BDR on the multiaccess network
- `show ip ospf interface` to check the process ID, cost, priority, timers and passive interfaces
- `show ip protocols` to check the router IDs, the networks and the passive interfaces
- `show ip route` to check that the OSPF routes and the default route `O*E2` are learned

When the configuration is complete, all hosts (PC 1, Laptop 1, Workgroup Server, PC 2 and PC 3) can ping the internet server at 203.0.113.100.
