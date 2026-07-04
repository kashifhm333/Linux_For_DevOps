# 🐧 Linux Command Line Notes

A structured, categorized reference of Linux commands — covering system basics, users & permissions, compression, networking, text processing (AWK/SED/grep), storage & LVM. Compiled from hands-on DevOps learning.

---

## 📖 Table of Contents
1. [Ways to Use & Access Linux](#1-ways-to-use--access-linux)
2. [Bootloader](#2-bootloader)
3. [System Monitoring & Basic Commands](#3-system-monitoring--basic-commands)
4. [File & Directory Operations](#4-file--directory-operations)
5. [System Information Commands](#5-system-information-commands)
6. [Package Management (APT)](#6-package-management-apt)
7. [User & Group Management](#7-user--group-management)
8. [File Permissions & Ownership](#8-file-permissions--ownership)
9. [Compression & Archiving](#9-compression--archiving)
10. [Remote File Transfer (SCP & Rsync)](#10-remote-file-transfer-scp--rsync)
11. [Networking Commands](#11-networking-commands)
12. [Frequently Used Commands (curl, wget, nmap, watch)](#12-frequently-used-commands)
13. [AWK — Text Processing](#13-awk--text-processing)
14. [SED — Stream Editor](#14-sed--stream-editor)
15. [SED vs AWK](#15-sed-vs-awk)
16. [GREP — Pattern Search](#16-grep--pattern-search)
17. [Storage & LVM (Logical Volume Manager)](#17-storage--lvm-logical-volume-manager)
18. [Common Problems & Notes](#18-common-problems--notes)

---

## 1. Ways to Use & Access Linux

| Method | Description |
|---|---|
| **WSL** | Windows Subsystem for Linux — run Linux directly on Windows |
| **Docker** | Run Linux-based containers |
| **VM (Virtual Machine)** | Full Linux OS running on a hypervisor |
| **Cloud** | Linux servers hosted on cloud providers (AWS, Azure, GCP) |

### Ways to Connect to a Remote Server
| Method | Description |
|---|---|
| **SSH** | Secure Shell — encrypted terminal access (most common for Linux servers) |
| **RDP** | Remote Desktop Protocol — GUI-based remote access (commonly Windows) |
| **AnyDesk** | Third-party remote desktop software |

---

## 2. Bootloader

**GRUB** (GRand Unified Bootloader) is the standard bootloader used by most Linux distributions. It loads the kernel into memory at startup and can manage multi-boot setups (e.g., dual-booting Linux and Windows).

---

## 3. System Monitoring & Basic Commands

| Command | Description | Example |
|---|---|---|
| `top` | Shows all running processes and live CPU/memory usage | `top` |
| `df -h` | Shows disk space usage in human-readable format | `df -h` |
| `free -h` | Shows RAM/memory usage in human-readable format | `free -h` |
| `pwd` | Prints current working directory | `pwd` |
| `vmstat` | Reports virtual memory, processes, CPU statistics | `vmstat -a` |

---

## 4. File & Directory Operations

| Command | Description | Example |
|---|---|---|
| `ls -l` | Lists files in long format (permissions, owner, size, date) | `ls -l` |
| `ls -al` | Long format including hidden files | `ls -al` |
| `ls -ltr` | Long format, sorted by modified time (oldest first) | `ls -ltr` |
| `touch <file>` | Creates an empty file | `touch notes.txt` |
| `rm <file>` | Deletes a file | `rm notes.txt` |
| `rm -r <folder>` | Deletes a folder and its contents recursively | `rm -r DevOps/` |
| `rmdir <folder>` | Deletes an **empty** directory only | `rmdir emptyfolder` |
| `cat <file>` | Displays file content | `cat notes.txt` |
| `nano <file>` | Opens a simple terminal text editor | `nano notes.txt` (Save: `Ctrl+O`, Enter → Exit: `Ctrl+X`) |
| `echo` | Prints text to terminal or a file | `echo "Al Nassr" > see.txt` (overwrites file with output) |
| `head -n <num> <file>` | Shows the first N lines of a file | `head -n 3 app.log` |
| `tail -f <file>` | Continuously shows new lines appended to a file (live log tailing) | `tail -f app.log` (exit: `Ctrl+C`) |
| `less` / `more` | View file content page-by-page | `less app.log` |
| `cp` | Copies files | `cp file.txt backup.txt` |
| `cp -r <src> <dest>` | Copies folders recursively | `cp -r testing/ DevOps/` |
| `mv` | Moves or renames files | `mv DevOps/see.txt CLI/` |
| `wc` | Word/line/character count | `wc -l app.log` |
| `ln -s <source> <linkname>` | Creates a **soft (symbolic) link** — breaks if source is deleted | `ln -s /path/hi.txt mysoftlink` |
| `ln <source> <linkname>` | Creates a **hard link** — independent copy of the inode, survives source deletion | `ln /path/hi.txt myhardlink` |
| `cut -b <range> <file>` | Extracts specific byte/character range from each line | `cut -b 1-4 see.txt` |
| `tee` | Displays output on screen **and** writes it to a file simultaneously | `echo "Al Nassr" \| tee see.txt` |
| `sort` | Sorts lines in a file | `sort names.txt` |
| `diff <file1> <file2>` | Shows differences between two files | `diff see.txt hello.txt` |
| `Ctrl + R` | Reverse search through command history in terminal | — |

### Soft Link vs Hard Link
- **Soft link (`ln -s`)**: A pointer/shortcut to the original file. If the original is deleted, the link breaks.
- **Hard link (`ln`)**: Points directly to the same data on disk (inode). The file persists even if the original name is deleted, as long as one link remains.

### Text Editors
| Editor | Save & Exit | Quit without Saving |
|---|---|---|
| `vi <file>` | `:wq` | `:q!` |
| `vim <file>` | `:wq` | `:q!` |

---

## 5. System Information Commands

| Command | Description |
|---|---|
| `uname` | Shows which OS/platform/kernel you're using (`uname -a` for full info) |
| `uptime` | Shows how long the system has been running and how many users are logged in |
| `date` | Shows current system date and time |
| `who` | Shows which users are currently logged in |
| `whoami` | Shows only the current logged-in username |
| `which <command>` | Shows the file path from which a command is being executed (e.g., `which java`) |
| `id` | Shows user ID, group ID, and group memberships |
| `shutdown` / `sudo shutdown` | Shuts down the system |
| `reboot` / `sudo reboot` | Restarts the system |

---

## 6. Package Management (APT)

`apt` and `apt-get` are Debian/Ubuntu package managers used to install, update, and remove software.

| Command | Description |
|---|---|
| `sudo apt install docker.io` | Installs from local cache if already available |
| `sudo apt-get install docker.io` | Installs a package by fetching it from the internet |
| `sudo apt update` | Refreshes the local package index (fixes many "not found" errors before installing) |
| `sudo apt-get update` | Same as above, explicitly syncing from remote repositories |
| `sudo apt-get remove docker.io` | Uninstalls a package |

---

## 7. User & Group Management

| Command | Description | Example |
|---|---|---|
| `useradd <name>` | Adds a new user | `useradd kashif` |
| `useradd -m <name>` | Adds a user **with** a home directory | `useradd -m kashif` |
| `passwd <name>` | Sets/changes a user's password | `sudo passwd kashif` |
| `cat /etc/passwd` | Lists all system users | `cat /etc/passwd` |
| `su <name>` | Switches to another user | `su kashif` |
| `exit` | Exits the current user session, returning to the previous one | `exit` |
| `userdel <name>` | Deletes a user | `userdel kashif` |
| `groupadd <name>` | Creates a new group | `sudo groupadd devops` |
| `cat /etc/group` | Lists all groups | `cat /etc/group` |
| `gpasswd -a <user> <group>` | Adds a single user to a group | `sudo gpasswd -a kashif devops` |
| `gpasswd -M <users> <group>` | Adds **multiple** users to a group at once | `sudo gpasswd -M kashif,ronaldo,neymar tester` |
| `groupdel <name>` | Deletes a group (does **not** delete its users) | `sudo groupdel devops` |

---

## 8. File Permissions & Ownership

| Command | Description | Example |
|---|---|---|
| `chmod 777 <file>` | Changes file permissions (read/write/execute for owner/group/others) | `chmod 777 see.txt` |
| `cat .bashrc` | Views the user's shell configuration file | `cat .bashrc` |
| `umask` | Sets the default permission mask for newly created files | `umask 022` |
| `chown <user> <file>` | Changes the **owner** of a file | `sudo chown kashif see.txt` |
| `chgrp <group> <file>` | Changes the **group** of a file | `sudo chgrp kashif see.txt` |

> **Permission digits:** `chmod 777` = read(4)+write(2)+execute(1) = 7 for owner, group, and others respectively. Example: `chmod 755` gives full permission to owner, read+execute to group/others.

---

## 9. Compression & Archiving

| Command | Description | Example |
|---|---|---|
| `sudo apt install zip` | Installs the zip utility | — |
| `zip <archive>.zip <target>` | Compresses a file into a `.zip` | `zip car.zip ./devops` |
| `zip -r <archive>.zip <folder>` | Compresses a **folder** recursively | `zip -r car.zip ./devops` |
| `unzip <file>.zip` | Extracts a zip archive | `unzip car.zip` |
| `gzip <file>` | Compresses a file to `.gz` | `gzip app.log` |
| `gunzip <file>.gz` | Decompresses a `.gz` file | `gunzip app.log.gz` |
| `tar -cvzf <archive>.tar.gz <target>` | Creates a compressed tarball (`c`=create, `v`=verbose, `z`=gzip, `f`=filename) | `tar -cvzf backup.tar.gz ./devops` |
| `tar -xvzf <archive>.tar.gz` | Extracts a `.tar.gz` archive (`x`=extract) | `tar -xvzf backup.tar.gz` |

---

## 10. Remote File Transfer (SCP & Rsync)

### SCP (Secure Copy)
Copies files between local and remote machines over SSH.

**Local → VM:**
```bash
scp -i <path-to-private-key> <local-file-path> <username>@<vm-public-ip>:<remote-destination-path>

# Example
scp -i ~/.ssh/id_rsa ./ok.txt kashifhm333@4.213.0.18:/home/kashifhm333/see
```

**VM → Local:**
```bash
scp -i <path-to-private-key> -r <username>@<vm-public-ip>:<remote-path> <local-destination>

# Example
scp -i ~/.ssh/id_rsa -r kashifhm333@4.247.154.136:/home/kashifhm333/testing .
```

### Rsync
Efficiently syncs files/folders between systems, only transferring changed data — faster than `scp` for repeated syncs.
```bash
rsync -e "ssh -i ~/.ssh/id_rsa" -avz ./testing/ kashifhm333@20.204.144.240:/home/kashifhm333/server/testing
```
- `-a` = archive mode (preserves permissions, timestamps, symlinks)
- `-v` = verbose
- `-z` = compress data during transfer

### SSH Connection
```bash
ssh -i <path-to-private-key> <username>@<public-ip-address>
```

---

## 11. Networking Commands

| Command | Description | Example |
|---|---|---|
| `ping <host>` | Tests connectivity — checks if a server is sending/receiving data | `ping google.com` |
| `apt install net-tools` | Required to enable `netstat`, `ifconfig`, etc. | — |
| `netstat` | Shows detailed network connections and protocol stats | `netstat -tulnp` |
| `ifconfig` | Displays/configures Network Interface Cards (NICs) | `ifconfig` |
| `traceroute <host>` | Traces the full route packets take to a destination | `traceroute youtube.com` |
| `tracepath <host>` | Similar to traceroute, shows the path taken | `tracepath youtube.com` |
| `mtr <host>` | Combines `ping` + `tracepath` into one continuous live view | `mtr youtube.com` |
| `nslookup <domain>` | Checks if a domain resolves correctly (DNS lookup) | `nslookup youtube.com` |
| `telnet <host> <port>` | Tests connectivity to a specific port on a host | `telnet youtube.com 80` |
| `hostname` | Shows the system's hostname | `hostname` |
| `ip address show` | Shows IP address configuration | `ip a` |
| `iwconfig` | Shows wireless network interface details | `iwconfig` |
| `ss` | Modern replacement for `netstat`, shows socket statistics | `ss -tulnp` |
| `dig <domain>` | Shows DNS records / where a domain is hosted | `dig youtube.com` |
| `whois <domain>` | Shows domain registration info (registrar, hosting provider) | `whois youtube.com` |
| `arp` | Shows/finds MAC addresses on the local network | `arp -a` |
| `ifplugstatus` | Shows whether network interfaces are up/working | `ifplugstatus` |

**Typical request flow:** `User → ISP → DNS Resolution → Server` (each hop can be traced with `traceroute`/`mtr`).

---

## 12. Frequently Used Commands

| Command | Description | Example |
|---|---|---|
| `curl` | Makes HTTP requests / calls APIs | `curl -X GET https://dummy.restapiexample.com/api/v1/employees` |
| `curl ... \| jq` | Pipes JSON output through `jq` for readable/pretty formatting | `curl -X GET <api> \| jq` |
| `wget <url>` | Downloads files from the internet | `wget https://file-examples.com/.../file-sample_500kB.doc` |
| `watch <command>` | Re-runs a command repeatedly (default every 2s) | `watch top` |
| `watch -n <seconds> <command>` | Re-runs a command every N seconds | `watch -n 5 top` |
| `nmap -v <host>` | Scans a host for open ports | `nmap -v google.com` |
| `route` | Shows/manipulates the IP routing table | `route -n` |
| `iptables` | Configures Linux firewall rules | `sudo iptables -L` |

---

## 13. AWK — Text Processing

AWK is a powerful pattern-scanning and text-processing language, ideal for working with structured/columnar data (like logs).

| Command | Description |
|---|---|
| `awk '{print}' app.log` | Prints the entire log file |
| `awk '{print $1}' app.log` | Prints only the **first column** of each line |
| `awk '{print $1,$2}' app.log` | Prints the **first two columns** |
| `awk '/INFO/ {print $1,$2}' app.log` | Filters lines containing "INFO" and prints columns 1 & 2 |
| `awk '/INFO/ {print $1,$2}' app.log > only_info.log` | Same as above, but saves output to a file |
| `awk '/INFO/ {count++} END {print count}' app.log` | Counts how many lines contain "INFO" |
| `awk '/INFO/ {count++} END {print "the count of info is ", count}' app.log` | Same, with a custom label |
| `awk '$2>="8:30:00" && $2<="8:30:59" {print $2}' app.log` | Filters rows where column 2 (e.g., a timestamp) falls within a range |
| `awk 'NR>=2 && NR<=10 {print $2}' app.log` | Prints column 2 for lines 2 through 10 (`NR` = record/line number) |

---

## 14. SED — Stream Editor

SED is used for searching, replacing, and editing text streams line-by-line.

| Command | Description |
|---|---|
| `sed -n '10p' file.txt` | Prints only line 10 (`-n` suppresses default output, `p` prints matched lines) |
| `sed -n '1,10p' file.txt` | Prints lines 1 through 10 |
| `sed -n '/INFO/p' app.log` | Prints only lines containing "INFO" (same effect as `awk '/INFO/'`) |
| `sed -n -e 's/INFO/LOG/g;p' file.txt > upgrade.txt` | Substitutes "INFO" → "LOG" globally (`s` = substitute, `g` = global) and saves result |
| `sed -n -e '/INFO/=' app.log` | Prints the **line numbers** where "INFO" appears (`-e` = expression) |
| `sed -n -e '/INFO/=' -e '/INFO/p' app.log` | Prints both the line number and the matching line |
| `sed '1,10 s/INFO/LOG/g' app.log` | Replaces "INFO" with "LOG", but only within lines 1–10 |

---

## 15. SED vs AWK

| Feature | `sed` | `awk` |
|---|---|---|
| Full Form | Stream Editor | Named after creators: Aho, Weinberger, Kernighan |
| Main Purpose | Search and replace text | Process and analyze structured text/data |
| Works On | Text streams, line-by-line | Records (lines) and fields (columns) |
| Best For | Editing text | Data extraction, reporting, calculations |
| Variables | Limited | Powerful variable support |
| Arithmetic | Very limited | Built-in arithmetic operations |
| Columns/Fields | Not field-aware | Field-aware (`$1`, `$2`, etc.) |
| Complexity | Simpler | More powerful |

---

## 16. GREP — Pattern Search

| Command | Description |
|---|---|
| `grep INFO app.log` | Prints all lines containing "INFO" |
| `grep -i INFO app.log` | Case-insensitive search (`-i`) |
| `grep -i -c info app.log` | Counts matches, case-insensitive (`-c` = count) |
| `ps aux` | Lists all running processes |
| `ps aux \| grep ubuntu` | Filters processes belonging to/matching "ubuntu" |
| `ps aux \| grep ubuntu \| awk '{print $2}'` | Extracts just the PID (2nd column) of matching processes |

---

## 17. Storage & LVM (Logical Volume Manager)

### Basic Storage Commands
| Command | Description |
|---|---|
| `lsblk` | Lists all block storage devices |
| `df -h` | Shows disk usage, human-readable |
| `sudo su` | Switches to the root user |

### LVM (Logical Volume Manager) — allows flexible, resizable disk storage
```bash
# 1. Create Physical Volumes (PV) from raw disks
pvcreate /dev/xvdf /dev/xvdg /dev/xvdh
pvs               # list physical volumes
pvdisplay         # detailed info on physical volumes

# 2. Create a Volume Group (VG) from the physical volumes
vgcreate tws_group /dev/xvdf /dev/xvdg
vgs               # list volume groups
vgdisplay         # detailed info on volume groups

# 3. Create a Logical Volume (LV) inside the volume group
lvcreate -L 10G -n tws_lv tws_vg
lvs               # list logical volumes
```

### Mounting a Logical Volume
```bash
mkdir /mnt/tws_lv_mount               # create the mount point
mkfs.ext4 /dev/tws_vg/tws_lv          # format the logical volume
mount /dev/tws_vg/tws_lv /mnt/tws_lv_mount   # mount it
```

### Growing Storage Dynamically (LVM advantage)
```bash
# Add 5GB more to an existing 10GB logical volume
lvextend -L +5G /dev/tws_vg/tws_lv
```

### Mounting a Disk Directly (Without LVM)
```bash
mkdir /mnt/tws_disk_mount
mkfs -t ext4 /dev/xvdh
mount /dev/xvdh /mnt/tws_disk_mount
df -h
```
> `lvdisplay` can also be used outside of an active LVM session to inspect existing logical volumes.

---

## 18. Common Problems & Notes

- **Docker installation issue on VM** — sometimes requires running `sudo apt update` first, or checking that the package repository is properly configured.
- **Running commands without `sudo`** — to grant a user root-level command execution without typing `sudo` every time, add the user to the `sudo` group:
  ```bash
  sudo usermod -aG sudo <username>
  ```
  Then log out and back in for the change to take effect.

---

## 📝 License
Personal learning notes — free to use and adapt.
