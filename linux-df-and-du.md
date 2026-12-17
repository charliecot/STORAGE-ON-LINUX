# Linux Disk Space Investigation: df and du

A practical reference for Ubuntu, Debian, RHEL, AlmaLinux, Rocky Linux and other distributions using GNU coreutils.

## 1. The fundamental difference

- `df` (disk free): reports capacity, used space and available space of a filesystem.
- `du` (disk usage): estimates storage consumed by files and directories by walking the directory tree.
- `lsblk`: identifies block devices, partitions and their relationships.
- `findmnt`: identifies mounted filesystems and mount options.

Think of a filesystem as a warehouse: `df` measures how full the warehouse is; `du` measures how much space its individual contents occupy.

```bash
df -h /home       # Capacity of the filesystem containing /home
du -sh /home      # Storage occupied by the /home directory tree
```

If `/home` is on the root filesystem, `df -h /home` reports the root filesystem, not the size of the home directory. Neither command partitions or formats disks.

## 2. df: syntax and output

```bash
df [OPTIONS] [PATH...]
df -h
```

Illustrative output (not from your computer):

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2       100G   70G   30G  70% /
/dev/sdb1       500G  200G  300G  40% /data
/dev/sdc1        32G   12G   20G  38% /mnt/usb
```

| Column | Meaning |
|---|---|
| Filesystem | Source of the mounted filesystem |
| Size | Total filesystem capacity |
| Used | Allocated/used filesystem space |
| Avail | Space available to ordinary users |
| Use% | Percentage used, calculated against used plus available space and rounded up |
| Mounted on | Directory where the filesystem is attached |

Size may not equal Used + Avail due to reserved blocks and rounding. `df` reports filesystem capacity, not raw physical disk size. Unmounted filesystems are not normally reported.

## 3. df options

The following table covers the options listed by GNU `df --help` in the reference environment. Older releases or BusyBox may differ.

| Option | Meaning | Example |
|---|---|---|
| `-a`, `--all` | Include pseudo, duplicate and inaccessible filesystems | `df -ah` |
| `-B SIZE`, `--block-size=SIZE` | Scale displayed values to specified units | `df -BG` |
| `-h`, `--human-readable` | Readable binary-scaled sizes (powers of 1024) | `df -h` |
| `-H`, `--si` | Decimal-scaled sizes (powers of 1000) | `df -H` |
| `-i`, `--inodes` | Show inode usage rather than block usage | `df -ih` |
| `-k` | Use 1024-byte units | `df -k` |
| `-l`, `--local` | Limit to local filesystems | `df -lh` |
| `--no-sync` | Do not explicitly sync before gathering statistics (default) | `df --no-sync -h` |
| `--output[=FIELD_LIST]` | Select columns, or all columns if omitted | `df -h --output=source,size,used,avail,pcent,target` |
| `-P`, `--portability` | POSIX output format | `df -P` |
| `--sync` | Request sync before collecting statistics; may be slower | `df --sync -h` |
| `--total` | Include grand total and omit insignificant entries | `df -h --total` |
| `-t TYPE`, `--type=TYPE` | Include filesystems of specified type | `df -ht ext4` |
| `-T`, `--print-type` | Show filesystem type | `df -Th` |
| `-x TYPE`, `--exclude-type=TYPE` | Exclude filesystems of specified type | `df -h -x tmpfs` |
| `-v` | Accepted but ignored by GNU df | `df -v` |
| `--help` | Display supported options | `df --help` |
| `--version` | Display version | `df --version` |

### Custom output columns

Available fields: `source`, `fstype`, `itotal`, `iused`, `iavail`, `ipcent`, `size`, `used`, `avail`, `pcent`, `file`, `target`.

```bash
df -h --output=source,fstype,size,used,avail,pcent,target
df --output=source,itotal,iused,iavail,ipcent,target
```

Do not combine `--output` with `-P`, `-T` or `-i`; select the equivalent columns instead.

### Common practical examples

```bash
df -Th                      # Filesystem type and capacity
df -h /                     # Root filesystem
df -h /var/log              # Filesystem containing logs
df -h /mnt/usb              # Filesystem containing USB mount directory
df -h -x tmpfs -x devtmpfs  # Hide common memory-backed filesystems
df -h -t ext4 -t xfs        # Show ext4 and XFS
df -ih                      # Inode exhaustion investigation
```

Before interpreting `df -h /mnt/usb`, confirm that the USB is actually mounted using `findmnt --mountpoint /mnt/usb`. Otherwise df may report your root filesystem instead.

## 4. du: syntax and output

```bash
du [OPTIONS] [PATH...]
du -sh /home
```

Illustrative output:

```text
35G     /home
```

Without an argument, `du` examines the current directory. By default, it reports allocated disk usage, not merely the sum of logical file lengths. It normally counts hard-linked files only once per invocation and does not follow symbolic links.

```bash
sudo du -h --max-depth=1 /var
```

```text
12G     /var/lib
5G      /var/log
2G      /var/cache
1G      /var/tmp
20G     /var
```

The parent total includes its descendants. Do not add the parent total again to its child totals.

## 5. du options

| Option | Meaning | Example |
|---|---|---|
| `-0`, `--null` | Terminate output records with NUL for safe scripting | `du -a0 .` |
| `-a`, `--all` | Show individual files as well as directories | `du -ah .` |
| `--apparent-size` | Show logical file sizes rather than allocated space | `du -sh --apparent-size .` |
| `-B SIZE`, `--block-size=SIZE` | Scale displayed sizes | `du -BG -s /home` |
| `-b`, `--bytes` | Apparent size in bytes | `du -sb file.txt` |
| `-c`, `--total` | Show grand total of arguments | `du -sch /home /opt` |
| `-D`, `--dereference-args` | Follow only symlinks supplied as command-line arguments | `du -shD /path/to/link` |
| `-H` | Same as `-D` (unlike df -H) | `du -shH /path/to/link` |
| `-d N`, `--max-depth=N` | Limit printed directory depth, not traversal | `du -h -d 1 /var` |
| `--files0-from=F` | Read NUL-separated path names from F; `-` means stdin | `find . -type f -print0 | du -ch --files0-from=-` |
| `-h`, `--human-readable` | Readable binary-scaled sizes | `du -h .` |
| `--inodes` | Report inode usage instead of block usage | `du --inodes -d 1 .` |
| `-k` | Use KiB units | `du -sk .` |
| `-L`, `--dereference` | Follow all symbolic links; may traverse unexpected locations | `du -shL .` |
| `-l`, `--count-links` | Count each hard link separately | `du -shl .` |
| `-m` | Use MiB units | `du -sm .` |
| `-P`, `--no-dereference` | Do not follow symbolic links (default) | `du -shP .` |
| `-S`, `--separate-dirs` | Exclude subdirectory sizes from parent directory totals | `du -hS .` |
| `--si` | Use decimal powers of 1000 | `du -s --si .` |
| `-s`, `--summarize` | Show one total per argument | `du -sh /home` |
| `-t SIZE`, `--threshold=SIZE` | Positive: hide entries smaller than SIZE; negative: hide entries larger than absolute SIZE | `du -ah -t 100M .` |
| `--time` | Show latest modification time within each directory tree | `du -h --time .` |
| `--time=WORD` | Select time type: atime/access/use or ctime/status | `du -h --time=ctime .` |
| `--time-style=STYLE` | Format displayed times: full-iso, long-iso, iso or +FORMAT | `du -h --time --time-style=long-iso .` |
| `-X FILE`, `--exclude-from=FILE` | Exclude paths matching patterns stored in a file | `du -sh -X exclusions.txt .` |
| `--exclude=PATTERN` | Exclude matching paths | `du -sh --exclude='*.log' .` |
| `-x`, `--one-file-system` | Skip directories on other filesystems | `du -xh -d 1 /` |
| `--help` | Display supported options | `du --help` |
| `--version` | Display version | `du --version` |

### Understanding depth

```bash
du -h -d 0 /var  # Only /var total; equivalent to -s
du -h -d 1 /var  # /var and immediate subdirectories
du -h -d 2 /var  # Two levels of subdirectories
```

`du` still examines deeper contents to calculate totals. `du -sh *` excludes hidden names because the shell glob excludes them; `du -sh .` includes hidden contents.

### Sort results and locate large items

```bash
sudo du -xh -d 1 / | sort -hr
sudo du -xh -d 1 /var | sort -hr
sudo du -ahx /var | sort -hr | head -n 10
```

`sort -h` understands human-readable sizes; `-r` reverses sorting. The last example includes directory totals, not just individual files. For logical file sizes (GNU find):

```bash
sudo find /var -xdev -type f -printf '%s\t%p\n' | sort -nr | head -n 10
```

These commands may take time on large filesystems and ordinary newline-delimited output may be ambiguous for unusual filenames.

## 6. Units and similar-looking options

| Unit | Meaning |
|---|---|
| KiB / K | 1024 bytes |
| MiB / M | 1024² bytes |
| GiB / G | 1024³ bytes |
| KB | 1000 bytes |
| MB | 1000² bytes |
| GB | 1000³ bytes |

GNU tools commonly print K/M/G with `-h` even though they use binary scaling. `-B 1` displays allocated usage in bytes; `du -b` displays apparent bytes instead. Default units are normally 1024 bytes, subject to environment settings (DF_BLOCK_SIZE, DU_BLOCK_SIZE, BLOCK_SIZE, BLOCKSIZE and POSIXLY_CORRECT).

| Option | df | du |
|---|---|---|
| `-h` | Human-readable | Human-readable |
| `-H` | Decimal units | Follow command-line symlinks |
| `-a` | Include normally omitted filesystems | Include files |
| `-l` | Local filesystems | Count hard links repeatedly |
| `-x` | Exclude a filesystem type (requires argument) | Stay on one filesystem |
| `-P` | POSIX output | Do not follow symlinks |
| `-t` | Include filesystem type | Size threshold |

## 7. Troubleshooting a full Linux server

1. Find the affected filesystem: `df -Th`.
2. Check its mount point: `findmnt /` (replace `/` with the affected mount point).
3. Find the biggest directories on that filesystem: `sudo du -xh -d 1 / | sort -hr`.
4. Investigate the largest directory: `sudo du -xh -d 1 /var | sort -hr`.
5. Investigate application storage: `sudo du -xh -d 1 /var/lib | sort -hr`.
6. If Docker is responsible, inspect it with `docker system df -v`; for journald, use `journalctl --disk-usage`.
7. Decide what can be safely archived or removed using application-supported procedures. Do not blindly delete database files, Docker data or system directories.
8. Recheck with `df -h` and `du`.

## 8. Why df and du may disagree

- Deleted but open files: df still counts their occupied blocks; du cannot see the deleted directory entries. Investigate with `sudo lsof +L1` (requires lsof).
- Filesystem metadata, journals and reserved blocks: accounted for differently from file contents.
- Permissions: du may not be able to traverse protected directories. Use sudo when authorized and check errors.
- Nested mounts: du may include another filesystem unless `-x` is used. Mounts can also hide underlying files.
- Sparse files: logical length can exceed allocated storage.
- Hard links, reflinks, compression and snapshots: shared or retained blocks complicate accounting; du is not necessarily the physical space freed by deleting a file.
- Concurrent writes: measurements are not necessarily from the same instant.

### Safe sparse-file experiment

```bash
lab=$(mktemp -d)
truncate -s 100M "$lab/sparse.img"
ls -lh "$lab/sparse.img"
du -h "$lab/sparse.img"
du -h --apparent-size "$lab/sparse.img"
rm -- "$lab/sparse.img"
rmdir -- "$lab"
```

The apparent size is 100 MiB, while allocated space may be zero or much smaller on a filesystem supporting sparse files.

## 9. Inodes: free space but cannot create files

An inode stores filesystem object metadata on traditional Unix filesystems. A filesystem can run out of inodes even when data space remains available.

```bash
df -ih
sudo du --inodes -x -d 1 / | sort -nr
```

Investigate directories containing very many small files. Inode allocation differs by filesystem; some allocate inodes dynamically. Do not delete files without understanding their purpose.

## 10. Practical exercise: USB and external storage

This exercise assumes the drive already has a readable filesystem. Do not partition or format it just to check its usage.

```bash
lsblk -o NAME,SIZE,MODEL,TRAN,FSTYPE,MOUNTPOINTS
# Identify the correct device, e.g. /dev/sdb1 (example only).
# If already mounted, use its existing mount point instead.
sudo mkdir -p /mnt/usb
sudo mount /dev/sdb1 /mnt/usb
findmnt --mountpoint /mnt/usb
df -Th /mnt/usb
sudo du -shx /mnt/usb
sudo du -xh -d 1 /mnt/usb | sort -hr
cd /mnt/usb
ls -lah
# Leave the mount before unmounting.
cd ~
sudo umount /mnt/usb
```

Only proceed after confirming the real device and mount point. If unmounting reports a busy device, close files and shells using it and investigate with `sudo fuser -vm /mnt/usb`. Do not physically disconnect until unmounting succeeds. On desktop Linux the drive may already be mounted under `/media/$USER/` or `/run/media/$USER/`.

## 11. Quick reference

| Question | Command |
|---|---|
| What disks and partitions exist? | `lsblk -f` |
| What is mounted? | `findmnt` |
| How much filesystem space is available? | `df -Th` |
| How much space is available for this path? | `df -h /path` |
| How large is this directory? | `du -sh /path` |
| Which directories are consuming space? | `du -xh -d 1 /path` |
| Which directories are largest? | `du -xh -d 1 /path` piped to `sort -hr` |
| Are inodes exhausted? | `df -ih` |
| Are deleted files still open? | `sudo lsof +L1` |

Remember: **df = how full is the filesystem? du = what is taking up the space?**

## 12. Documentation and compatibility

```bash
man df
man du
info '(coreutils) df invocation'
info '(coreutils) du invocation'
df --help
du --help
```

Official GNU documentation:

- https://www.gnu.org/software/coreutils/manual/html_node/df-invocation.html
- https://www.gnu.org/software/coreutils/manual/html_node/du-invocation.html

The option tables were checked against the GNU coreutils help output in the reference environment. Examples are illustrative and have not been executed on your own machine. Check your installed version for differences.
