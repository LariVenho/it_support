# Lab: Configure Basic Router Settings

Cisco Networking Academy lab 1.6.2. A Cisco 4221 router is configured with basic settings, secured for SSH-only remote management and given IPv4 and IPv6 addresses on three interfaces. The configuration is then verified with ping, an SSH session and `show` commands. The lab was done on the physical Cisco equipment of the Keuda network lab. This was a condensed run: the switch was not used and only one PC was connected.

![The Cisco 4200 Series router used in the lab](images/01-router-front.jpg)

*The Cisco 4221 router used in the lab.*

## Objectives

- Part 1: Set up the topology and initialize devices
- Part 2: Configure devices and verify connectivity
- Part 3: Display router information

## Topology

The lab topology has a switch (S1) and two PCs (PC-A and PC-B). In this run the switch was left out and only one PC was used.

| Device | Interface | Connected to |
|---|---|---|
| R1 | G0/0/1 | PC NIC (addressed as PC-A in the addressing table) |
| R1 | G0/0/0 | Nothing connected |
| PC | NIC | R1 G0/0/1 |

The router is configured through its console port with PuTTY on a laptop, using a USB to serial adapter and a Cisco console cable.

![USB to serial adapter and the light blue Cisco console cable connected to the laptop](images/02-console-cable.jpg)

*The USB to serial adapter and the console cable.*

## Addressing table

| Device | Interface | IP address / prefix | Default gateway |
|---|---|---|---|
| R1 | G0/0/0 | 192.168.0.1 /24 | N/A |
| R1 | G0/0/0 | 2001:db8:acad::1 /64 | N/A |
| R1 | G0/0/0 | fe80::1 | N/A |
| R1 | G0/0/1 | 192.168.1.1 /24 | N/A |
| R1 | G0/0/1 | 2001:db8:acad:1::1 /64 | N/A |
| R1 | G0/0/1 | fe80::1 | N/A |
| R1 | Loopback0 | 10.0.0.1 /24 | N/A |
| R1 | Loopback0 | 2001:db8:acad:2::1 /64 | N/A |
| R1 | Loopback0 | fe80::1 | N/A |
| PC-A | NIC | 192.168.1.10 /24 | 192.168.1.1 |
| PC-A | NIC | 2001:db8:acad:1::10 /64 | fe80::1 |

The lab also defines PC-B (192.168.0.10 /24 and 2001:db8:acad::10 /64, gateway 192.168.0.1 and fe80::1) on G0/0/0. PC-B was not used in this run, but G0/0/0 was configured with its address anyway.

## A note about passwords

The passwords used in the lab are not published here. In the commands below they are shown as placeholders such as `<enable-password>`. The minimum password length was set to 12 characters, as the lab requires. In the screenshots the password hashes and other identifying details are blacked out or cropped.

## Part 1: Set up the topology and initialize devices

The PC was cabled directly to the router interface G0/0/1 and the router was powered on. The router had been erased and had no startup configuration.

## Part 2: Configure devices and verify connectivity

### Configure the PC interface

The IPv4 and IPv6 addresses and the default gateway of the PC were set according to the PC-A rows of the addressing table.

### Configure the router

The router was configured over the console connection.

```
enable
configure terminal
hostname R1
ip domain name ccna-lab.com
no ip domain lookup
service password-encryption
security passwords min-length 12
username SSHadmin secret <ssh-password>
crypto key generate rsa
enable secret <enable-password>
line console 0
 password <console-password>
 exec-timeout 4 0
 login
 exit
line vty 0 4
 password <vty-password>
 exec-timeout 4 0
 transport input ssh
 login local
 exit
banner motd $ Authorized Users Only! $
ipv6 unicast-routing
interface g0/0/0
 ip address 192.168.0.1 255.255.255.0
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:acad::1/64
 description Connection to PC-B
 no shutdown
 exit
interface g0/0/1
 ip address 192.168.1.1 255.255.255.0
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:acad:1::1/64
 description Connection to S1
 no shutdown
 exit
interface loopback0
 ip address 10.0.0.1 255.255.255.0
 ipv6 address fe80::1 link-local
 ipv6 address 2001:db8:acad:2::1/64
 description loopback adapter
 no shutdown
 exit
login block-for 120 attempts 3 within 60
exit
clock set <time> <day> <month> <year>
copy running-config startup-config
```

The RSA key pair was generated with a 2048-bit modulus. The commands do the following:

| Setting | Effect |
|---|---|
| `service password-encryption` | Encrypts the plaintext line passwords in the configuration |
| `security passwords min-length 12` | Requires passwords of at least 12 characters |
| `username SSHadmin secret ...` | Creates the local account used for SSH logins |
| `transport input ssh` and `login local` on the vty lines | Allows only SSH and checks logins against the local user database |
| `exec-timeout 4 0` | Disconnects idle console and vty sessions after four minutes |
| `login block-for 120 attempts 3 within 60` | Blocks vty logins for two minutes after three failed attempts within 60 seconds |
| `ipv6 unicast-routing` | Enables IPv6 routing on the router |

The saved configuration shows the settings in place. The global settings and the interfaces below were captured from an SSH session to the router's IPv6 link-local address `fe80::1`.

![Running configuration with no ip domain lookup, the domain name ccna-lab.com, login block-for 120 attempts 3 within 60 and ipv6 unicast-routing](images/04-running-config-global.jpg)

*Global settings in the running configuration: DNS lookup disabled, domain name, login blocking and IPv6 routing.*

![Running configuration of the Loopback0 and GigabitEthernet0/0/0 interfaces](images/05-running-config-loopback-g000.jpg)

*The Loopback0 and G0/0/0 interfaces with their descriptions, IPv4 addresses and IPv6 addresses.*

![Running configuration of the GigabitEthernet0/0/1 interface, the MOTD banner and the console line](images/06-running-config-g001-banner-console.jpg)

*The G0/0/1 interface, the banner and the start of the console line. The password hash is blacked out.*

![Running configuration of the console, aux and vty lines](images/07-running-config-lines.jpg)

*The console line and the vty lines: four minute timeouts, login local and SSH only on the vty lines. The password hashes are blacked out.*

### Verify network connectivity

Connectivity was checked with ping. The first ping attempts failed because the PC had an incorrect IP configuration. After the configuration was corrected, the pings succeeded.

![Command Prompt showing four successful replies from 192.168.1.1 with TTL 255](images/11-ping-r1.jpg)

*Ping from the PC to the router address 192.168.1.1: four replies, no loss. The user name is blacked out.*

### Remote access with SSH

The router was reached over SSH with Tera Term, logging in as the local user `SSHadmin`. The IPv4 session used the address 192.168.1.1, and the MOTD banner was shown on login.

![Tera Term SSH session to 192.168.1.1 showing the banner Authorized Users Only and the R1 prompt](images/03-ssh-ipv4-banner.jpg)

*SSH session over IPv4 to 192.168.1.1 with the banner and the user EXEC prompt.*

The IPv6 session used the link-local address `fe80::1`, shown in the Tera Term title bar in the screenshots above and below.

#### Why is the Telnet protocol considered to be a security risk?

Telnet sends everything in plain text, including user names and passwords. Anyone who can capture the traffic on the network can read the credentials and the commands. SSH encrypts the session, which is why the vty lines were limited to SSH.

#### What would be the result of reloading the router before running `copy running-config startup-config`?

The changes made since the last save would be lost. The router would start with the previous startup configuration, which here was empty because the router had been erased.

## Part 3: Display router information

### Display the startup configuration

The passwords in the startup configuration are not shown in plain text. The console and vty line passwords are shown as type 7 encrypted strings because of `service password-encryption`, and the `SSHadmin` password is stored as a hashed secret.

The command `show startup-config | section vty` filters the output so that only the `line vty 0 4` section is shown: the timeout, the password line, `login local` and `transport input ssh`.

![Output of show startup-config | section vty with the password hash blacked out](images/08-startup-config-section-vty.jpg)

*Output of `show startup-config | section vty`. The password hash is blacked out.*

### Display the routing table

The code `C` marks a directly connected network, and `L` marks a local address of the router. The routing table shows two entries with the `C` code: 10.0.0.0/24 on Loopback0 and 192.168.1.0/24 on GigabitEthernet0/0/1. Each of them has a matching `L` entry for the router's own address (10.0.0.1/32 and 192.168.1.1/32). The gateway of last resort is not set.

The network 192.168.0.0/24 is not in the table because the G0/0/0 interface was down: nothing was connected to it in this run (see the interface summary below). The table would show three `C` entries if all three interfaces were up.

![Output of show ip route listing the connected and local routes](images/09-show-ip-route.jpg)

*Output of `show ip route`.*

### Display a summary of the interfaces

The command `no shutdown` changed the status of the interfaces from administratively down to up.

`show ip interface brief` and `show ipv6 interface brief` list the interfaces with their addresses. G0/0/1 and Loopback0 were up. G0/0/0 was down because nothing was connected to it, shown as `[down/down]` in the IPv6 summary.

![Output of show ip interface brief and show ipv6 interface brief](images/10-show-interfaces-brief.jpg)

*Output of `show ip interface brief` and `show ipv6 interface brief`.*

#### What is the meaning of the [up/up] part of the output?

The first value is the status of the interface (the physical layer) and the second is the status of the line protocol (the data link layer). `[up/up]` means that the interface is enabled and working and that the line protocol is up as well.

## Reflection questions

1. A technician suspects that an interface was not enabled. Which `show` command can be used? `show ip interface brief` (or `show ipv6 interface brief`) shows the status of every interface, and an interface that was not enabled is shown as administratively down.
2. A technician suspects that an interface was assigned an incorrect subnet mask. Which `show` command can be used? `show running-config` shows the configured address and mask of each interface, and `show ip interface` shows them together with the interface status.
