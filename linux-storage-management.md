# Linux Storage Management: Beginner to System Administrator

A practical reference for Ubuntu, Debian, RHEL, AlmaLinux, Rocky Linux and similar distributions.

> **Safety:** All device names, UUIDs and sample outputs in this guide are examples. Identify your actual device before using any command that writes to a disk. Never partition or format your operating system disk or a drive containing important files. Reading commands such as `lsblk` are safe; `mkfs`, partition-table changes and `wipefs -a` can destroy data.

## 1. Storage fundamentals

Storage retains information after power is switched off. RAM normally holds temporary working data; an HDD or SSD provides persistent storage. A byte is eight bits. Disk manufacturers typically use decimal GB (1,000,000,000 bytes), while Linux tools often display binary GiB (1,073,741,824 bytes), sometimes abbreviated G. This explains why a 1 TB disk appears as approximately 931 GiB.

| Technology | Meaning and use |
|---|---|
| HDD | Magnetic rotating platters; inexpensive bulk storage and backups |
| SSD | Flash-based storage, no moving parts |
| SATA | Interface commonly used for HDDs and 2.5-inch SSDs |
| NVMe | Storage protocol commonly used by PCIe SSDs |
| M.2 | Physical form factor; can support SATA or NVMe depending on device and slot |
| USB flash drive | Portable flash storage |
| External HDD/SSD | Storage attached through USB or another external interface |
| NAS | Network-attached storage offering file access over a network |
| SAN | Storage network commonly providing block-level storage |

A sector is an addressable unit of disk storage; common logical sector sizes are 512 or 4096 bytes. A filesystem allocates storage in its own units (often 4 KiB blocks). These are related but not necessarily identical.

## 2. The Linux storage hierarchy

```text
Physical disk (1 TB)
  /dev/sdb                         block device
    GPT partition table
      /dev/sdb1 (200 GB)            partition
        ext4                       filesystem
          /data                    mount point
            project.txt            ordinary file
      /dev/sdb2 (remaining space)
        xfs
          /backup
            backup.tar
```

A disk is the storage device; a partition is a region of that device; a filesystem organizes files in that region; a mount point makes the filesystem accessible in the Linux directory tree. A filesystem may also occupy an entire disk without partitions or span multiple devices through LVM, RAID or other technologies.

## 3. Understanding /dev, /mnt, /media and related directories

| Path | Purpose |
|---|---|
| `/` | Root of the entire Linux directory hierarchy |
| `/dev` | Special files through which programs interact with devices |
| `/mnt` | Conventional location for temporary, administrator-managed mounts |
| `/media` | Conventional location for removable media mounts |
| `/run/media/$USER` | Common removable-media mount location on Fedora/RHEL-style desktops |
| `/media/$USER` | Common removable-media mount location on Ubuntu-style desktops |
| `/data`, `/backup`, `/srv/storage` | Possible administrator-selected permanent mount points |
| `/sys/block` | Kernel information about block devices |
| `/proc/self/mountinfo` | Mounts visible in the current process's mount namespace |
| `/etc/fstab` | Persistent filesystem configuration |
| `/etc/mtab` | Traditionally the mounted-filesystem table; often a link to a proc file |

`/dev/sdb1` is not a folder containing your files. It is a block device node. Mount its filesystem before browsing its files. `/mnt` and `/media` are ordinary directories; neither is automatically a separate disk just because it exists.

```bash
ls -ld /dev /mnt /media
ls -l /dev/sd*                 # if these devices exist
ls -l /dev/disk/by-uuid/
ls -l /dev/disk/by-id/
ls -l /dev/disk/by-partuuid/
ls -l /sys/block/
```

Device nodes starting with `b` in `ls -l` are block devices; `c` indicates character devices (e.g. `/dev/tty`). udev usually manages device naming and links. Do not change device-node permissions casually.

### Device names

| Example | Meaning |
|---|---|
| `/dev/sda`, `/dev/sdb` | SCSI-style disks, often SATA or USB |
| `/dev/sdb1`, `/dev/sdb2` | First and second partitions of sdb |
| `/dev/nvme0n1` | NVMe namespace |
| `/dev/nvme0n1p1` | First partition of that namespace |
| `/dev/vda` | VirtIO virtual disk |
| `/dev/mmcblk0p1` | First partition of MMC/SD device |
| `/dev/loop0` | File-backed block device |
| `/dev/sr0` | Optical drive |
| `/dev/mapper/...` | Device-mapper volume, such as LVM or encryption |

Disk letters can change. Prefer filesystem UUIDs for persistent mounts. `PARTUUID` identifies a partition, `UUID` identifies its filesystem, `LABEL` is a friendly filesystem name, and `PARTLABEL` names the partition. Reformatting generally changes the filesystem UUID. Cloned disks can have duplicate identifiers.

## 4. Partitions and partition tables

Partitioning divides a disk into regions. Formatting creates a filesystem inside a selected region. Mounting exposes the filesystem's contents. These are different operations.

| Feature | MBR (DOS) | GPT |
|---|---|---|
| Typical use | Legacy installations | Modern installations |
| Partition count | Four primary entries; extended partition can hold logical partitions | Commonly 128 entries |
| Typical size limit | About 2 TiB with 512-byte logical sectors | Far larger |
| Metadata | Main partition table | Primary and backup tables with checksums |
| Boot | Often BIOS | Often UEFI; not an absolute requirement |

UEFI installations normally use a FAT-formatted EFI System Partition. `/boot`, `/`, `/home`, `/var` and swap may be separate partitions or volumes. Separate partitions can isolate capacity and allow different mount restrictions, but require planning.

```bash
sudo fdisk -l
sudo parted -l
lsblk -o NAME,SIZE,TYPE,PTTYPE,PARTTYPE,PARTUUID
```

Unallocated disk space has no partition. Free filesystem space is unused space inside an existing filesystem. `df` cannot report unallocated disk space.

## 5. Filesystems and formatting

A filesystem defines file names, directory structure, metadata, allocation and access rules. Linux-native filesystems normally support Unix ownership, permissions and links. Journaling helps recover consistency after interruption; it is not a backup.

| Filesystem | Use |
|---|---|
| ext4 | General Linux storage, common on Ubuntu/Debian |
| XFS | Large filesystems and enterprise Linux, common on RHEL |
| Btrfs | Copy-on-write, snapshots and checksums |
| FAT32 (vfat) | Broad device compatibility; individual file limit just under 4 GiB |
| exFAT | USB/external storage shared between Linux, Windows and macOS |
| NTFS | Windows disks; Linux driver support depends on installation |
| ISO9660 | Optical media and ISO images |
| tmpfs | Volatile memory-backed filesystem, may use swap |
| NFS | Network filesystem |
| swap | Paging area, not a normal filesystem for files |

Inspect without modifying:

```bash
lsblk -f
sudo blkid
df -Th
```

Formatting examples (DESTRUCTIVE; choose only a confirmed expendable, unmounted partition):

```bash
# Alternatives, not a sequence:
sudo mkfs.ext4 -L DATA /dev/sdb1
sudo mkfs.xfs -L DATA /dev/sdb1
sudo mkfs.vfat -F 32 -n USB /dev/sdb1
sudo mkfs.exfat -n USB /dev/sdb1
```

Typical packages: `util-linux`, `parted`, `e2fsprogs`, `xfsprogs`, `dosfstools`, `exfatprogs`. Install missing packages with `sudo apt install PACKAGE` or `sudo dnf install PACKAGE`. Availability varies by release/repository. NTFS support may use the kernel ntfs3 driver or ntfs-3g.

## 6. lsblk: complete option reference

`lsblk` inventories block devices and their relationships using kernel and device metadata. It does not mount, format or partition disks.

```bash
lsblk
```

Illustrative result:

```text
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda      8:0    0 465.8G  0 disk
├─sda1   8:1    0   512M  0 part /boot/efi
└─sda2   8:2    0 465.3G  0 part /
sdb      8:16   1  28.9G  0 disk
└─sdb1   8:17   1  28.9G  0 part
```

`sda` is the system disk in this example; `sdb1` is an unmounted removable partition. A blank mount point does not imply the device is empty. `RM=0` does not rule out external USB storage.

| Column | Interpretation |
|---|---|
| NAME, KNAME, PATH | Display name, kernel name, full path |
| MAJ:MIN | Kernel device-number pair |
| RM, HOTPLUG | Removability and hotplug indicators |
| SIZE | Device capacity |
| RO | Device read-only flag, not necessarily mount read-only status |
| TYPE | disk, part, loop, lvm, crypt, raid, rom, etc. |
| FSTYPE, FSVER | Filesystem type and version |
| LABEL, UUID | Filesystem name and identifier |
| PTTYPE, PARTTYPE, PARTUUID, PARTLABEL | Partition metadata |
| MOUNTPOINT, MOUNTPOINTS | One mount location or all associated locations |
| FSAVAIL, FSUSE% | Available space and usage of mounted filesystem |
| MODEL, VENDOR, SERIAL, WWN | Hardware identity |
| TRAN | Transport such as usb, sata or nvme |
| ROTA | Rotational indicator: 1 rotational; 0 nonrotational as reported |
| LOG-SEC, PHY-SEC | Logical and physical sector sizes |
| PKNAME | Parent kernel device name |
| OWNER, GROUP, MODE | Device-node ownership and permissions |
| DISC-GRAN, DISC-MAX | Discard/TRIM capabilities |

### All documented switches in the consulted upstream manual

The upstream manual consulted is a development snapshot (util-linux 2.43-devel). Older Ubuntu and RHEL versions may not implement newer flags. Always check `lsblk --help`, `lsblk --version` and `man lsblk` locally. On some older versions `-O` and help can reveal columns even when `-H` is unavailable.

| Short | Long | Purpose / example |
|---|---|---|
| -A | --noempty | Omit empty devices |
| -a | --all | Include normally filtered devices |
| -b | --bytes | Numeric byte sizes |
| -H | --list-columns | Enumerate selectable fields |
| -D | --discard | TRIM/discard capabilities |
| -d | --nodeps | Suppress device dependencies |
| -E | --dedup COLUMN | Collapse duplicate tree entries, e.g. WWN |
| -e | --exclude LIST | Omit major numbers, e.g. `-e 7` |
| -f | --fs | Filesystem overview |
| — | --hyperlink[=WHEN] | Terminal path links |
| -I | --include LIST | Select major numbers |
| -i | --ascii | ASCII tree drawing |
| -J | --json | JSON output |
| -l | --list | Flat list |
| -M | --merge | Group complex dependency trees |
| -m | --perms | Device-node permission details |
| -N | --nvme | NVMe-only view |
| -v | --virtio | VirtIO-only view |
| -n | --noheadings | Suppress heading row |
| -o | --output LIST | Select columns |
| -O | --output-all | Show every column |
| -P | --pairs | Key/value records |
| -p | --paths | Full device paths |
| -Q | --filter EXPR | Experimental device filtering |
| — | --highlight EXPR | Experimental matching-row coloring |
| — | --ct NAME[:COLUMN[:FUNCTION]] | Experimental aggregate counter |
| — | --ct-filter EXPR | Restrict next counter |
| -r | --raw | Raw machine-oriented rows |
| -S | --scsi | SCSI inventory |
| -s | --inverse | Reverse dependency view |
| -T | --tree[=COLUMN] | Enforce tree display |
| -t | --topology | Device geometry and I/O details |
| -w | --width NUMBER | Limit display width |
| -x | --sort COLUMN | Sort rows |
| -y | --shell | Shell-compatible field names |
| -z | --zoned | Zoned-device characteristics |
| — | --sysroot DIRECTORY | Inspect alternate system root |
| — | --properties-by LIST | Choose metadata probing methods |
| — | --annotate[=WHEN] | Annotated headings on supported terminals |
| -h | --help | Local help |
| -V | --version | Installed version |

### Practical commands

```bash
lsblk -f
lsblk -p
lsblk -d -o NAME,TYPE,SIZE,MODEL,SERIAL,TRAN,ROTA
lsblk -o NAME,TYPE,SIZE,FSTYPE,LABEL,UUID,MOUNTPOINTS
lsblk -o +UUID,PARTUUID
lsblk /dev/sdb
lsblk -e 7                        # omit loop major number
lsblk -l -o NAME,SIZE,TYPE
lsblk -x SIZE
lsblk -b -o NAME,SIZE
lsblk -J -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
lsblk -P -o NAME,SIZE,TYPE
lsblk -m
lsblk -t
lsblk -D
lsblk -H                          # if supported
lsblk -Q 'TRAN == "usb"'          # newer releases; may omit partitions
lsblk --ct-filter 'TYPE == "disk"' --ct DiskCount
sudo udevadm settle               # wait for recent device events
lsblk
```

For scripts, choose columns explicitly rather than depending on defaults. Exit status 0 means success; 1 failure; 32 none of the specified devices found; 64 only some found (consult your local manual).

## 7. How mount works

Linux attaches a filesystem at a directory within its existing tree. The original contents of that directory become hidden until unmounting; they are not deleted. Use an empty directory to avoid confusion. A mount does not copy the files to the internal disk.

```text
Before: /dev/sdb1 -> filesystem not accessible through a mount point
After:  /dev/sdb1 -> /mnt/usb -> photos/ report.pdf
```

Syntax: `mount [options] source target`.

```bash
sudo mkdir -p /mnt/usb
sudo mount /dev/sdb1 /mnt/usb
findmnt --mountpoint /mnt/usb
lsblk -f
df -hT /mnt/usb
cd /mnt/usb
ls -lah
```

Only use this example after confirming sdb1 is the intended device and is not already mounted. Mount normally detects the filesystem. To specify it explicitly, use `sudo mount -t ext4 /dev/sdb1 /mnt/usb` if it really is ext4.

| Command/option | Meaning |
|---|---|
| `mount` | Show mounts (prefer findmnt for investigation) |
| `mount -t TYPE SOURCE TARGET` | Specify filesystem type |
| `mount -o OPTIONS SOURCE TARGET` | Set comma-separated mount options |
| `mount -r SOURCE TARGET` | Request read-only mount |
| `mount -w SOURCE TARGET` | Request read-write mount |
| `mount -U UUID TARGET` | Select filesystem by UUID |
| `mount -L LABEL TARGET` | Select filesystem by label |
| `mount -a` | Process eligible fstab entries |
| `mount TARGET` | Use matching fstab entry |
| `mount -o remount,ro TARGET` | Change an existing mount to read-only, if possible |
| `mount --bind SOURCE_DIR TARGET_DIR` | Make same directory accessible at another path |
| `mount -o loop,ro IMAGE TARGET` | Attach a filesystem image read-only |
| `mount -v` | Verbose operation |

Examples (independent; unmount between alternative mounts):

```bash
sudo mount -o ro,nodev,nosuid,noexec /dev/sdb1 /mnt/usb
sudo mount -U YOUR-ACTUAL-UUID /mnt/usb
```

A normal read-only mount can still cause journal replay on some filesystems. For forensic originals, use a validated hardware write blocker and verified forensic image workflow, not just `mount -o ro`.

## 8. How umount works and safe removal

Unmounting detaches the filesystem and normally flushes pending filesystem writes. It does not delete or format data. The correct spelling is `umount`.

```bash
cd ~
sync
sudo umount /mnt/usb
lsblk -f
```

You can also specify `sudo umount /dev/sdb1` when the device has a single unambiguous mount. Prefer the mount point.

| Option | Meaning |
|---|---|
| `-v` | Verbose |
| `-R` | Recursively unmount nested mounts; use carefully |
| `-a` | Unmount many eligible filesystems; not for everyday USB removal |
| `-l` | Lazy detach; references may still remain active |
| `-f` | Force, mainly useful for unreachable network mounts |

If the target is busy, close applications and terminals using it:

```bash
cd ~
sudo fuser -vm /mnt/usb
sudo lsof +f -- /mnt/usb      # if lsof is installed
sudo umount /mnt/usb
```

Do not unplug during writes, and do not treat lazy/forced unmount as safe eject. For USB drives, unmount every partition and use desktop Eject/Safely Remove, or `udisksctl power-off -b /dev/sdb` if supported, before disconnecting.

## 9. /etc/fstab: persistent storage configuration

The filesystem table defines mounts and swap areas for system tools. It is not an inventory of all attached hardware or currently mounted filesystems.

```bash
cat /etc/fstab
less /etc/fstab
findmnt --fstab
findmnt                          # actual mounts
```

Example (illustrative identifiers, not to paste over your real configuration):

```fstab
# source             target      type  options                   dump pass
UUID=ROOT-UUID       /           ext4  defaults                  0    1
UUID=EFI-UUID        /boot/efi   vfat  umask=0077                0    2
UUID=DATA-UUID       /data       ext4  defaults,nofail           0    2
UUID=XFS-UUID        /backup     xfs   defaults                  0    0
```

| Field | Meaning |
|---|---|
| 1 source | Device path, UUID, LABEL, PARTUUID, remote share or pseudo-filesystem |
| 2 target | Mount point; swap typically uses none |
| 3 type | ext4, xfs, vfat, exfat, nfs, tmpfs, swap, etc. |
| 4 options | Comma-separated settings, no intervening spaces |
| 5 dump | Legacy backup flag; usually 0 |
| 6 pass | Boot fsck order: 0 skip, 1 root first, 2 other applicable filesystems |

Whitespace separates fields; literal spaces within paths can be represented by `\040`. Lines beginning with # are comments. XFS usually uses pass 0.

### Mount options and security

| Option | Effect |
|---|---|
| defaults | Conventional default behavior; filesystem/kernel defaults also matter |
| rw / ro | Writable / read-only |
| auto / noauto | Include / exclude in ordinary automatic mounting |
| exec / noexec | Permit / prohibit direct execution from mount |
| suid / nosuid | Honor / ignore set-ID and file privilege capabilities |
| dev / nodev | Interpret / refuse device nodes |
| user / users / nouser | Ordinary user mounting; users permits other users to unmount; nouser restricts |
| nofail | Allow boot to proceed when optional storage is absent |
| relatime / noatime / strictatime | Access-time update policy |
| sync / async | Synchronous / normal buffered I/O behavior |
| _netdev | Treat as network-dependent mount |
| x-systemd.automount | systemd mounts on access |
| x-systemd.device-timeout=10s | Limit device wait on systemd-managed fstab mount |
| uid= / gid= / umask= / fmask= / dmask= | Ownership and mode mapping on supported filesystems such as FAT/exFAT |

`noexec` does not prevent all script execution through interpreters. `nosuid` does not remove ordinary execute permissions. Mount options supplement, rather than replace, Unix permissions and SELinux/AppArmor.

### Add a permanent data mount safely

Assume an existing ext4 filesystem on a confirmed data partition.

```bash
lsblk -f
sudo blkid /dev/sdb1
sudo mkdir -p /data
sudo cp -a /etc/fstab /etc/fstab.bak
sudo nano /etc/fstab
```

Append, replacing placeholder with actual UUID:

```fstab
UUID=YOUR-ACTUAL-UUID /data ext4 defaults,nofail 0 2
```

Validate and mount (on a systemd system):

```bash
sudo findmnt --verify --verbose
sudo systemctl daemon-reload
sudo mount /data
findmnt --mountpoint /data
df -hT /data
```

`sudo mount -av` tests all eligible entries but can affect unrelated mounts; use the targeted mount for a single change. Do not reboot with unresolved configuration errors. Restore the backup if necessary (`sudo cp -a /etc/fstab.bak /etc/fstab` and reload systemd). A required server data mount may be better without `nofail`: otherwise applications could accidentally write to the underlying system disk when the data disk is absent.

Optional USB entry for manual mounting rather than at every boot:

```fstab
UUID=YOUR-USB-UUID /mnt/usb exfat noauto,nofail,nodev,nosuid,noexec 0 0
```

Create the mount directory first. Use the actual filesystem type. Then `sudo mount /mnt/usb` and `sudo umount /mnt/usb`.

## 10. Permissions after mounting

A mounted ext4/XFS filesystem keeps its own on-disk ownership. For a NEW dedicated personal data filesystem, create a user-owned subdirectory after confirming the mount succeeded:

```bash
findmnt --mountpoint /data
# Continue only if the correct filesystem is mounted.
sudo mkdir -p /data/personal
sudo chown "$(id -u):$(id -g)" /data/personal
sudo chmod 750 /data/personal
```

Avoid recursive ownership changes on unknown existing disks. FAT/exFAT generally use mount-wide synthesized permissions. Example for private access on a confirmed exFAT USB:

```bash
sudo mount -t exfat -o "uid=$(id -u),gid=$(id -g),umask=077,nodev,nosuid,noexec" /dev/sdb1 /mnt/usb
```

With the example mask, directories/files are limited to the owner (exact modes depend on driver). For server access, configure groups, ACLs and SELinux contexts as appropriate rather than using `chmod 777`.

## 11. Practical lab A: use a flash drive with existing files (NO formatting)

This is the normal procedure for an already formatted flash drive.

1. Run `lsblk -o NAME,SIZE,TYPE,FSTYPE,TRAN,MODEL,MOUNTPOINTS` before plugging it in.
2. Plug it in, run `sudo udevadm settle`, then run the same lsblk command. Identify the newly appearing disk by capacity/model/transport.
3. Check `lsblk -f`. Suppose the drive is `/dev/sdb`, its exFAT partition `/dev/sdb1`.
4. If already mounted, use its listed mount point instead of mounting it again. For example, `cd "/media/$USER/USB"` or `cd "/run/media/$USER/USB"` if that exact path exists.
5. If not mounted, use the commands below.

```bash
sudo mkdir -p /mnt/usb
sudo mount -t exfat -o "uid=$(id -u),gid=$(id -g),umask=077,nodev,nosuid,noexec" /dev/sdb1 /mnt/usb
findmnt --mountpoint /mnt/usb
```

Stop if the mount fails. Do not copy to the mount point until the correct filesystem is mounted.

```bash
cd /mnt/usb
pwd
ls -lah
mkdir -p practice
echo 'Linux storage practice' > practice/hello.txt
cat practice/hello.txt
# Copy FROM flash to home:
cp practice/hello.txt ~/usb-hello.txt
# Copy TO flash:
cp ~/usb-hello.txt practice/copy.txt
# Inspect filesystem usage:
df -hT /mnt/usb
cd ~
sync
sudo umount /mnt/usb
lsblk -f
```

Unmount all partitions and safely eject before unplugging. To open it graphically on a desktop, use the file manager and select the drive or open the mounted path. Reconnect and mount again to access saved files.

An alternative desktop-friendly method when UDisks is available:

```bash
udisksctl mount -b /dev/sdb1
# Read the printed mount location and cd to it.
udisksctl unmount -b /dev/sdb1
udisksctl power-off -b /dev/sdb
```

## 12. Practical lab B: partition and format a blank flash drive (DESTRUCTIVE)

Only for a spare drive whose contents can be erased. Back up first. Device names below are placeholders for the confirmed target. A flash drive with a working filesystem does NOT need repartitioning simply to access files.

### Step 1: identify and inspect

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MODEL,SERIAL,TRAN,MOUNTPOINTS
sudo fdisk -l /dev/sdb
```

Confirm the whole disk by model and size and unmount ALL its mounted partitions using their actual mount points. Never proceed if any partition is your root, boot, home, active swap, LVM or another in-use system volume.

### Step 2: create GPT and one partition using fdisk

```bash
sudo fdisk /dev/sdb
```

Inside fdisk (interactive keys, not shell commands):

| Key | Action |
|---|---|
| m | Help |
| p | Inspect table |
| g | Prepare a new GPT table (replaces existing table when written) |
| n | New partition; accept defaults for number, start and end to use available space |
| t | Change partition type if necessary; for cross-platform exFAT choose Microsoft basic data from the displayed list |
| p | Review proposed result |
| q | Quit without saving pending changes if uncertain |
| w | Write changes and exit; destructive commit |

After writing:

```bash
sudo udevadm settle
lsblk /dev/sdb
```

Expect a new partition such as `/dev/sdb1`. If the kernel cannot reread the table, stop and resolve active usage before formatting.

### Step 3: create a filesystem

Choose ONE filesystem. For cross-platform USB use exFAT; for Linux-only use ext4. The example below uses exFAT.

```bash
sudo mkfs.exfat -n MYUSB /dev/sdb1
lsblk -f /dev/sdb
```

### Step 4: mount and use

```bash
sudo mkdir -p /mnt/usb
sudo mount -t exfat -o "uid=$(id -u),gid=$(id -g),umask=077" /dev/sdb1 /mnt/usb
findmnt --mountpoint /mnt/usb
# Only proceed once the mount is confirmed.
cd /mnt/usb
mkdir documents
echo 'My first partition' > documents/notes.txt
ls -R
cat documents/notes.txt
cd ~
sync
sudo umount /mnt/usb
```

### Alternative partitioning tool: parted

Use instead of fdisk, not afterward on the same prepared drive. These commands commit changes immediately, so be especially careful. Example for a blank Linux-only disk:

```bash
sudo parted /dev/sdb print
sudo parted /dev/sdb mklabel gpt
sudo parted /dev/sdb mkpart DATA ext4 1MiB 100%
sudo udevadm settle
lsblk /dev/sdb
```

The ext4 argument here is a partition-type hint, not filesystem creation. You would still need `mkfs.ext4` on the confirmed new partition.

## 13. Practical lab C: additional external HDD/SSD for a Linux server

If the disk already contains important data, skip partitioning/formatting and inspect its existing filesystem. For a NEW empty Linux-only disk, use the fdisk procedure above with a Linux filesystem partition type, then create ext4 on the confirmed new partition (`sudo mkfs.ext4 -L SERVERDATA /dev/sdb1`) or XFS if desired. Create `/srv/storage`, obtain the UUID using `blkid`, and add an fstab entry as in Section 9.

```fstab
UUID=ACTUAL-UUID /srv/storage ext4 defaults,nodev,nosuid 0 2
```

```bash
sudo mkdir -p /srv/storage
# After editing and verifying fstab:
sudo systemctl daemon-reload
sudo mount /srv/storage
findmnt --mountpoint /srv/storage
# Only after confirming the mount:
sudo mkdir -p /srv/storage/backup
sudo chown "$(id -u):$(id -g)" /srv/storage/backup
cp ~/usb-hello.txt /srv/storage/backup/   # if created in Lab A
ls -lah /srv/storage/backup
df -hT /srv/storage
```

For a drive intended to be unplugged frequently, use the manual USB workflow instead of a required boot mount. A permanently attached server disk can be mounted automatically with fstab. A second disk is useful for backups but is not a complete backup strategy; maintain another independent copy.

## 14. Practice safely without a spare disk: loop device lab

Use a disposable image file instead of physical hardware. This example creates a new temporary directory and 256 MiB sparse file; no physical disk is repartitioned. Commands require root privileges and loop device support.

```bash
lab=$(mktemp -d)
truncate -s 256M "$lab/disk.img"
loop=$(sudo losetup --find --show "$lab/disk.img")
echo "$loop"
lsblk "$loop"
# Confirm loop points to your new image before proceeding.
sudo losetup "$loop"
sudo mkfs.ext4 -L PRACTICE "$loop"
mkdir "$lab/mount"
sudo mount "$loop" "$lab/mount"
findmnt --mountpoint "$lab/mount"
# Continue only after verifying mount succeeded.
sudo touch "$lab/mount/example.txt"
ls -la "$lab/mount"
sudo umount "$lab/mount"
sudo losetup -d "$loop"
# After successful detach, remove only the lab files:
rm "$lab/disk.img"
rmdir "$lab/mount" "$lab"
```

This lab deliberately formats the entire virtual block device, demonstrating that partitions are optional. To practice partitioning an image, use a separate disposable image and attach it with `losetup --find --show --partscan`, then inspect resulting loop partition nodes before formatting.

## 15. Other storage concepts

- **LVM:** physical volumes (PV) supply space to volume groups (VG); logical volumes (LV) take space from the group. A filesystem is placed on the LV and mounted. Inspect with `pvs`, `vgs`, `lvs`. Growing a logical volume and growing its filesystem are distinct operations. Shrinking is filesystem-dependent; XFS does not support ordinary shrinking.
- **RAID:** combines drives for performance or redundancy. RAID 0 stripes without redundancy, RAID 1 mirrors, RAID 5 tolerates one drive failure, RAID 6 two, RAID 10 combines mirroring and striping. RAID is not backup. Inspect Linux software arrays with `cat /proc/mdstat` and `sudo mdadm --detail /dev/md0` when applicable.
- **LUKS:** block-device encryption, usually unlocked with cryptsetup, producing a `/dev/mapper/` device to mount or use with LVM. `/etc/crypttab` can describe persistent unlocking. Encryption protects confidentiality, not automatically file integrity or backups.
- **Swap:** disk-backed paging space. `swapon --show` and `free -h` inspect it. `mkswap` initializes a swap area and is destructive to existing data. Swap fstab example: `UUID=ACTUAL-SWAP-UUID none swap sw 0 0`.
- **tmpfs:** temporary filesystem backed by virtual memory; content disappears after reboot or unmount. Example fstab: `tmpfs /mnt/temp tmpfs size=256M,mode=1777,nodev,nosuid,noexec 0 0` (create directory first). Sticky bit restricts deletion of others' files. Size is a limit, not upfront RAM allocation.
- **Network mounts:** NFS and SMB/CIFS allow accessing remote files. Example NFS entry: `server:/export /mnt/share nfs _netdev,nofail 0 0` (requires server configuration and client packages). Avoid plaintext credentials in publicly readable fstab.
- **Containers:** bind mounts and named volumes provide persistence beyond container lifetimes. Kubernetes PVs/PVCs abstract persistent storage; local disks need deliberate node and backup planning.

## 16. Troubleshooting and useful commands

| Situation | Investigation and remedy |
|---|---|
| USB not detected | `lsusb`, `lsblk`, `sudo journalctl -k -n 50`; check cable/port/power |
| Wrong filesystem type / bad superblock | `lsblk -f`, `sudo blkid`, kernel logs; check driver and filesystem health; do not format to fix detection |
| Target does not exist | `sudo mkdir -p /mnt/usb` |
| Permission denied | `id`, `ls -ld MOUNTPOINT`, `findmnt`; verify ownership, mount flags and SELinux |
| Target busy | Leave directory, close applications, inspect `fuser` |
| Read-only filesystem | `findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS`; check kernel errors; do not blindly remount writable |
| Disk full | `df -hT`, `df -i`, `du -sh DIRECTORY`; check block and inode exhaustion |
| Files disappeared after mount | Underlying directory is hidden; unmount safely to inspect |
| Boot failure after fstab edit | Use rescue/emergency access, restore backup or correct faulty entry; verify before reboot |
| NTFS from Windows refuses write mount | Windows may have left it hibernated; fully shut down Windows and resolve filesystem state there |

```bash
findmnt --target /data            # filesystem containing path
findmnt --mountpoint /data        # exact mount point
mountpoint /data
sudo blkid
df -hT
df -i
du -sh /data
sudo fdisk -l
sudo parted -l
sudo wipefs /dev/sdb              # inspect signatures only; do NOT add -a
sudo smartctl -a /dev/sdb         # smartmontools, adapter support varies
sudo journalctl -k -n 50
```

Filesystem repair is filesystem-specific. Back up first; normally unmount before repair. For ext4, `e2fsck -n /dev/sdb1` requests a non-writing check of an unmounted filesystem. For XFS, `xfs_repair -n /dev/sdb1` is a no-modify diagnostic on an unmounted filesystem. Never run repair commands on the system root while it is actively mounted. If hardware failure is suspected, prioritize imaging/backups and avoid repeated repair attempts.

## 17. WSL versus native Linux

Under WSL, Windows drives are commonly exposed as `/mnt/c`, `/mnt/d`, etc. USB drives mounted in Windows may be accessible through DrvFs (for example `sudo mount -t drvfs E: /mnt/usb` after creating the target), subject to WSL configuration. WSL's virtual Linux disks are not the same as the host's physical disks. Ordinary USB passthrough and raw-disk attachment have separate restrictions; do not assume plugging in a USB drive creates `/dev/sdb` in WSL. Use a native Linux machine or a disposable VM/virtual disk for partitioning practice.

## 18. Quick decision guide

```text
Plug in storage
  -> lsblk / lsblk -f
  -> Is the correct filesystem already mounted?
       Yes: use its mount point.
       No: Does it contain a recognized filesystem?
            Yes: create mount directory, mount, verify, access files.
            No: Is it a verified blank/expendable disk?
                 No/uncertain: stop and investigate; preserve data.
                 Yes: partition if desired, format, mount, verify.
  -> Copy/read/write files
  -> Leave mount directory, close applications, unmount
  -> Safe eject before unplugging
```

For permanent storage: identify -> partition/format only when needed -> UUID -> mount point -> fstab -> validate -> mount -> verify -> configure permissions and backups.

## 19. References and further study

Local manuals are the authority for your installed version:

```bash
man lsblk
man mount
man umount
man fstab
man fdisk
man parted
man blkid
man findmnt
man mkfs
man losetup
```

Online references consulted for command options and directory conventions:

- util-linux lsblk manual: https://man7.org/linux/man-pages/man8/lsblk.8.html
- mount manual: https://man7.org/linux/man-pages/man8/mount.8.html
- umount manual: https://man7.org/linux/man-pages/man8/umount.8.html
- fstab manual: https://man7.org/linux/man-pages/man5/fstab.5.html
- Filesystem Hierarchy Standard: https://specifications.freedesktop.org/fhs/latest/

This is an instructional guide, not a report of commands executed on your machine. All lab results depend on your actual disk, installed utilities, permissions and Linux environment.
