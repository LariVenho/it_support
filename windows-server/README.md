# Windows Server

Windows Server 2022, Active Directory, Group Policy and IIS exercises, including the Windows 11 client side of the domain.

## Projects

- [AD users, home folders and shared drives](ad-users-and-shared-drives/README.md): organizational units, groups, users, shared folders and logon scripts.
- [Windows 11 workstation and domain join](windows-11-domain-join/README.md): installing a Windows 11 client, joining it to the domain and testing the mapped drives.
- [Domain password and account lockout policy](password-and-lockout-policy/README.md): password history, age, length and complexity, and account lockout settings in the Default Domain Policy.
- [Desktop wallpaper Group Policy](desktop-wallpaper-gpo/README.md): a GPO that sets a common wallpaper from a network share, tested on a domain client.
- [Installing Firefox on clients with Group Policy](firefox-software-deployment-gpo/README.md): assigning an MSI package to the computers in a dedicated OU and testing it on a domain client.
- [Removing power commands from the Start menu](start-menu-power-options-gpo/README.md): a GPO that removes the power commands from the Start menu of domain clients, with before and after screenshots.
- [Shared folder and drive mapping with Group Policy](shared-folder-drive-map-gpo/README.md): a shared folder with restricted permissions that is mapped as a network drive for domain users with a GPO.
- [Intranet on a Windows Server 2022 server](iis-intranet-server/README.md): installing IIS on a domain member server and publishing an intranet front page.
- [Backup and restore](backup-and-restore/README.md): a full server backup of a domain controller to a new disk and a System State restore in Directory Services Restore Mode after SYSVOL was damaged.
- [Blocking executable files on a file server](block-executable-files-fsrm/README.md): an active FSRM file screen that blocks .exe and .com files in a shared folder, tested from a domain workstation.
- [Preventing application installation with Group Policy](prohibit-user-installs-gpo/README.md): the Windows Installer policy Prohibit User Installs, enabled with Hide User Installs.
- [Blocking USB storage devices with Group Policy](block-usb-storage-gpo/README.md): denying all access to removable storage classes for domain users, while keyboards and mice keep working.
- [Blocking network traffic with a firewall rule in Group Policy](firewall-block-subnet-gpo/README.md): an outbound Windows Defender Firewall rule that blocks traffic to a subnet, tested on a Windows 11 client.
- [Creating a Group Policy report with PowerShell](gpo-report/README.md): exporting all GPOs of the domain to an HTML report with Get-GPOReport.
- [DNS reverse lookup zone and DHCP server](dhcp-and-reverse-lookup-zone/README.md): a reverse lookup zone, the DHCP server role and a scope that gives addresses to a Windows 11 client.
- [Remote Server Administration Tools on Windows 11](rsat-on-windows-11/README.md): installing RSAT (AD DS, File Services, Group Policy Management and Server Manager tools) on a workstation and resetting a domain user's password from it.
- [Second domain controller and replication](second-domain-controller/README.md): adding a second domain controller to the domain and testing replication by creating a user on it.
- [Software RAID 5 volume](raid5-volume/README.md): three dynamic disks combined into a RAID 5 volume with Disk Management.
- [Shared folder with group-based permissions](data-share-permissions/README.md): a shared Data folder on the RAID 5 drive where the groups Ylläpito, Hallinto and Opiskelijat have different NTFS permissions.
- [Windows Server 2022 Core and domain join](server-core-domain-join/README.md): a Server Core installation configured with sconfig, joined to the domain and tested from a Windows 11 client.
- [File server on Windows Server Core](file-server-on-server-core/README.md): installing the File Server role on Server Core with PowerShell, sharing a folder and testing that teachers can write and students can only read.
- [Active Directory environment: plan and implementation](ad-environment-plan-and-implementation/README.md): a domain `main.local` built from a change plan, with DNS (reverse zone, forwarders), DHCP with a reservation, department shares with two-layer permissions, a common share where users can only edit their own files, home folders and a separate administrator account in Protected Users.
- [Honey account: detecting sign-in attempts](honey-account-detection/README.md): a decoy account, auditing failed Kerberos and NTLM sign-ins on the domain controller, a custom view in Event Viewer and an alert when someone tries the account.
