Welcome to the Linux wiki!
1. ESSENTIAL LINUX COMMANDS
---------------------------
sudo       Run a command with elevated privileges.
           Example: sudo apt update

pwd        Display the current working directory.
           Example: pwd

cd         Navigate between directories.
           Example: cd /var/log

ls         List files and directories.
           Example: ls -lah

tree       Display directories in a tree structure.
           Example: tree -L 2

clear      Clear the terminal screen.
           Example: clear

history    Show previously executed commands.
           Example: history

man        Read a command's manual.
           Example: man ls

which      Find a command's executable path.
           Example: which python3

whoami     Display the current username.
           Example: whoami

id         Display user and group IDs.
           Example: id

hostname   Display the system hostname.
           Example: hostname

TIP: ls -lah displays hidden files, human-readable sizes, permissions,
and ownership.

2. FILE AND DIRECTORY MANAGEMENT
--------------------------------
mkdir      Create directories.
           Example: mkdir -p projects/app

touch      Create an empty file or update timestamps.
           Example: touch notes.txt

cp         Copy files or directories.
           Example: cp -r folder backup/

mv         Move or rename files.
           Example: mv old.txt new.txt

rm         Delete files.
           Example: rm notes.txt

rmdir      Remove empty directories.
           Example: rmdir empty_folder

ln         Create links between files.
           Example: ln -s /var/log logs

file       Identify a file's type.
           Example: file document.pdf

stat       Display file metadata.
           Example: stat notes.txt

basename   Extract a filename from a path.
           Example: basename /var/log/syslog

dirname    Extract the directory portion of a path.
           Example: dirname /var/log/syslog

realpath   Resolve a path to an absolute path.
           Example: realpath notes.txt

NOTE: touch does not search for files. Use find or locate for searching.
WARNING: rm -r and especially rm -rf can permanently delete entire
directory trees. Check paths carefully before running destructive commands.

3. READING, EDITING, AND PROCESSING TEXT
----------------------------------------
cat        Print or combine file contents.
           Example: cat file.txt

less       Browse large files page by page.
           Example: less /var/log/syslog

head       Display the first lines.
           Example: head -n 20 file.txt

tail       Display the last lines.
           Example: tail -n 50 file.txt

tail -f    Follow a file as it grows.
           Example: tail -f app.log

grep       Search text using patterns.
           Example: grep -in "error" app.log

sed        Transform or replace text.
           Example: sed 's/old/new/g' file.txt

awk        Extract and process text fields.
           Example: awk '{print $1}' file.txt

sort       Sort lines.
           Example: sort names.txt

uniq       Identify or remove adjacent duplicate lines.
           Example: sort names.txt | uniq

wc         Count lines, words, or bytes.
           Example: wc -l file.txt

cut        Extract fields or characters.
           Example: cut -d: -f1 /etc/passwd

tee        Display output and write it to a file.
           Example: ls | tee files.txt

diff       Compare two files.
           Example: diff file1.txt file2.txt

nano       Edit text files in the terminal.
           Example: nano notes.txt

vim        Edit text using Vim.
           Example: vim notes.txt

xargs      Pass input as command arguments.
           Example: cat files.txt | xargs -r ls -l --

POWERFUL COMBINATION:
grep -i "error" /var/log/syslog | tail -n 20

Searches the system log for lines containing "error", ignoring case,
and displays the last 20 matching lines.

4. FINDING FILES AND SEARCHING THE SYSTEM
-----------------------------------------
find       Search for files and directories.
           Example: find /home -name "*.txt"

locate     Search a filename database.
           Example: locate config.php

whereis    Find a command's binary, source, and manual.
           Example: whereis bash

type       Identify how a shell interprets a command.
           Example: type cd

grep -r    Search text recursively.
           Example: grep -rn "TODO" projects/

fd         Faster, user-friendly alternative to find.
           Example: fd "\.txt$" .

rg         Fast recursive text search (ripgrep).
           Example: rg "password" ./config

NOTE: fd and rg may need to be installed separately.

Find files larger than 100 MB:
find /home -type f -size +100M

Find files modified within roughly the last 24 hours:
find . -type f -mtime -1

5. PROCESSES AND SYSTEM MONITORING
----------------------------------
ps         Display process information.
           Example: ps aux

top        Monitor processes in real time.
           Example: top

htop       Interactive process monitor.
           Example: htop

pgrep      Find processes by name or pattern.
           Example: pgrep -a nginx

pstree     Display processes as a tree.
           Example: pstree -p

kill       Send a signal to a process.
           Example: kill 1234

pkill      Send a signal to processes by name.
           Example: pkill -x myapp

jobs       List jobs in the current shell.
           Example: jobs -l

bg         Resume a suspended job in the background.
           Example: bg %1

fg         Bring a shell job to the foreground.
           Example: fg %1

nice       Start a process with a scheduling priority.
           Example: nice -n 10 command

renice     Change a running process's priority.
           Example: renice 10 -p 1234

free       Display memory usage.
           Example: free -h

uptime     Show uptime and system load averages.
           Example: uptime

vmstat     Display memory and system activity statistics.
           Example: vmstat 1

Display the ten highest-CPU processes in a snapshot:
ps aux --sort=-%cpu | head -n 10

NOTE: jobs shows jobs associated with your current shell, not every
running process. Use ps aux or top to inspect system processes.
Use kill carefully. SIGKILL (kill -9) prevents a process from cleaning
up and should generally be a last resort.

6. DISK AND STORAGE MANAGEMENT
------------------------------
df         Show filesystem disk usage.
           Example: df -h

du         Measure directory or file space usage.
           Example: du -sh ~/Downloads

lsblk      List block devices and partitions.
           Example: lsblk -f

blkid      Display block-device identifiers.
           Example: sudo blkid

mount      Display or mount filesystems.
           Example: findmnt

umount     Unmount a filesystem.
           Example: sudo umount /mnt/usb

fdisk      Manage disk partition tables.
           Example: sudo fdisk -l

findmnt    Show mounted filesystems.
           Example: findmnt

ncdu       Explore disk usage interactively.
           Example: ncdu /home

lsof       List open files and the processes using them.
           Example: sudo lsof +L1

TIP: df -h shows filesystem space available. du -sh measures space
occupied by a particular directory or file.
WARNING: Disk partitioning and filesystem commands can cause data loss
if used incorrectly. Verify the target device before making changes.

7. NETWORKING COMMANDS
----------------------
ping       Test network reachability using ICMP.
           Example: ping -c 4 1.1.1.1

ip         Inspect or configure interfaces and routes.
           Example: ip addr

ss         Inspect sockets and listening ports.
           Example: ss -tulpn

curl       Transfer data using URLs; useful for HTTP APIs.
           Example: curl -I https://example.com

wget       Download files from URLs.
           Example: wget https://example.com/file.zip

dig        Query DNS records.
           Example: dig example.com

nslookup   Query DNS information.
           Example: nslookup example.com

traceroute Trace a network path.
           Example: traceroute example.com

tracepath  Trace a network path without typically requiring root.
           Example: tracepath example.com

mtr        Combine continuous ping and route diagnostics.
           Example: mtr example.com

hostnamectl View or manage the system hostname.
            Example: hostnamectl

nmcli      Manage NetworkManager connections.
           Example: nmcli device status

nc         Test TCP/UDP connections and listen on ports.
           Example: nc -vz example.com 443

ssh        Connect to a remote machine securely.
           Example: ssh user@192.168.1.10

scp        Copy files over SSH.
           Example: scp file.txt user@server:/tmp/

rsync      Synchronize files efficiently.
           Example: rsync -av source/ destination/

NETWORK TROUBLESHOOTING SEQUENCE:
ip addr
ip route
ping -c 4 1.1.1.1
dig example.com
curl -I https://example.com

These commands help distinguish interface configuration, routing,
connectivity, DNS, and HTTP problems. A failed ping alone does not
prove a server is down because ICMP may be blocked.

8. PERMISSIONS AND USER MANAGEMENT
----------------------------------
chmod      Change file permissions.
           Example: chmod 640 file.txt

chown      Change file ownership.
           Example: sudo chown user:group file.txt

chgrp      Change group ownership.
           Example: sudo chgrp developers file.txt

umask      Set default permission masking.
           Example: umask 027

sudo       Run commands with elevated privileges.
           Example: sudo systemctl status ssh

su         Switch to another user account.
           Example: su - username

useradd    Create a user account.
           Example: sudo useradd -m username

usermod    Modify an existing user.
           Example: sudo usermod -aG sudo username

userdel    Delete a user account.
           Example: sudo userdel username

passwd     Change a password.
           Example: passwd

groups     Display group memberships.
           Example: groups username

getent     Query system account and other databases.
           Example: getent passwd username

visudo     Safely edit sudo configuration.
           Example: sudo visudo

NOTE: Linux commands are generally case-sensitive. userdel is one word,
not "user del".
WARNING: Be cautious with usermod, userdel, and permission changes,
especially on production systems. Removing a user does not necessarily
remove that user's files. The sudo group is commonly used on Ubuntu;
other distributions may configure administrative groups differently.

9. PACKAGE MANAGEMENT AND SOFTWARE INSTALLATION
------------------------------------------------
For Debian- and Ubuntu-based distributions:

apt update   Refresh available package metadata.
             Example: sudo apt update

apt upgrade  Upgrade installed packages.
             Example: sudo apt upgrade

apt install  Install a package.
             Example: sudo apt install git

apt remove   Remove an installed package.
             Example: sudo apt remove git

apt search   Search package names and descriptions.
             Example: apt search nginx

apt show     Display package information.
             Example: apt show nginx

dpkg -l      List installed packages.
             Example: dpkg -l

dpkg -S      Find which package owns a file.
             Example: dpkg -S /usr/bin/ls

NOTE: apt-get remains valid, especially in scripts. apt is often more
convenient for interactive use.
Other distributions use different package managers, such as dnf on
Fedora and many RHEL-based systems, or pacman on Arch Linux.

10. ARCHIVES AND COMPRESSION
----------------------------
tar          Archive files and directories.
             Example: tar -cf backup.tar folder/

gzip         Compress files using gzip.
             Example: gzip file.txt

gunzip       Decompress gzip files.
             Example: gunzip file.txt.gz

zip          Create ZIP archives.
             Example: zip -r backup.zip folder/

unzip        Extract ZIP archives.
             Example: unzip backup.zip

xz           Compress files using xz.
             Example: xz file.txt

zcat         Read gzip-compressed text without manually extracting it.
             Example: zcat app.log.gz

Create a compressed TAR archive:
tar -czf backup.tar.gz myfolder/

Extract a compressed TAR archive:
tar -xzf backup.tar.gz

The first command creates an archive; the second extracts it.
Inspect archives before extracting files from untrusted sources.

11. SERVICES, LOGS, AND SYSTEM ADMINISTRATION
---------------------------------------------
systemctl    Manage systemd services and units.
             Example: systemctl status ssh

journalctl   Read systemd journal logs.
             Example: journalctl -u ssh

dmesg        Display kernel messages.
             Example: dmesg -T

crontab      Manage scheduled tasks.
             Example: crontab -e

date         Display the system date and time.
             Example: date

timedatectl  Inspect time and timezone settings.
             Example: timedatectl

lscpu        Display CPU information.
             Example: lscpu

lsmem        Display memory ranges.
             Example: lsmem

lsusb        List USB devices.
             Example: lsusb

lspci        List PCI devices.
             Example: lspci

env          Display environment variables.
             Example: env

printenv     Print environment variables.
             Example: printenv PATH

export       Set an environment variable in the shell.
             Example: export APP_ENV=development

watch        Repeat a command at intervals.
             Example: watch -n 2 free -h

Inspect why a service failed to start:
systemctl status nginx
journalctl -u nginx -n 50 --no-pager

Replace nginx with the relevant service name.

12. SHELL SHORTCUTS AND PRODUCTIVITY
------------------------------------
alias       Create a command shortcut.
            Example: alias ll='ls -lah'

unalias     Remove an alias.
            Example: unalias ll

source      Execute a file in the current shell.
            Example: source ~/.bashrc

Ctrl+C      Interrupt a foreground command.

Ctrl+Z      Suspend a foreground job. Resume with fg.

Ctrl+R      Search command history interactively.

!!          Repeat the previous command.
            Example: sudo !!

&&          Run the next command only if the first succeeds.
            Example: mkdir test && cd test

||          Run the next command if the first fails.
            Example: command1 || command2

|           Pass one command's output into another.
            Example: ps aux | grep nginx

>           Redirect output, overwriting a file.
            Example: echo "hello" > file.txt

>>          Append output to a file.
            Example: echo "hello" >> file.txt

2>          Redirect standard error.
            Example: command 2> errors.log

NOTE: Aliases created interactively generally last only for the current
shell session unless added to a shell configuration file such as
~/.bashrc.
WARNING: Be careful when using sudo !!. It reruns the previous command
with elevated privileges. Check what that previous command was first.

13. BONUS: 10 POWERFUL COMMANDS
-------------------------------

1. watch - Monitor changes
   watch -n 2 'df -h'
   Refresh disk usage every two seconds.

2. lsof - Find processes using files or ports
   sudo lsof -i :8080
   Check which processes have port 8080 open.

3. xargs - Automate command execution
   find . -name "*.tmp" -print0 | xargs -0 -r ls -l --
   List matching temporary files safely, including filenames with spaces.

4. ss - Inspect network ports
   ss -lnt
   Display listening TCP ports and their addresses.

5. rsync - Synchronize directories
   rsync -av --dry-run source/ destination/
   Preview a directory synchronization before copying files.

6. crontab - Schedule jobs
   crontab -e
   Edit your user's scheduled tasks.

7. diff -u - Compare files clearly
   diff -u old.conf new.conf
   Display changes in a readable unified format.

8. printf - Format output reliably
   printf 'User: %s\nID: %s\n' "$USER" "$UID"
   Print structured text with predictable formatting.

9. sha256sum - Verify file integrity
   sha256sum backup.tar.gz
   Calculate a checksum to compare against a trusted reference.

10. timeout - Limit command execution time
    timeout 10s ping -c 100 1.1.1.1
    Stop the command after approximately ten seconds.

WHICH COMMANDS SHOULD YOU LEARN FIRST?
--------------------------------------
1. Daily use:
   pwd, ls -lah, cd, mkdir, cp, mv, less

2. File searching:
   find, grep, rg, locate

3. System administration:
   sudo, chmod, chown, systemctl, journalctl

4. Troubleshooting:
   ps, top, free, df, du, ss, curl

5. Automation:
   Pipes (|), redirection (>), xargs, awk, sed, shell scripting

6. Advanced administration:
   rsync, ssh, cron, lsof, tar
