# Disk imaging a Windows 11 virtual machine with Clonezilla

Documentation of a cloning exercise. The Windows 11 system partition of a virtual machine was copied into a disk image on a second virtual disk, using Clonezilla booted from its own partition.

| | |
|---|---|
| **Environment** | VMware virtual machine, Windows 11 (UEFI, NVMe disk) |
| **Task** | Try cloning: copy a disk to another disk or make an image of it with Clonezilla or other cloning software |
| **Tools** | Clonezilla live, Partclone 0.3.50 |
| **Performed by** | Lari Venho |
| **Result** | ✅ An image of the Windows 11 system partition was created on the second disk |

---

## Table of contents

1. [Objective](#objective)
2. [Disk layout](#disk-layout)
3. [Booting Clonezilla](#booting-clonezilla)
4. [Creating the image](#creating-the-image)
5. [Sysprep and domain computers](#sysprep-and-domain-computers)
6. [Good practice before cloning](#good-practice-before-cloning)

---

## Objective

Learn how a computer can be cloned: either a disk is copied to another disk or SSD, or an image of it is saved so that the same installation can be restored or deployed to other computers later.

## Disk layout

A second virtual disk of the same size was added to the Windows 11 virtual machine. It is used for two purposes: one partition holds Clonezilla and the other receives the image.

| Disk | Partition | Size | File system | Purpose |
|---|---|---|---|---|
| Disk 0 | EFI system partition | 200 MB | | Boot files of Windows |
| Disk 0 | (C:) | 63.07 GB | NTFS | Windows 11 system partition (the one that is cloned) |
| Disk 0 | Recovery partition | 735 MB | | Windows recovery |
| Disk 1 | Image (E:) | 61.64 GB | NTFS | Target of the image |
| Disk 1 | CLONEZILLA (F:) | 2.34 GB | FAT32 | Clonezilla live, used for booting |

![Disk Management and File Explorer showing Disk 0, Disk 1 with the Image (E:) and CLONEZILLA (F:) partitions and the image folder 2026-10-23-00-img on E:](images/01-disk-management-and-image-folder.png)

*Disk Management and File Explorer after the imaging. The image folder `2026-10-23-00-img` is on Image (E:), which has 50.0 GB free of 61.6 GB. The Clonezilla partition (F:) is FAT32.*

## Booting Clonezilla

Clonezilla runs from its own operating system, so the Windows installation that is being copied is not running during the cloning. Clonezilla was started from its own partition (CLONEZILLA F:) by changing the boot settings of the virtual machine, so the machine booted into Clonezilla instead of Windows.

## Creating the image

Clonezilla uses Partclone to read the partition. The status screen shows that the C: partition of the NVMe disk (`/dev/nvme0n1p3`) is read into an image.

| Item | Value |
|---|---|
| Partclone version | 0.3.50 |
| Source device | /dev/nvme0n1p3 |
| File system | NTFS |
| Device size | 67.7 GB (16,532,991 blocks) |
| Space in use | 15.6 GB |
| Free space | 52.1 GB |
| Block size | 4096 bytes |
| Rate | 7.13 GB/min |

Partclone first reads the file system's bitmap of used blocks and then copies only those, so the free 52.1 GB does not have to be copied. The screenshot was taken at the start of the process (1.52% done, about two minutes remaining).

![Partclone status screen: cloning /dev/nvme0n1p3 to an image, NTFS, 67.7 GB device, 15.6 GB in use, 7.13 GB/min](images/02-partclone-imaging-in-progress.png)

*Clonezilla (Partclone) creating the image of the C: partition.*

When the process finished, the image was in the folder `2026-10-23-00-img` on the Image (E:) partition, as shown in the first screenshot.

## Sysprep and domain computers

If a cloned computer is going to be joined to a domain network, its identifying information has to be changed first. Two computers made from the same image would otherwise have the same unique identifiers (such as the computer SID), which causes problems in Active Directory.

The Windows tool for this is Sysprep, located at `C:\Windows\System32\sysprep\sysprep.exe`. In the System Preparation Tool window:

- System Cleanup Action: **Enter System Out-of-Box Experience (OOBE)**
- **Generalize** is selected, which removes the computer-specific information
- Shutdown Options: **Shutdown** instead of Reboot, so that the machine is started manually when the image is created and does not boot into Windows before Clonezilla

Microsoft documentation: [Sysprep (Generalize) a Windows installation](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/sysprep--generalize--a-windows-installation).

On Windows 10, Sysprep fails if an Office 365 package or apps from the Microsoft Store have been installed. Those must be removed first from the startup accounts and from the Control Panel programs.

## Good practice before cloning

- Add a second disk to the computer, or a second partition if there is enough space (about 30 GB is enough for a small system).
- Take a snapshot of the virtual machine before cloning. If something goes wrong, the original state can be restored.
- Choose Shutdown instead of Reboot in the System Preparation Tool, so that the time of continuing to the image creation can be decided.
- When booting from another device, the boot menu key (F12) has to be pressed in time.
