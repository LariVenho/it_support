# Active Directory environment: plan and implementation

A small Windows domain built in VMware Workstation from a written change plan. The server `DC` (Windows Server 2022) is the domain controller of `main.local` and also runs DNS and DHCP. A Windows 11 workstation gets its network settings from DHCP and is joined to the domain. Two departments have their own shared folders, there is a common shared folder where users can only edit their own files, every user has a home folder, and the administrator account is kept separate from the department users.

I presented the finished environment in class.

## 1. Plan

| Item | Plan |
|---|---|
| Server | `DC`, Windows Server 2022, IP `172.16.10.10/24`, gateway `172.16.10.2` |
| Workstation | Windows 11, IP address from DHCP |
| Domain | `main.local` (NetBIOS name `MAIN`), AD DS and DNS on `DC` |
| DHCP | `172.16.10.100` - `172.16.10.200`, printer reservation `172.16.10.50` |
| Shares | `Laskutus`, `Asiakaspalvelu`, `Yhteinen` and home folders (`Koti`) |

| Group | Users |
|---|---|
| Laskutus (Billing) | Matti Mallikas, Joonas Mononen |
| Asiakaspalvelu (Customer service) | Pekka Peitsi, Lasse Laukkanen |
| Domain Admins | Lari Venho (`lvenho`) |
| Protected Users | Lari Venho (`lvenho`) |

Each group can open only its own share, and both groups can open `Yhteinen`. In the department shares the members can edit each other's files. In `Yhteinen` everyone can see everything, but users can only edit their own files.

The implementation follows the original plan. The differences are mostly names: the server is `DC` instead of `Server01` (IP `172.16.10.10` instead of `172.16.10.1`), and the group `HelpDesk` became `Asiakaspalvelu`.

## 2. Implementation

### 2.1 Virtual machines and network

- A virtual machine for the server and one for the workstation in VMware Workstation.
- Both are on the same NAT network (VMnet8).
- The DHCP service of VMware is turned off, so that only the Windows Server hands out addresses.

![Server virtual machine hardware](images/01-vm-hardware.png)

*The server virtual machine: 4 GB RAM, 60 GB disk and the network adapter on VMnet8.*

### 2.2 Basic server settings

- Static IP address `172.16.10.10/24` and default gateway `172.16.10.2`.
- The DNS server is the server itself, because it becomes the DNS server of the domain. No alternate DNS server: external names are handled by DNS forwarders (see 2.4).
- The computer was renamed to `DC` before Active Directory was installed.
- A strong password for the built-in Administrator account, because it becomes the domain administrator.

![IPv4 settings of the server](images/02-server-ipv4-settings.png)

*Static IPv4 settings: the server uses its own address `172.16.10.10` as the DNS server.*

### 2.3 Active Directory and DNS

- Installed the **Active Directory Domain Services** role (Server Manager > Add Roles and Features).
- Promoted the server to a domain controller and created a new forest `main.local`.
- The DNS server was installed at the same time. The NetBIOS name of the domain is `MAIN`.

![Creating the new forest main.local](images/03-new-forest-main-local.png)

*Deployment configuration: a new forest with the root domain `main.local`.*

### 2.4 DNS settings

- A **reverse lookup zone** for the network `172.16.10.0` (primary, stored in Active Directory, secure dynamic updates only). It turns an IP address back into a name.
- The A record of the server got a matching PTR record (IP > name). The A record existed before the reverse zone, so the PTR record was not created automatically. The workstations got their PTR records automatically when they received an address.
- **Forwarders** `8.8.8.8` and `172.16.10.2` resolve external names such as google.com.
- Tested with `nslookup` that a name, an IP address and an external name resolve.

![PTR record in the reverse lookup zone](images/04-ptr-record.png)

*The reverse lookup zone `10.16.172.in-addr.arpa` with the PTR record `172.16.10.10` > `dc.main.local`.*

![DNS tests with nslookup](images/05-dns-tests.png)

*DNS tests: an external name (`8.8.8.8` > `dns.google`), IP > name and name > IP for the server.*

### 2.5 DHCP

- Installed the DHCP role and **authorized** it in Active Directory with `MAIN\Administrator`.
- Created the scope **Clients**: `172.16.10.100` - `172.16.10.200`.
- The clients also get the default gateway `172.16.10.2`, the DNS server `172.16.10.10` and the domain `main.local`.
- A **reservation** for a printer: the printer always gets the same address `172.16.10.50` based on its MAC address.

![DHCP scope address range](images/06-dhcp-scope-range.png)

*The address range of the scope.*

![DHCP domain name and DNS server options](images/07-dhcp-dns-options.png)

*The parent domain `main.local` and the DNS server `172.16.10.10` for the clients.*

![DHCP reservation for the printer](images/08-dhcp-reservation-printer.png)

*The reservation `172.16.10.50` for the printer.*

### 2.6 Organizational units, groups and users

- An organizational unit **Yritys** with the OUs **Laskutus** and **Asiakaspalvelu** under it.
- Each OU has a security group with the same name and its users.
- Every user has a home folder: drive `Z:` = `\\DC\Koti\%username%`.
- The administrator account Lari Venho is in the root of the `Yritys` OU, separate from the departments, and it is not used for normal work.
- The administrator account is a member of **Protected Users**. The group blocks NTLM sign-in and the caching of credentials, which makes stealing the credentials harder. The built-in Administrator was left out of the group as a backup account.

![Asiakaspalvelu OU](images/09-ou-asiakaspalvelu.png)

*The `Asiakaspalvelu` OU: the group and the users Lasse Laukkanen and Pekka Peitsi.*

![Protected Users group](images/10-protected-users.png)

*The administrator account Lari Venho is a member of Protected Users.*

### 2.7 Shared folders and permissions

- The department folders are in `C:\Jaot` and the home folders in `C:\Koti` on the server.
- Access is limited in two layers: share permissions (over the network) and NTFS permissions (folders and files). The effective permission of a user is the more restrictive of the two.
- **Share permissions:** in the department shares only the department group (Change) and Administrators. In `Yhteinen`, Authenticated Users (Change) and Administrators. The group Everyone was removed from all shares.
- **NTFS:** inheritance from `C:\` was disabled and the Users group was removed, so only the groups that the share belongs to have access.

| Share | Who has access (NTFS) |
|---|---|
| Laskutus | Laskutus group (Read, write & execute) |
| Asiakaspalvelu | Asiakaspalvelu group (Read, write & execute) |
| Yhteinen | Laskutus and Asiakaspalvelu groups |
| Koti | Each user only to their own home folder |

![Shares on the server](images/11-net-share.png)

*The shares on the server (`net share`).*

![Share permissions of Laskutus](images/12-share-permissions-laskutus.png)

*Share permissions of `Laskutus`: only the Laskutus group and Administrators.*

![Share permissions of Yhteinen](images/13-share-permissions-yhteinen.png)

*Share permissions of `Yhteinen`: Authenticated Users and Administrators.*

#### Yhteinen: users can only edit their own files

In `Yhteinen` everyone can see all files and add new ones, but a user can only edit, rename or delete the files and folders that they created themselves. This needs three NTFS entries per group:

| Who | Permission | Applies to |
|---|---|---|
| Group | Read & execute | This folder, subfolders and files |
| Group | Create files / write data, Create folders / append data (shown as Special) | This folder and subfolders |
| CREATOR OWNER | Modify | Subfolders and files only |

The create permission is given to folders only, because the same permission means editing the contents when it applies to a file. CREATOR OWNER gives the creator of a file or folder the Modify permission to that item only.

In the department shares the group has Read, write & execute, so the members of the department can edit each other's files. Read, write & execute does not include delete, so only the creator can delete a file (through CREATOR OWNER).

![NTFS permissions of Yhteinen](images/14-ntfs-yhteinen.png)

*NTFS permissions of `Yhteinen`: both groups can read, create new items and edit only their own.*

### 2.8 Workstation and domain join

- Windows 11 got its IP address and DNS settings from DHCP.
- Joined the computer to `main.local` with `MAIN\Administrator` and restarted it.
- Signed in as a domain user. The home folder `Z:` was mapped automatically. The department share was mapped as `Y:` and `Yhteinen` as `X:`.

![Mapped drives on the client](images/15-client-mapped-drives.png)

*Matti Mallikas: home folder `Z:`, `Laskutus` on `Y:` and `Yhteinen` on `X:`.*

## 3. Testing

| Test | Expected result | Result |
|---|---|---|
| `nslookup dc.main.local` | `172.16.10.10` | OK |
| `nslookup 172.16.10.10` | `dc.main.local` | OK |
| The workstation gets an address | Address from 100-200, DNS `172.16.10.10` | OK |
| Joining the domain | The computer joins `main.local` | OK |
| Signing in with a domain account | Sign-in works | OK |
| Pekka opens `\\DC\Asiakaspalvelu` | The folder opens | OK |
| Pekka opens `\\DC\Laskutus` | Access denied | OK |
| `\\DC\Yhteinen` | Opens for both groups | OK |
| Home folder `Z:` | Visible, creating a file works | OK |
| Lari signs in to DC (Protected Users) | Sign-in works | OK |
| Pekka signs in to DC | Sign-in denied | OK |
| A user creates and edits their own file in `Yhteinen` | Works | OK |
| A user tries to save over someone else's file in `Yhteinen` | Access denied, the file can only be opened | OK |

![Access denied to the Laskutus share](images/16-access-denied.png)

*Pekka Peitsi (Asiakaspalvelu) tries to open `\\DC\Laskutus`: access denied.*

## Lessons learned

- The forward lookup zone is created automatically with AD, because AD needs it. The reverse lookup zone is optional and created by hand. Records that existed before the zone (the DC itself) need a PTR record by hand or with `ipconfig /registerdns`.
- The domain controller uses only itself as its DNS server. External names go through the DNS forwarders, not through an alternate DNS server on the network adapter.
- A domain controller should not use a VMware DHCP service on the same network. Only one DHCP server should hand out addresses.
- Share permissions and NTFS permissions work together, and the more restrictive one wins. Limiting both is defense in depth.
- "Users can only edit their own files" is not a ready-made NTFS permission. It is built from Read & execute, create permissions for folders only, and CREATOR OWNER.
- Ordinary users cannot sign in to a domain controller by default. The administrator account should be separate from the account used for daily work.

## Note

I built and tested the environment myself. I used Claude to speed up and clarify the documentation.
