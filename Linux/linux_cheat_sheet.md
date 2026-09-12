# **Comprehensive Linux Commands Cheat Sheet**

A categorized, quick-reference guide to essential Linux commands for developers, sysadmins, and power users.

## **Table of Contents**

> 1. [System Information & Hardware](#bookmark=id.u4r9f78intoy)  
> 2. [File Navigation & Directory Operations](#bookmark=id.qms4vcesy0m)  
> 3. [File Creation, Viewing & Editing](#bookmark=id.w6wh9p5lm2ya)  
> 4. [File Permissions & Ownership](#bookmark=id.lrapnw5d7vr)  
> 5. [Text Processing & Searching](#bookmark=id.3zqep3yvw6ty)  
> 6. [Process Management & System Monitoring](#bookmark=id.td7vbsmuo4r6)  
> 7. [User & Group Management](#bookmark=id.48510qkmci96)  
> 8. [Disk Usage & Storage Management](#bookmark=id.vodohn3ufq4b)  
> 9. [Networking & Connectivity](#bookmark=id.ncw6zv3aee7i)  
> 10. [Package Management (APT, DNF, Pacman)](#bookmark=id.o80pjy11qrua)  
> 11. [Archives & Compression](#bookmark=id.qounvu2nbsuo)  
> 12. [Systemd Services & Logs](#bookmark=id.e7aoaagd7t0i)  
> 13. [SSH, Remote Transfers & Security](#bookmark=id.pbrqwxqxc93)  
> 14. [Shell Shortcuts & Redirection](#bookmark=id.jw0z94j8jmdb)

## **1\. System Information & Hardware**

|

| **Command** | **Description** |

| uname \-a | Print all system information (kernel version, architecture) |

| uname \-r | Show current running kernel release |

| hostnamectl | View and modify system hostname and OS details |

| cat /etc/os-release | View detailed distribution release info |

| uptime | Show how long the system has been running \+ load averages |

| lscpu | Display detailed CPU architecture information |

| lsusb | List USB devices |

| lspci | List PCI devices |

| free \-h | Display total, used, and available RAM/swap in human-readable format |

| dmidecode | Show hardware information from the BIOS/DMI table (requires root) |

## **2\. File Navigation & Directory Operations**

| **Command** | **Description** |

| pwd | Print current working directory |

| cd /path/to/dir | Change directory to specified path |

| cd \~ or cd | Navigate to user home directory |

| cd .. | Move up one directory level |

| cd \- | Switch to the previous working directory |

| ls \-la | List all files including hidden (.), with permissions and sizes |

| ls \-lh | List files with human-readable file sizes (K, M, G) |

| tree \-L 2 | Display directory structure as a tree up to 2 levels deep |

| mkdir \-p dir1/dir2 | Create nested directory hierarchy without error if exists |

| rmdir dir\_name | Remove an empty directory |

| cp \-r src/ dest/ | Recursively copy directories and their contents |

| mv old\_name new\_name | Rename or move a file/folder |

| rm \-rf dir/ | **Danger:** Forcefully and recursively delete a directory and contents |

## **3\. File Creation, Viewing & Editing**

| **Command** | **Description** |

| touch file.txt | Create an empty file or update timestamp of existing file |

| cat file.txt | Concatenate and print entire file contents to stdout |

| tac file.txt | Print file contents in reverse order (bottom to top) |

| less file.txt | Page through a file interactively (press q to quit, / to search) |

| head \-n 20 file.txt | Output first 20 lines of a file |

| tail \-n 20 file.txt | Output last 20 lines of a file |

| tail \-f /var/log/syslog | Follow changes in real-time as file grows |

| stat file.txt | Display detailed file metadata (size, inodes, timestamps) |

| nano file.txt | Simple terminal-based text editor |

| vim file.txt | Advanced modal terminal text editor |

## **4\. File Permissions & Ownership**

### **Permission Representation**

> * r \= Read (4)  
> * w \= Write (2)  
> * x \= Execute (1)

| **Command** | **Description** |

| chmod 755 script.sh | Owner: rwx (7), Group: r-x (5), Others: r-x (5) |

| chmod 644 file.txt | Owner: rw- (6), Group: r-- (4), Others: r-- (4) |

| chmod \+x script.sh | Add executable permission to current user/group/others |

| chmod \-R 700 secret/ | Recursively set permissions on directory and contents |

| chown user:group file | Change user ownership and group ownership |

| chown \-R user:group dir/ | Recursively change ownership for folder and contents |

| chgrp developers file | Change only group ownership |

| umask | View or configure default file creation permission mask |

## **5\. Text Processing & Searching**

| **Command** | **Description** |

| grep "pattern" file.txt | Search for string/regex pattern in file |

| grep \-rnI "pattern" ./ | Search recursively (-r), show line numbers (-n), ignore binary (-I) |

| find . \-type f \-name "\*.log" | Find files ending in .log from current path |

| find . \-type f \-mtime \-7 | Find files modified within the last 7 days |

| find . \-type f \-size \+100M | Find files larger than 100 MB |

| find . \-name "\*.tmp" \-exec rm {} \\; | Find and execute removal on each match |

| awk '{print $1, $3}' file.txt | Print column 1 and 3 of whitespace-delimited text |

| sed \-i 's/old/new/g' file.txt | Search and replace all instances in-place |

| sort file.txt | Sort lines alphabetically |

| sort \-n file.txt | Sort lines numerically |

| uniq \-c | Count unique adjacent lines (usually piped from sort) |

| wc \-l file.txt | Count lines in a file (-w for words, \-c for bytes) |

| cut \-d',' \-f1,3 data.csv | Split by delimiter , and extract fields 1 and 3 |

## **6\. Process Management & System Monitoring**

| **Command** | **Description** |

| ps aux | Snapshot of all running processes |

| ps \-ef \--forest | Show process tree hierarchy |

| top | Interactive real-time process viewer |

| htop | Modern, interactive, color-coded process viewer (if installed) |

| pgrep process\_name | Find PID of a process by its name |

| kill \<PID\> | Send default SIGTERM (15) to terminate gracefully |

| kill \-9 \<PID\> | Send SIGKILL (9) to force kill process immediately |

| killall process\_name | Terminate all processes matching name |

| nohup ./script.sh & | Run script in background immune to terminal hangups |

| jobs \-l | List active background jobs for current shell |

| bg %1 / fg %1 | Resume job in background / bring job to foreground |

| nice \-n 10 ./task | Run command with modified scheduling priority |

## **7\. User & Group Management**

| **Command** | **Description** |

| whoami | Show active username |

| id | Show current user ID (UID), group ID (GID), and member groups |

| w or who | Show who is currently logged into the system |

| last | Show history of recent user logins |

| useradd \-m \-s /bin/bash john | Create user john with home directory and bash shell |

| passwd john | Change password for user john |

| userdel \-r john | Delete user john along with their home directory |

| usermod \-aG sudo,docker john | Append user john to supplementary groups |

| groupadd devops | Create a new group |

| su \- username | Switch user session and load their environment |

| sudo \-i | Open an interactive root shell |

## **8\. Disk Usage & Storage Management**

| **Command** | **Description** |

| df \-h | Show disk space usage for all mounted filesystems |

| df \-i | Show inode usage across filesystems |

| du \-sh \* | Display total size of each item in the current directory |

| du \-ah \--max-depth=1 /var | Summarize size of folders 1 level down |

| lsblk | List all block storage devices and partitions in tree format |

| fdisk \-l | List partition tables of attached disks (root required) |

| mount /dev/sdb1 /mnt/data | Mount partition to /mnt/data directory |

| umount /mnt/data | Unmount filesystem |

| blkid | Display UUIDs and filesystem types of block devices |

## **9\. Networking & Connectivity**

| **Command** | **Description** |

| ip addr show (or ip a) | Display all IP addresses and network interfaces |

| ip route show | Display kernel routing table |

| ping \-c 4 8.8.8.8 | Send 4 ICMP ECHO requests to target |

| ss \-tulnp | Show listening TCP/UDP ports with corresponding process IDs |

| netstat \-tulnp | Legacy command to show active listening ports and sockets |

| curl \-I https://example.com | Fetch only HTTP response headers |

| curl \-O https://example.com/file.zip | Download file with original remote filename |

| wget \-c https://example.com/file.iso | Download file with resume support (-c) |

| dig example.com \+short | Query DNS records for a domain |

| nslookup example.com | Simple DNS lookup query |

| traceroute example.com | Trace packet route hops to network host |

| nc \-zv 192.168.1.10 22 | Check if specific remote port is open |

## **10\. Package Management**

### **Debian / Ubuntu (apt)**

| **Command** | **Description** |

| sudo apt update | Refresh package index lists |

| sudo apt upgrade \-y | Upgrade all installed packages to latest versions |

| sudo apt install pkg\_name | Install a package |

| sudo apt remove pkg\_name | Remove package (leaves configuration files) |

| sudo apt purge pkg\_name | Remove package and delete configuration files |

| sudo apt autoremove | Remove orphaned packages no longer needed |

| apt search keyword | Search repositories for package |

### **RHEL / Fedora / AlmaLinux (dnf / yum)**

| **Command** | **Description** |

| sudo dnf check-update | Check for available package updates |

| sudo dnf upgrade \-y | Upgrade all packages |

| sudo dnf install pkg\_name | Install a package |

| sudo dnf remove pkg\_name | Remove a package |

| dnf search keyword | Search for packages |

### **Arch Linux (pacman)**

| **Command** | **Description** |

| sudo pacman \-Syu | Synchronize repositories and full system upgrade |

| sudo pacman \-S pkg\_name | Install a package |

| sudo pacman \-Rns pkg\_name | Remove package along with unneeded dependencies |

| pacman \-Ss keyword | Search for package in remote repositories |

## **11\. Archives & Compression**

| **Command** | **Description** |

| tar \-czvf archive.tar.gz /path/to/dir | Create gzip-compressed tarball (c=create, z=gzip) |

| tar \-xzvf archive.tar.gz | Extract gzip-compressed tarball (x=extract) |

| tar \-cjvf archive.tar.bz2 /path/dir | Create bzip2 compressed tarball |

| tar \-xjvf archive.tar.bz2 | Extract bzip2 compressed tarball |

| tar \-xvf archive.tar \-C /dest/ | Extract plain .tar archive to target path |

| zip \-r backup.zip folder/ | Create .zip archive recursively |

| unzip file.zip \-d /target/ | Extract .zip archive to directory |

| gzip file.txt | Compress file to file.txt.gz (removes original) |

| gunzip file.txt.gz | Decompress .gz file back to plain file |

## **12\. Systemd Services & Logs**

| **Command** | **Description** |

| systemctl start service\_name | Start a systemd service immediately |

| systemctl stop service\_name | Stop a running systemd service |

| systemctl restart service\_name | Restart a service |

| systemctl status service\_name | Check state and view recent logs of service |

| systemctl enable service\_name | Enable service to automatically launch at boot |

| systemctl disable service\_name | Prevent service from starting at boot |

| systemctl daemon-reload | Reload systemd manager configuration files |

| journalctl \-u service\_name \-f | Tail logs of a specific unit in real-time |

| journalctl \-xe | Show latest error logs with explanations |

| journalctl \-p err \-b | Show error-priority messages from current boot |

## **13\. SSH, Remote Transfers & Security**

| **Command** | **Description** |

| ssh user@remote\_host | Connect to remote machine via SSH |

| ssh \-i \~/.ssh/id\_ed25519 \-p 2222 user@host | Connect using specific private key and port |

| ssh-keygen \-t ed25519 \-C "email" | Generate a modern ED25519 SSH keypair |

| ssh-copy-id user@remote\_host | Copy local public key to remote authorized keys |

| scp file.txt user@host:/remote/dir/ | Copy local file to remote server via SSH |

| scp \-r user@host:/remote/dir/ ./local/ | Copy remote folder to local machine |

| rsync \-avzP src/ user@host:/dest/ | Efficient sync (a=archive, v=verbose, z=compress, P=progress) |

| ufw status | Check status of Uncomplicated Firewall (Ubuntu) |

| ufw allow 22/tcp | Allow incoming SSH traffic |

## **14\. Shell Shortcuts & Redirection**

### **Redirection & Piping**

> * \> : Overwrite stdout to a file (echo "hi" \> file.txt)  
> * \>\> : Append stdout to a file (echo "hi" \>\> file.txt)  
> * 2\> : Redirect stderr to a file (cmd 2\> error.log)  
> * &\> : Redirect both stdout and stderr to a file (cmd &\> output.log)  
> * | : Pipe stdout of one command into stdin of next (cat list.txt | grep "admin")  
> * xargs : Convert standard input into command-line arguments

### **Terminal Keyboard Shortcuts**

> * Ctrl \+ C : Terminate the current running foreground process  
> * Ctrl \+ Z : Suspend/pause foreground process (move to background state)  
> * Ctrl \+ R : Reverse search through command execution history  
> * Ctrl \+ L : Clear terminal screen (equivalent to clear)  
> * Ctrl \+ A : Move cursor to the beginning of the line  
> * Ctrl \+ E : Move cursor to the end of the line  
> * Ctrl \+ U : Cut/delete from cursor position to beginning of line  
> * Ctrl \+ K : Cut/delete from cursor position to end of line  
> * \!\! : Repeat the previous command (sudo \!\! runs last command as root)  
> * \!$ : Reference the last argument of the previous command