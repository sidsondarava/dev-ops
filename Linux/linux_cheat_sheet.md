# Production Linux Command Reference & Cheat Sheet

A comprehensive, production-grade command-line reference designed for Systems Engineers, DevOps practitioners, Site Reliability Engineers (SREs), and Linux administrators. This document strictly conforms to GitHub Flavored Markdown (GFM) and CommonMark specifications to ensure predictable rendering across modern editors, IDE previews (such as VS Code), and documentation pipelines.

---

## Quick Navigation

1. [System Architecture & Hardware Diagnostics](#1-system-architecture--hardware-diagnostics)
2. [Storage Devices, Filesystems & Disks](#2-storage-devices-filesystems--disks)
3. [Process Management, Scheduling & Memory](#3-process-management-scheduling--memory)
4. [Networking, Sockets & Traffic Diagnostics](#4-networking-sockets--traffic-diagnostics)
5. [User, Group, Privilege & Access Control](#5-user-group-privilege--access-control)
6. [Directory Navigation, File Operations & Search](#6-directory-navigation-file-operations--search)
7. [Text Processing, Stream Editing & Filtering](#7-text-processing-stream-editing--filtering)
8. [Package Management Across Major Distributions](#8-package-management-across-major-distributions)
9. [Systemd Services, Units, Timers & Journal Logs](#9-systemd-services-units-timers--journal-logs)
10. [Performance Profiling, Tracing & Real-Time Troubleshooting](#10-performance-profiling-tracing--real-time-troubleshooting)

---

## 1. System Architecture & Hardware Diagnostics

### 1.1 Kernel & Architecture

| Command | Common Flags / Options | Functional Description | Production Example |
| :--- | :--- | :--- | :--- |
| `uname` | `-a`, `-r`, `-m`, `-v` | Displays kernel release, hardware architecture, hostname, and build date. | `uname -rm` |
| `hostnamectl` | `status`, `set-hostname [NAME]` | Queries or modifies the system hostname, chassis type, kernel, and OS deployment ID. | `hostnamectl status` |
| `uptime` | `-p`, `-s` | Displays elapsed time since boot, active interactive sessions, and load averages (1, 5, 15 min). | `uptime -p` |
| `timedatectl` | `status`, `set-timezone [TZ]` | Controls the system clock, time zone metadata, and Network Time Protocol (NTP/chrony) sync status. | `timedatectl set-timezone UTC` |
| `dmesg` | `-T`, `-l err,warn`, `-w` | Inspects and streams the kernel ring buffer, including driver panics, OOMs, and hardware events. | `dmesg -T -l err,crit` |

### 1.2 CPU, Memory & Bus Topology

| Command | Common Flags / Options | Functional Description | Production Example |
| :--- | :--- | :--- | :--- |
| `lscpu` | `-e`, `-J` | Gathers CPU architecture details, socket/core counts, virtualization extensions, caches, and vulnerabilities. | `lscpu -e=CPU,CORE,SOCKET,NODE,MAXMHZ` |
| `lspci` | `-tv`, `-nnk`, `-vmm` | Enumerates all devices attached to the PCI/PCIe bus with corresponding kernel driver bindings. | `lspci -nnk \| grep -A3 -i vga` |
| `lsusb` | `-tv`, `-v` | Enumerates USB controllers, hubs, interfaces, and connected peripheral devices in a tree hierarchy. | `lsusb -tv` |
| `dmidecode` | `-t bios`, `-t system`, `-t memory` | Reads and decodes Desktop Management Interface (DMI) / SMBIOS data directly from physical RAM. | `sudo dmidecode -t memory` |
| `sensors` | `-u`, `-f` | Reports hardware telemetry: core temperatures, voltages, fan RPMs, and thermal throttling status. | `sensors` |

---

## 2. Storage Devices, Filesystems & Disks

### 2.1 Block Device Enumeration & Space Allocation

| Command | Common Flags / Options | Functional Description | Production Example |
| :--- | :--- | :--- | :--- |
| `lsblk` | `-f`, `-m`, `-o [COLUMNS]` | Presents block storage layout (disks, partitions, LVM volumes) in an interactive or tabular tree. | `lsblk -o NAME,SIZE,FSTYPE,TYPE,MOUNTPOINT,UUID` |
| `df` | `-hT`, `-x tmpfs`, `-i` | Measures available, consumed, and total storage capacities and inode counts across mounted filesystems. | `df -hT -x tmpfs -x devtmpfs` |
| `du` | `-sh`, `-ah`, `--max-depth=1` | Computes storage consumption recursively per directory tree or individual file. | `du -h --max-depth=1 /var/log \| sort -hr` |
| `findmnt` | `-t ext4,xfs`, `-D`, `-a` | Evaluates mounted targets, mount parameters, and relationships defined in `/etc/fstab`. | `findmnt -D -t ext4,xfs` |
| `fdisk` | `-l`, `[DEVICE]` | Manipulates, creates, deletes, and displays Master Boot Record (MBR) and GUID Partition Tables (GPT). | `sudo fdisk -l /dev/nvme0n1` |

### 2.2 Formatting, Mounting & Filesystem Maintenance

```bash
# Create an ext4 filesystem with a custom volume label
sudo mkfs.ext4 -L "DATA_STORE" /dev/sdb1

# Create an XFS filesystem with specific sector/block parameters
sudo mkfs.xfs -f -L "FAST_STORE" /dev/nvme1n1p1

# Mount a storage volume with production resilience options (no atime updates)
sudo mount -o noatime,nodiratime /dev/sdb1 /mnt/data

# Mount all declarations present in /etc/fstab without rebooting
sudo mount -a

# Safely unmount a target or underlying device
sudo umount /mnt/data

# Check and repair an unmounted ext4 filesystem
sudo fsck.ext4 -fvy /dev/sdb1

# Query tuning parameters and superblock state of an ext4 filesystem
sudo tune2fs -l /dev/sdb1
```

---

## 3. Process Management, Scheduling & Memory

### 3.1 Process Inspection & Control

| Command | Common Flags / Options | Functional Description | Production Example |
| :--- | :--- | :--- | :--- |
| `ps` | `aux`, `-ef --forest`, `-eo` | Captures a snapshot of current processes, thread models, memory allocations, and execution states. | `ps -eo pid,ppid,user,%cpu,%mem,stat,comm --sort=-%cpu \| head -n 15` |
| `top` | `-b -n 1`, `-c`, `-p [PID]` | Real-time monitoring of CPU utilization, thread queues, swap state, and per-process memory footprints. | `top -c` |
| `free` | `-h`, `-w`, `-s [INTERVAL]` | Summarizes physical RAM and swap space: allocated, free, shared, buffer/cache, and available. | `free -h --wide` |
| `pgrep` | `-l`, `-u [USER]`, `-f` | Locates running process IDs matching regex patterns against process names or full command strings. | `pgrep -l -u root systemd` |
| `kill` | `-[SIGNAL]`, `-l` | Delivers POSIX inter-process communication signals to specified process IDs. | `kill -15 2841` |
| `pkill` | `-f`, `-signal`, `-u` | Broadcasts standard signals to all processes matching an identifier or executable expression. | `pkill -TERM -f "celery worker"` |

### 3.2 Standard POSIX Process Signals

| Signal Number | Signal Name | Behavior | Recommended Use Case |
| :--- | :--- | :--- | :--- |
| `1` | `SIGHUP` | Terminal disconnect or hangup request. | Triggers daemon configuration reload without shutting down workers. |
| `2` | `SIGINT` | Interactive keyboard interrupt (`Ctrl + C`). | Gracefully halts an active foreground shell process. |
| `9` | `SIGKILL` | Immediate kernel-level process termination. | Uncatchable override for frozen or uncooperative processes. |
| `15` | `SIGTERM` | Polite termination request. | Default clean shutdown mechanism: cleans up sockets, locks, and child processes. |
| `19` | `SIGSTOP` | Immediate process pause/suspend (uncatchable). | Halts execution state for debugger attachment without destroying context. |

---

## 4. Networking, Sockets & Traffic Diagnostics

### 4.1 Interface Configuration & Socket Monitoring

| Command | Common Flags / Options | Functional Description | Production Example |
| :--- | :--- | :--- | :--- |
| `ip` | `addr`, `link`, `route`, `-br` | Modern subsystem controlling IP addressing, routing tables, link state, and ARP caches. | `ip -br -c addr show` |
| `ss` | `-tulpn`, `-tan state established` | Socket statistics engine inspecting TCP, UDP, UNIX domain sockets, and linked process IDs. | `sudo ss -tulpn` |
| `ping` | `-c [COUNT]`, `-i [INTERVAL]` | Sends ICMP `ECHO_REQUEST` packets to assess network latency, drop rates, and reachability. | `ping -c 4 1.1.1.1` |
| `traceroute` | `-n`, `-T -p 443`, `-m 30` | Maps network layer hops along a packet path using UDP, ICMP, or TCP SYN probe packets. | `traceroute -n -T -p 443 8.8.8.8` |
| `mtr` | `-r`, `-c 100`, `--report-wide` | Combines `traceroute` and `ping` into continuous or batched link diagnostics. | `mtr -r -c 50 1.0.0.1` |

### 4.2 DNS, Remote Transfers & Deep Inspection

```bash
# Query DNS A records with short, script-friendly output
dig +short A example.com

# Trace complete DNS delegation path starting from root nameservers
dig +trace example.com

# Fetch HTTP headers and inspect TLS/SSL handshake metadata
curl -Iv https://example.com/api/v1/health

# Download file while preserving remote timestamp and honoring redirects
curl -fSL -O https://releases.ubuntu.com/jammy/ubuntu-22.04.4-live-server-amd64.iso

# Scan open TCP socket accessibility with a 2-second timeout
nc -zv -w 2 192.168.1.100 22 80 443

# Capture live network traffic matching TCP port 80/443 on interface eth0
sudo tcpdump -nn -i eth0 'tcp port 80 or tcp port 443' -c 100 -w /tmp/traffic.pcap
```

---

## 5. User, Group, Privilege & Access Control

### 5.1 Account Administration & Group Bindings

| Command | Common Flags / Options | Functional Description | Production Example |
| :--- | :--- | :--- | :--- |
| `useradd` | `-m`, `-s [SHELL]`, `-G [GROUPS]` | Creates local user accounts, mounts base home templates, and sets default login shells. | `sudo useradd -m -s /bin/bash -G sudo,docker devops` |
| `usermod` | `-aG [GROUPS]`, `-s`, `-L`, `-U` | Modifies existing user parameters; `-aG` appends supplementary groups safely. | `sudo usermod -aG wheel deployer` |
| `userdel` | `-r` | Purges existing user accounts; `-r` clears home directories and mail queues. | `sudo userdel -r obsolete_user` |
| `passwd` | `-l`, `-u`, `-S` | Updates user passwords, locks compromised entries, or queries credential status. | `sudo passwd -l compromised_user` |
| `groupadd` | `-g [GID]`, `-r` | Registers a new security/authorization group on the host. | `sudo groupadd -r dev-sec-ops` |

### 5.2 Traditional Modes (`chmod`, `chown`) & Extended ACLs (`setfacl`)

```bash
# Standard permissions reference:
# 4 = Read (r), 2 = Write (w), 1 = Execute (x)
# User (u), Group (g), Others (o)

# Apply 750 (User: rwx | Group: r-x | Others: ---)
chmod 750 /opt/secure_app/bin/start.sh

# Recursively reassign user ownership and group membership
chown -R www-data:www-data /var/www/html/

# Apply Special Permissions:
# SUID (4xxx): Runs binary with file owner's privileges
chmod 4755 /usr/local/bin/privileged_wrapper

# SGID (2xxx): Sub-files/directories inherit group ownership
chmod 2775 /srv/shared_team_directory

# Sticky Bit (1xxx): Only file owners can rename/remove items
chmod 1777 /tmp

# Extended Access Control Lists (ACLs)
# Grant read/write access to user "jane" on a specific target
setfacl -m u:jane:rw /var/log/audit.log

# Configure default directory ACLs inherited by newly created files
setfacl -d -m g:engineering:r-x /srv/source_repo

# Print all active access control lists applied to a path
getfacl -p /var/log/audit.log
```

---

## 6. Directory Navigation, File Operations & Search

### 6.1 Path Navigation & Core File Primitives

| Command | Common Flags / Options | Functional Description | Production Example |
| :--- | :--- | :--- | :--- |
| `pwd` | `-P`, `-L` | Outputs the current working directory; `-P` dereferences all symbolic links. | `pwd -P` |
| `ls` | `-la`, `-lh`, `--time-style=iso` | Lists directory contents with permissions, sizes, link counts, and timestamps. | `ls -lha --time-style=long-iso` |
| `mkdir` | `-p`, `-m [MODE]` | Creates directories; `-p` ensures missing parent paths are created without errors. | `mkdir -p -m 755 /data/deployments/releases` |
| `cp` | `-av`, `-u` | Copies files or trees; `-a` preserves attributes, timestamps, ownership, and symlinks. | `cp -av /etc/nginx/ /etc/nginx.bak/` |
| `mv` | `-i`, `-n`, `-u` | Moves or renames resources; `-n` avoids overwriting existing destinations. | `mv -n release_v1.tar.gz /opt/releases/` |
| `rm` | `-rf`, `-i` | Deletes file system objects; `-r` recurses, `-f` suppresses non-existent file warnings. | `rm -rf /tmp/scratch_cache/` |
| `stat` | `-c [FORMAT]`, `-f` | Displays raw inode metadata: access/modify/change times, block counts, and device IDs. | `stat /etc/shadow` |

### 6.2 Advanced Pattern Search with `find`

```bash
# Find all *.log files modified in the past 24 hours
find /var/log -type f -name "*.log" -mtime -1

# Locate regular files greater than 100MB and list their human-readable sizes
find /var/lib -type f -size +100M -exec ls -lh {} +

# Locate and delete temporary files older than 7 days
find /tmp -type f -name "*.tmp" -mtime +7 -delete

# Find directories with global write access (ignoring symlinks)
find /var/www -type d -perm -0002

# Search for broken (dangling) symbolic links across the file tree
find /usr/local/ -xtype l
```

---

## 7. Text Processing, Stream Editing & Filtering

### 7.1 Text Extraction & Slicing (`grep`, `sed`, `awk`)

| Command | Common Flags / Options | Functional Description | Production Example |
| :--- | :--- | :--- | :--- |
| `grep` | `-E`, `-i`, `-n`, `-v`, `-C [N]` | Filters input lines matching POSIX Extended Regular Expressions. | `grep -E 'ERROR\|WARN' /var/log/syslog` |
| `sed` | `-i`, `-e`, `-n`, `-r` | Non-interactive stream editor for search, replace, deletion, and line manipulation. | `sed -i 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/selinux/config` |
| `awk` | `-F [SEP]`, `-v [VAR]`, `NR, NF` | Pattern-directed text-processing language for structured table and field parsing. | `awk -F: '$3 >= 1000 {print $1, $3, $7}' /etc/passwd` |
| `cut` | `-d [DELIM]`, `-f [FIELDS]` | Isolates and extracts specific columns or byte/character ranges from input streams. | `cut -d: -f1,7 /etc/passwd` |
| `sort` | `-n`, `-r`, `-k [KEY]`, `-u` | Sorts lines numerically, reverse-chronologically, or based on specific columns. | `sort -t, -k3,3n -r metric_export.csv` |
| `uniq` | `-c`, `-d`, `-u` | Suppresses or enumerates duplicate sequential lines (often paired with `sort`). | `sort access.log \| uniq -c \| sort -nr` |

### 7.2 Practical Production One-Liners

```bash
# Count total unique IP addresses hitting a webserver access log
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -nr | head -n 20

# Strip out commented lines and empty blank lines from a configuration file
grep -Ev '^\s*(#|$)' /etc/vault/vault.hcl

# Replace a variable across multiple configuration files in-place
find /etc/systemd/ -name "*.conf" -exec sed -i 's/RestartSec=2s/RestartSec=5s/g' {} +

# Extract listen ports from ss and calculate state frequencies
ss -ant | awk 'NR>1 {print $1}' | sort | uniq -c | sort -rn
```

---

## 8. Package Management Across Major Distributions

### 8.1 Distribution Package Matrices

| Task | Debian / Ubuntu (`apt`) | RHEL / Alma / Rocky (`dnf`) | Arch Linux (`pacman`) |
| :--- | :--- | :--- | :--- |
| **Sync Index Cache** | `sudo apt update` | `sudo dnf check-update` | `sudo pacman -Sy` |
| **Upgrade System Packages** | `sudo apt upgrade -y` | `sudo dnf upgrade -y` | `sudo pacman -Syu` |
| **Install Named Package** | `sudo apt install -y [PKG]` | `sudo dnf install -y [PKG]` | `sudo pacman -S [PKG]` |
| **Remove Package & Deps** | `sudo apt purge -y [PKG]` | `sudo dnf remove -y [PKG]` | `sudo pacman -Rns [PKG]` |
| **Clean Package Cache** | `sudo apt autoremove && sudo apt clean` | `sudo dnf clean all` | `sudo pacman -Sc` |
| **Find Package Owning File** | `dpkg -S /usr/bin/curl` | `rpm -qf /usr/bin/curl` | `pacman -Qo /usr/bin/curl` |
| **List Installed Files** | `dpkg -L [PKG]` | `rpm -ql [PKG]` | `pacman -Ql [PKG]` |

---

## 9. Systemd Services, Units, Timers & Journal Logs

### 9.1 Unit Lifecycle & Inspection (`systemctl`)

| Command | Arguments / Flags | Functional Description | Production Example |
| :--- | :--- | :--- | :--- |
| `systemctl` | `start [UNIT]` | Starts an inactive service unit immediately. | `sudo systemctl start mongod` |
| `systemctl` | `stop [UNIT]` | Dispatches a graceful stop signal to an active system unit. | `sudo systemctl stop mongod` |
| `systemctl` | `restart [UNIT]` | Issues a stop followed by a start sequence. | `sudo systemctl restart mongod` |
| `systemctl` | `reload [UNIT]` | Prompts daemon to reread configurations without dropping client connections. | `sudo systemctl reload nginx` |
| `systemctl` | `enable --now [UNIT]` | Enables boot-time startup and activates the unit in one step. | `sudo systemctl enable --now redis` |
| `systemctl` | `status [UNIT]` | Shows run state, PID, memory consumption, cgroup path, and recent log traces. | `systemctl status postgresql` |
| `systemctl` | `failed`, `--type=service` | Filters and displays units that ended in an error state. | `systemctl --failed` |

### 9.2 Log Inspection with `journalctl`

```bash
# Stream all system logs in real time (equivalent to tail -f)
journalctl -f

# Filter messages emitted by a specific systemd unit
journalctl -u nginx.service --since "1 hour ago"

# View kernel logs only for the current boot session
journalctl -k -b 0

# Filter logs by priority: emerg(0), alert(1), crit(2), err(3)
journalctl -p err..crit --no-pager -n 50

# Output logs formatted in clean JSON for pipeline forwarding
journalctl -u docker.service -n 20 -o json-pretty
```

---

## 10. Performance Profiling, Tracing & Real-Time Troubleshooting

### 10.1 Key Troubleshooting Diagnostics

| Tool | Focus Area | Functional Description | Quick Diagnostic Syntax |
| :--- | :--- | :--- | :--- |
| `vmstat` | CPU, RAM, IO, Page Swaps | Reports virtual memory counters, thread run states, swapped blocks, and IO wait. | `vmstat -w 1 5` |
| `iostat` | Block Storage & I/O Boundness | Measures device saturation, disk queue sizes, read/write IOPS, and wait metrics (`r_await`, `w_await`). | `iostat -xz 1 5` |
| `pidstat` | Per-Process Resource Footprint | Breaks down CPU context switches, memory growth, and IO workload per PID. | `pidstat -urd -p ALL 2 3` |
| `sar` | Historical Activity Logs | Reads back system performance metrics tracked over past days via `sysstat`. | `sar -q -f /var/log/sysstat/sa01` |
| `lsof` | Open Descriptors & File Locks | Enumerates all open files, sockets, pipes, and devices used by active processes. | `sudo lsof -i :80 -sTCP:LISTEN` |
| `strace` | Syscall Tracing | Intercepts, logs, and profiles system calls and signals exchanged between a process and kernel. | `sudo strace -p 1042 -f -e trace=network,file` |

### 10.2 The 60-Second Linux Triage Checklist

```bash
# Step 1: Check system load, active users, and runtime duration
uptime

# Step 2: Check for hardware failures, kernel panics, or OOM events
dmesg -T | tail -n 25

# Step 3: Check memory pressure, available memory, and swap utilization
free -h

# Step 4: Check filesystem space exhaustion and inode depletion
df -hT -x tmpfs
df -i

# Step 5: Check CPU run-queues and systemic IO wait states
vmstat 1 5

# Step 6: Identify processes consuming the most CPU or Memory
ps -eo pid,ppid,user,%cpu,%mem,stat,comm --sort=-%cpu | head -n 10

# Step 7: Check disk write bottlenecks and storage subsystem latency
iostat -xz 1 3

# Step 8: Verify active listening ports and established client connections
sudo ss -tulpn
```
