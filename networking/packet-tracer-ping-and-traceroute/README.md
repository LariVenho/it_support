# Packet Tracer: Use Ping and Traceroute to Test Network Connectivity

Cisco Networking Academy Packet Tracer activity 13.2.7. Connectivity problems in a network with both IPv4 and IPv6 clients are located with `ping` and `tracert`, examined with `show` commands on the routers, fixed and verified.

## Topology

![Network topology with routers R1, R2 and R3, switches S1 to S4, IPv4 clients PC1 and PC3 and IPv6 clients PC2 and PC4](images/topology.png)

The Packet Tracer activity file is [use-ping-and-traceroute.pka](use-ping-and-traceroute.pka). It can be opened with Cisco Packet Tracer.

| Network | Devices |
|---|---|
| 10.10.1.96/27 | PC1 (IPv4 client), S1, R1 |
| 2001:DB8:1:1::/64 | PC2 (IPv6 client), S2, R1 |
| 10.10.1.4/30 and 2001:DB8:1:2::/64 | R1 and R2 (serial link) |
| 10.10.1.8/30 and 2001:DB8:1:3::/64 | R2 and R3 (serial link) |
| 10.10.1.16/28 | PC3 (IPv4 client), S3, R3 |
| 2001:DB8:1:4::/64 | PC4 (IPv6 client), S4, R3 |

## Objectives

- Part 1: Test and restore IPv4 connectivity
- Part 2: Test and restore IPv6 connectivity

## Part 1: Test and restore IPv4 connectivity

### Locate the source of the failure

**From PC1, trace the route to PC3. What is the last successful IPv4 address reached?**
10.10.1.97 (R1, the default gateway of PC1).

**From PC3, trace the route to PC1. What is the last successful IPv4 address reached?**
10.10.1.17 (R3, the default gateway of PC3).

The traces stop at the edge routers, so the problem is on the serial links between them.

**`show ip interface brief` on R1: there are two IPv4 addresses on the router. One was recorded above. What is the other?**
10.10.1.6.

**`show ip route` on R1: which two networks are connected to Serial0/0/1?**

```
C    10.10.1.4/30 is directly connected, Serial0/0/1
L    10.10.1.6/32 is directly connected, Serial0/0/1
```

### Propose a solution

**What is the error?**
The devices on the link between R1 and R2 are not in the same network. The R2 Serial0/0/0 address is not in the 10.10.1.4/30 network used by R1 Serial0/0/1.

**What solution would you propose?**
Give R2 Serial0/0/0 the free address of the 10.10.1.4/30 network:

```
R2(config)# interface serial 0/0/0
R2(config-if)# ip address 10.10.1.5 255.255.255.252
```

### Verify

**From PC3, test connectivity to PC1. Is the problem resolved?**
Yes.

## Part 2: Test and restore IPv6 connectivity

### Locate the source of the failure

**From PC2, trace the route to PC4. What is the last successful IPv6 address reached?**
2001:DB8:1:3::2.

**`show ipv6 interface brief` on R3: there are two IPv6 addresses on the router. Is there a discrepancy with the default gateway of PC4?**
Yes. The default gateway of PC4 is FE80::2, but the link-local address of R3 is FE80::3.

### Propose a solution

**What is the error?**
The IPv6 default gateway of PC4 is wrong.

**What solution would you propose?**
Set the IPv6 default gateway of PC4 to FE80::3.

### Verify

**From PC4, test connectivity to PC2. Is the problem resolved?**
Yes.

## Summary of the problems found

| # | Problem | Fix |
|---|---|---|
| 1 | IPv4: the R2 Serial0/0/0 address was not in the same network as R1 Serial0/0/1 | `ip address 10.10.1.5 255.255.255.252` on R2 Serial0/0/0 |
| 2 | IPv6: PC4 had the wrong default gateway (FE80::2) | Default gateway of PC4 set to FE80::3 |
