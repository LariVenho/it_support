# Packet Tracer: Configure Secure Passwords and SSH

Cisco Networking Academy Packet Tracer activity 16.4.6. A router (RTA) and a switch (SW1) are prepared for deployment: before they are connected to the network, their administrative access is secured with encrypted passwords, local user accounts and SSH-only remote management.

## Topology

![Network topology](images/topology.png)

| Device | Interface | IP address | Subnet mask | Default gateway |
|---|---|---|---|---|
| RTA | G0/0 | 172.16.1.1 | 255.255.255.0 | N/A |
| PCA | NIC | 172.16.1.10 | 255.255.255.0 | 172.16.1.1 |
| SW1 | VLAN 1 | 172.16.1.2 | 255.255.255.0 | 172.16.1.1 |

PCA is connected to SW1 with Ethernet and to RTA with a console cable. The console cable is used for the first configuration, because the router cannot be reached over the network before it has an IP address and remote access set up.

The original Packet Tracer activity file is [configure-secure-passwords-and-ssh.pka](configure-secure-passwords-and-ssh.pka). It can be opened with Cisco Packet Tracer.

## The idea

A new network device is reachable by anyone who can connect to it, and by default its passwords are stored in plain text and remote access may use Telnet, which sends everything unencrypted. The goal is that after the configuration:

1. Only a named user with a strong password can log in remotely.
2. The login and the whole session are encrypted (SSH).
3. Password guessing is slowed down and idle sessions do not stay open.
4. Passwords cannot be read from the configuration file.

The steps below build towards this in order, because SSH depends on the earlier ones.

## Step 1: Secure the router (RTA)

### Addressing and hostname

```
hostname RTA
interface g0/0
 ip address 172.16.1.1 255.255.255.0
 no shutdown
```

The IP address makes the router reachable from PCA over the network, which is needed later for the SSH test. The hostname is also needed for SSH, as the next steps show.

### Passwords

```
service password-encryption
security passwords min-length 10
enable secret <strong-password>
```

- `service password-encryption` hides the plain-text passwords in the configuration, so they cannot be read over someone's shoulder or from a copied configuration file.
- `security passwords min-length 10` makes the router refuse passwords shorter than 10 characters, so weak passwords cannot be set by accident.
- `enable secret` protects privileged EXEC mode with a hashed password. Even a user who gets in cannot change the configuration without it.

### Preparing for SSH

```
no ip domain-lookup
ip domain-name CCNA.com
username <user> secret <strong-password>
crypto key generate rsa
  How many bits in the modulus [512]: 1024
```

- `no ip domain-lookup` stops the router from treating a mistyped command as a host name and trying to resolve it, which would freeze the console for a while.
- SSH encrypts the session with an RSA key pair. The router names the key from its **hostname and domain name** (here `RTA.CCNA.com`), which is why both must be set before the keys can be generated.
- The local user account gives SSH something to authenticate against: a person logs in with a user name and a password, not with a shared line password.
- A 1024-bit key is the minimum for SSH version 2.

### Protecting the login

```
login block-for 180 attempts 4 within 120
line vty 0 4
 transport input ssh
 login local
 exec-timeout 6
```

- `login block-for 180 attempts 4 within 120` blocks all logins for three minutes after four failed attempts within two minutes. This makes guessing passwords by brute force very slow.
- `transport input ssh` allows only SSH on the remote access (vty) lines, so Telnet can no longer be used.
- `login local` makes the vty lines check the user name and password against the local user account created above.
- `exec-timeout 6` closes a remote session after six minutes of inactivity, so an unattended session does not stay open for someone else to use.

### Save and test

```
copy running-config startup-config
```

The configuration is saved to NVRAM so that it survives a restart. The result is tested from the command prompt of PCA:

```
C:\> ssh -l <user> 172.16.1.1
```

The SSH login works with the local user account. This confirms that every part of the chain is in place: IP address, hostname and domain name, RSA keys, user account and the vty line settings.

## Step 2: Secure the switch (SW1)

The switch gets the same security measures as the router, plus two settings that are specific to a switch.

```
hostname SW1
interface vlan 1
 ip address 172.16.1.2 255.255.255.0
 no shutdown
 exit
ip default-gateway 172.16.1.1
interface range f0/2-24, g0/2
 shutdown
 exit
service password-encryption
enable secret <strong-password>
no ip domain-lookup
ip domain-name CCNA.com
username <user> secret <strong-password>
crypto key generate rsa
  How many bits in the modulus [512]: 1024
line vty 0 4
 transport input ssh
 login local
 exec-timeout 6
 exit
copy running-config startup-config
```

What is different on the switch:

- **Management address on VLAN 1.** A layer 2 switch has no IP addresses on its ports. The address is given to the virtual VLAN 1 interface so that the switch can be managed over the network.
- **Default gateway.** The switch is not a router, so it needs a default gateway to answer management connections that come from other networks.
- **Unused ports shut down.** Only F0/1 and G0/1 are in use. The other ports are shut down with one `interface range` command, so that nobody can plug an unknown device into a free port and get access to the network.

## Result

| Measure | Router RTA | Switch SW1 |
|---|---|---|
| Passwords encrypted in the configuration | ✅ | ✅ |
| Privileged mode protected with `enable secret` | ✅ | ✅ |
| Local user account | ✅ | ✅ |
| SSH only, Telnet disabled | ✅ | ✅ |
| Idle sessions closed after 6 minutes | ✅ | ✅ |
| Minimum password length 10 | ✅ | |
| Login blocking after failed attempts | ✅ | |
| Unused ports shut down | | ✅ |
| Configuration saved to NVRAM | ✅ | ✅ |

The passwords and user names used in the activity are shown as placeholders.
