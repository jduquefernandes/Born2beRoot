*This project has been created as part of the 42 curriculum by jduque-n.*

<details open>
<summary><h1>🖥️ Born2beRoot</h1></summary>

<p align="left">
  <img src="https://img.shields.io/badge/OS-Debian-A81D33?style=for-the-badge&logo=debian&logoColor=white">
  <img src="https://img.shields.io/badge/Hypervisor-VirtualBox-2F61B4?style=for-the-badge&logo=virtualbox&logoColor=white">
  <img src="https://img.shields.io/badge/Web_Server-Lighttpd-3B6E8F?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAABC1BMVEUAAADm7vPi5%2B3l7PLS2OHZ9vbk7PHj6/Dm7fLh6O3g5%2B3b4%2BPl7PHl7fLm7vPj6%2B/s8vbd5uzf5%2Bzf5%2Bvl7vLm7vLg5%2Bzm7fLf5%2Bvw9/ooYnzh6fDj6%2B/j7Ozf7%2B%2B3x9OUqLfm7vNKgZzl7fJcjKLo7/Tc4%2Bnj7fR%2Bmq7m7PKRorTf5%2B3l7fPm7/Tm7/Td5eqaqrnk6u5hiaHh6O3l7PHz%2B//n7fKRpbX0/P/j6u/n7/Pt9fvI09y/zdaquselt8WgssHw%2BP3r8vfq8ffW3%2BfT3eTDz9izws2drr2Zq7uWqbmNobL8///v9vrp8PXc5OrZ4ujO2uL2/v/c6PDX4%2By5xtG4xtCassBKhaKvQB8NAAAAM3RSTlMA9TAnFQbpgm5aRQz68u3b1s23oZuLiXh0YCMiIBsQ9PTk4uDg3NnSxLixq6CTkWRgTD9r8uO4AAABKElEQVQ4y83R11rCMBgG4IJM2coSEffeJmnSlk66yxD3/V%2BJsfWA0nHMd/rmz/PnC7PxedxO5fLlxShZ83utdyGbws2PJeomcaXUFERTbeST%2BHyqy%2BO5EL/hqHf6plmKDsluHOd6x2S2tCUAJ4VclA%2BKBTQDn/gLckAtR7lTRxPWUPCYBQDtrPOwUyc85ETsGNT5zH6Yt%2B5riAesLnvygjog/TC3M4QFdNz1LACpq61Vzt5VEZ1iXyWMRchRh/xqx0WE6BAHTcdz6Hp/Id3Q/dcEBuOKEbjQqDChFDVtbGMsLaDvXLTj50PXxRbggJ%2B4jm9k24T/Htvxk/I9p6v6QeW4Pzr6Obut0iN%2Bx3G5Ohkw2XYG8UHH0bwM/Bc/1KZ9JjXDUp7ZvPwCuLQ3ZEW40F0AAAAASUVORK5CYII=">
  <img src="https://img.shields.io/badge/Database-MariaDB-4FC3F7?style=for-the-badge&logo=mariadb&logoColor=white">
  <img src="https://img.shields.io/badge/Security-Fail2ban-C0392B?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACMAAAAhCAMAAABkz%2BJgAAAC9FBMVEUAAAAlKCdCq0QABwcBAQMAAAAAAAAADw8AAAAjFwqaentCq0RDrkUAAAAAAAA1W1sAAAAAAAAAAABGtUZBqUOKbm6HeXlEsUVCrENBqkNBqkJCrERAp0IEOztCqENBrEEmIhFgWVmSgYEKBwJ2e3tTZ2dBqUNAXV1LZmYcR0ciaSIoHwBHuEkKCAENJiZqZ2daXV0KNwoJBgM1mDhWZWVFYmJCqUL/////AABDrEVBqUMxgTMygzT/CAgBAQD/2U3//7szhTX%2BJCT/ygP9xQBEsUdXV0b%2B%2Bvr/7rCBgIFiYmJIuUo%2BoEA2jjg0iTb/LCz/GRkuJBcSFBD/EBD49/j/6Oj//LSTk5J7e3n%2BZ2ddXV3/V1dGtkn/REQ4kjr/1Tk1jDf/3BkaBwTBweLW1db/8b3/tLT/7KigoKGUmpuud3lzcXOSb0z/TEx9X0A6lzxAOzz/OzssfC89LR0VHR0HJQcKCwX/0wTx8PHq6evN09T/9M3LzM2vwsL/77eusLCMjK2rp6v/%2BKr/pKT/nJxyc5d9kJVbYYdlZYT/fn7qdHTfb3BlZWWckWH1YmFXV1neU1g%2BP1ZRT1JKvkyIaEc4SUb4OUL/NTVlSC9QSSolbyf/zxwbJRsMHAwJOAqEZwDTAAD6////8PDQ39/b3d27u9z/2Nj/1dXFxcX/w8OgsbGmpaX/jo6Cg4rag4O%2Bfn7/4XT/dHTSbG5ubGxBRmP/3V9oaF3tRVRlX0RjXkT/3jxoYDtNTDumnDVAPzEodCpUPSj/2yUyNySEGxsKEhIPRBDcCwtgTAn/4AHIowC4kABQQABqAADZ6ur/0dGrrNHhzMzjycm2yMimpsj/88SUlr%2B6urq3sbewsrTz56W2vp/e1pnpmZmqhoWgqoT/g4PufHzCs3rnenrQenrQvnjDc3NJTHOpnW17e2tXZmaCYWGrg1jLWFiZj1KZdlCEeU93bkvGSEgwMkhsZUeakkZ0WDojXCTCqx1KQRzWqQCWdgByWgDfpl0bAAAAN3RSTlMA/vAaslxGLQr8%2B%2BDJknx5alA3EPjt5NK2kGRRRkItGO7r6ePIqqigkWAI6%2BXT0M7JycW2rp56QaQMGwAAA6VJREFUOMtt0mVQG0EYgOGEQCgOdXd33y8XkkDcvY3TJFCKFylQd8dditXd3d3d3d3d//RyCbTM9J1v5mb2nrnbnTvS//IM6NKhQ//ubRrULlA8KPVFm87rsy0KdpIpo2OASzVMaz/Q3c8/0MMjiEqlBnl0Wx8PrhTzO3s6UZ8ntx8%2Bz3r/4fOOnTt3lxU90oDGEHlu%2Bcr7CgBTRyfyywoZPjwkxDn3MgAMwxCRYA0D4psSO/HYPXzyKOFIx4TcitEAxAsQGrdENBahSAYYhjgMtWz6FaFwgnDkhFE3dcVg2ghJi5A4kWwUITQTNDEUx6Z/TJ8wcvLkDVs3HPwew2AMQ/OgZNHLMWR1JkIoCbIDHKZsupDFYnEXsDh7c8G0cOLieZCUiJt8sQDNAEU/3AQdP7iVO2IEPpwv22HmqmtTFs%2BEGvsRNfMQQstA2QQ3/tU2Fpe1wDFvi%2BHOqhWr9bPnM2rsTOYUhIZpGN64cT%2B1awSHxXFMVjE8vhQxTXek6DAcs4/R4obBwJ9D8eLu4qTb0m229BN7t8PHSVFjdGIm8wzUvEIIrSTeFfj7hC2d%2B/PUr%2Brjpw9tAvbC8atRRJoDsZcj/IyWwaQGnU6erD6tIn/KezZn1hxvJUQiQVRUJpPJPAzKZQIlzO9BCkzr5d5pztXzS8PDw5eGz84G9oXoiQitiBWdnQFsCyiaNiA1DKKQ3Kdenjpr1ty5U%2BduiS2BYxeRqxkAjHU9SETuW3Ly8hNfGNfaD%2By7qwDlGuKjCiItwHjQjeTML28bn7%2BPz49OeR23x9sCoIk3bDSxAdjruvR0GX/jDj5/Dz8nOuVdXClZv6kEiNgG7wBSbYFG/bbNepHuRkpc4YEccVFszJvc3IynTbt7kuqiGhHRRFVcYYpYO3bJ%2BEmTZvclfvm6PBOdZryqMEEVi4im%2BJHqRWmvJdYjVAkJXmudRuRfj7QbVDGWWB%2BnSvjqFe004gGN/iGte9Mq8zM3i3TTpnmVltqjtNpxEdf16uRmf1G7ZhLpt6NHq6pSU1Mr1eq0CjK5ojK1qhyTNG9ba1oW0GRyq1Ums1rlwcnJyfvLy/fT5XIpDZO4uVA7Xx4WGuyIjodfQh3Rw2gYhvF8WhOmRYFZSncUKpeFjR49OkweTA%2BmWzHCFDQnTKNWvlIZfleKYTQiTBpGD8UJjWf2bdmz7mBd3SQSM4/misfDMInZTGvWsha4HtaiuY%2BPW%2BPGjd3wfHy7thjaitgv0R9bKFCkM6FJwQAAAABJRU5ErkJggg==">
</p>

> The first 42 curriculum project involving system architecture. It includes the generation of a Debian server inside a VirtualBox hypervisor, with established LVM partitions, a SSH protocol for port 4242, a simplified UFW firewall matched with a strong password rule set, a `monitoring.sh` script that broadcasts every 10 min and other extras.

## Summary

- [Description](#description)
- [Design Decisions](#design-decisions)
- [Instructions](#instructions)
- [Evaluation](#evaluation)
- [Resources](#resources)

<details open>
<summary><h2>Description</h2></summary>

This project (Born2beRoot) constitutes an important step in learning the basis of how system administration is implemented at a root level. Using the basis of `sudo` commands locked to a current user and without the need for direct root access. any computer user can generate their own virtual machine with the right software. For this porject, the objective was to set up a Debian server (a distribution version of the Linux operating system) within a Virtual Machine software named VirtualBox [Oracle] (Type 2 hypervisor), with no specific graphical interface. The system assembled had to obey to very strict rules (only mandatory section): specified envcrypted LVM (Logical Volume Management) partitions as illustrated below, enabling of a security model for protection (AppArmor), a SSH service assigned to port 4242 (4241 host access to avoid access conflicts through same door), a command-line tool used to define firewall policies to be defined (UFW), a very strong password policy (details on next section), a `sudo` policy that decides who can run commands as root and under which rules, and a personalized `monitoring.sh` script that broadcasts system details every 10 minutes (by crontab).

This project also included the completion of the extra assignments, which included:

- Optimized encryption of LVM → the bonus partition layout:

<p>
  <img src="born_images/encrypted_lvm.png" alt="Partition layout" width="600">
</p>

- Setting up a functional WordPress website using lighttpd as a web server assembler, MariaDB as the default database management system and PHP [Preprocessor] as a scripting language to facilitate the creation of the website that lighttpd hosts;

- Setting up a service of your choice (except NGINX / Apache2!). For my case, I opted to install and implement Fail2ban as a simple method to augment my system's security, by adding a layer of protection that prevents forced entry by brute force using infinite attempts to access;

This repository only contains a README and a signature.txt with the SHA-1 of the virtual disk, which serves only to confirm the authenticity of the VM upon evaluation, as it is forbidden from accessing the complete VM upon completion of the assignemnt, and the SHA-1 cconfirms that the VM remains unnaccessed.
</details>


<details open>
<summary><h2>Design Decisions</h2></summary>
The following section is made to explain each design choice committed to during the execution of the project. First, I'll explain all the design choices themselves then explain the difference between the following choices:
<br>
<br> 
  ◦ Debian vs Rocky Linux<br>
  ◦ apt vs aptitude<br>
  ◦ AppArmor vs SELinux<br>
  ◦ UFW vs firewalld<br>
  ◦ VirtualBox vs UTM<br>

<br>

- 🔷 **Partitioning**
  - /boot outside the encryption:

    The computer’s firmware needs to read the kernel and  boot files before the LVM is assembled, it prevents the exposure of personal data from the disk, but leaves the boot and kernel files unencrypted which is why it is seen as a necessary trade-off.

  - LUKS encryption for the rest of the disk:

    Prevents the computer files from ebing read in case the computer or laptop gets taken, although it makes recovery incredibly diffficult if we forget our password or have a corrupter header.

  - LVM instead of plain partitions:

    Allows for dynamic disk space management for our partitions, instead of depending of fixed positions in the disk to generate a block. With LVM, partition volumes can be rezised added or spread over multiple disks without added repartitioning, which could make the system too dense to unravel when analyzing partitions.

  - Separate /var/log, /tmp, /home, /var and /srv, and the protection each one gives:

    It prevents any single problem to the system (an attack, a full disk, corruption) to create a chain effect that affects the overall system, by separating into each isolated filesystem, ensuring that full or corrupt volumes don’t affect other filesystems or / (root filesystem). For example, var/log prevents Log floods, /tmp protects against dropped malware or exploitative scripts (if mounted with noexec, which isn't set here) , /home prevents disk wipeouts with excess filled space, /var protects against corrupt databases and caches, and /srv ensures that served data like website files stays apart, can’t fill the system, and can be backed up separately.

  - Choice of partition sizes:
  
    I used the bonus example as a baseline, then decided to leave a large size for /, keeping swap allocation near the RAM size and some extra space for sudo I/O logs in /var/log, to prevent them from becoming filled easily.

- 🔷 **Security policies**

  - SSH on port 4242, with no root login:

    Generally speaking, port 22 is considered a well-known exploited port for mass-scanning bots to causally access, so we marked it up to 4242, which is a nod to the Hitchhiker’s Guide to the Galaxy, that is essencially the bible of the 42 School, albeit just a small increase in security. Root login is existant on all Linux servers, so disabling root login also forces bots to also having find out the correct username, and by convention, if a system is to be accessed by multiple people, it prevents a single user from destroying crucial information from the system, like a /etc or /boot directory, and permits the generation of audit trails to detect what users do on the system.

  - “Deny by default” firewall policy

    Reduces how much point of access attackers can access through the system’s security protocols, by changing the question from “What to block” to “What to allow in”, making acceess more limited. It also ensures the system is secure from forgotten services or misconfigurations.

  - Logged sudo commands and restricted secure_path:

    Keeping sudo commands recorded by log ensures that system administrators have a clear trail to which user might have executed misconfigurations and know exactly which command was executed, an added layer of accountability. secure_path makes sudo look for programs only in trusted directories, replacing the user's PATH.

  - Password rules: expiry, minimum days, complexity:

    These settings prevent bots or other malware from finding out passwords by brute force. Expiration dates limit how long passwords that are stolen or reused can be useful, but aging and complexity requirements are what improve security overall. Aging includes ensuring passwords have 2 min day to be maintained so that no cycling back to the old password is allowed, issuing a 7-day warning before the 30-day limit is reached. Complexity adds strength to passwords by limiting how many repeats are allowed, requiring at least 10 characters-long, having at least one uppercase letter, one lowercase letter and one digit, to not include username and that it includes 7 different characters that weren’t on the previous password. The password rules also make the root user to commit to those same password limitations, except for the 7-different character rule.

- 🔷 **User management**

  - Personal user + sudo instead of working as root:

    Back to the previous question, root access can collapse entire systems because root commands have full power to alter the system. Sudo commands however only grant root power per commands issued, also needing to provide a password while logging the commands, so it limits users to what they can do without full system access. Personal user information is more easily accessible if an administrator needed to track back to when specific misconfigurations were applied and by who.

  - Purpose of the groups (sudo, user42):

    The sudo group is for members that are allowed to use sudo (run commands as root) allowing system-wide installation by administrators. The user42 group is  a separated group required by the subject that is given no special rights. Groups give permissions to many users at once, to facilitate access filtering.

- 🔷 **Services installed**

  - lighttpd, PHP and MariaDB, and how they work together:

    Lighttpd is a web server, MariaDB is a database management system and PHP is an open-code scripting language that runs on the server and generates each page’s HTML to help create websites, like the one set up using lighttpd. So basically, Lighttpd receives HTTP requests, serves files, and hands .php files to PHP through FastCGI (keeps PHP processes running instead of starting a new one for every request), MariaDB, which can be seen as a “fork” of MySQL, stores the site’s content, like users, posts, pages and settings. WordPress is what we use to manage the content that is sent to the website. A small descriptor of the relation between these modules can be seen below:

    - lighttpd → PHP → MariaDB.

  - MariaDB on localhost only, with a dedicated wpuser:

    Binding MariaDB to localhost prevents access online that can allow for attacks, and also prevents access to its database remotely. A dedicated wpuser also follows the logic of least privilege: wpuser only has rights on the wordpress database, acting as an added layer of security to prevent bots from reaching anything else other than the database through WordPress.

  - fail2ban as the extra service:

    From the multiple suggestions I could implement Fail2ban seemed like the most accessible option. As a log-based intrusion prevention service, it allows for an added layer of security by preventing multiple attempts from using the same IP address indefinitely, lowering the chances bots can brute-force into the system. It also watches failed logins, bans the IP via the firewall (3 failures in 10 min equals a 10-min ban), while not needing to open a new port.

  - The wall + /dev/pts workaround in monitoring.sh:

    On Debian 13, the wall (a Unix/Linux command-line utility that broadcasts a message to the terminals of all logged-in users at the time) gets sessions from systemd-logind instead of utmp, which misses SSH sessions, which is a well-known bug. Adding a /dev/pts workaround is necessary because it allows the script to write directly to each /dev/pts file as root. This allows remote users to see the broadcasted messages without having the VirtualBox console open.

- **Debian vs Rocky Linux**:

  These two operating systems, while both being Linux distributions, have slight differences in their origins and who their target audience is:

  • **Debian**: Open-source project made by volunteers in 1993. It has at least 10000 packages and it is the basis of Ubuntu; Packages are .deb files, can be installed with either apt or aptitude interfaces.

  • **Rocky Linux**: A free rebuilt version from Red Hat Enterprise Linux paid-version, RHEL. It is used as a commercial distribution that many companies pay for. It was created in 2020 when CentOS was discontinued. Packages are .rpm files, installed with dnf.

  Their usual tools also differ: Debian typically uses AppArmor and UFW, Rocky uses SELinux and firewalld.

- **apt vs aptitude**:
  
  Both are front-ends to dpkg using the same repositories and packages. apt is the default, command-driven tool. aptitude is optional, has an interactive text interface, and offers several solutions when dependencies conflict.

  • **apt**: It’s the standard command-line tool, installed by default on Debian. It is a Command-based type: you type one command, it does that one thing (apt install, apt remove, apt update, apt upgrade, apt search). When there's a dependency conflict (two packages that can't be installed together), apt proposes one solution, or stops with an error and leaves it to you.

  • **aptitude**: An alternative front-end that is not installed by default (need to install it with apt install aptitude).  It operates with two modes: with the same kind of commands as apt (aptitude install ...), or with an interactive text interface. If you run aptitude alone,  it calls up a full-screen menu to browse, search, select and install packages with the keyboard, certainly more personalized that just using apt commands. Its dependency solver is smarter: when there's a conflict, it proposes several possible solutions (keep this, remove that, downgrade another...) and lets you pick, or reject one and see the next. It's also better at tracking why a package is installed, and at removing packages nobody needs anymore. (althoughapt does this too now, with apt autoremove.)

- **AppArmor vs SELinux**:

  Both are Mandatory Access Control (MAC) systems built into the Linux kernel. Normal Linux permissions (owner, group, read/write/execute) can be changed by a file’s owner; MAC adds rules set by the administrator that even root processes must obey. If a program is compromised, the attacker stays limited to what that program was allowed to do. They differ in how they decide what a program may touch.

  • **AppArmor**: Operates using with file paths. Each program gets a readable profile listing what it may access, for example “read /etc/xyz, write /var/log/xyz”. It's simpler to understand and to write into settings.

  • **SELinux**: This one works with labels instead. Every file, process and port carries a security label (a “context”), and the policy states which labels may interact. It's more precise and harder to get around its defenses, but carries much more complex risk: the wrong label can silently block a legitimate program, which we certainly woudn't want in general.

  In short, AppArmor asks where is this file? and SELinux asks what kind of thing is this? That is why moving or renaming a file can sometimes escape an AppArmor rule but not an SELinux one.

- **UFW vs firewalld**:

  Both are front-ends: friendly tools that write the real firewall rules into the Linux kernel’s packet filter, netfilter (configured through nftables). Neither is the firewall itself; they are the controls for it. They differ in how rules are described.

  • **UFW** (Uncomplicated Firewall): Consists of a simple list of rules, one short command each: allow 4242, deny 80. One machine, one rule set, which seems tailor-made to protect a single small server, like the one generated on the project.

  • **firewalld**: It works by separating into zones: classifies everything with trust levels such as “public”, “home” or “internal”, each with its own allowed services and ports and with network interfaces assigned to zones. It separates runtime rules (active now) from permanent ones (kept after reboot) and can change rules without dropping connections. It is built for machines on several networks or in changing environments.

- **VirtualBox vs UTM**:

  Both are Type 2 hypervisors: applications that run on a normal operating system and create virtual machines. They differ in regards to the platform that each were designed to operate in.
  
  • **VirtualBox** (by Oracle, open source): This type 2 hypervisor runs on Windows, Linux and Intel Macs. It is mature, cross-platform, and the subject’s default hypervisor to work with.

  • **UTM**: It is a macOS-only app, made mainly for Apple Silicon Macs (M1, M2...), which use ARM processors instead of Intel/AMD (x86). For ARM guests, it uses Apple’s own virtualization engine and ususally runs faster than VirtualBox; for x86 guests it must emulate the processor with QEMU, which works but makes it slower than usual.
  
  The subject allows UTM for students who cannot use VirtualBox, which in practice means Apple Silicon Mac users.

- 🔷 **Decision matrix**
  | Feature | My choice | Alternative | Notes |
  | :---- | :---- | :---- | :---- |
  | Operating system | Debian | Rocky Linux | **Why Debian**: the subject recommends it for beginners, it is simpler to set up, and AppArmor and UFW are easier to learn. Rocky is common in corporate environments but harder to configure, especially SELinux. |
  | Package manager | apt | aptitude | **Why apt**: I used apt because it's Debian's default package manager, it covered everything the project needed without dependency conflicts, and installing aptitude would have added software the server doesn't need, which goes against the project’s request of not adding unnecessary services. |
  | Security module | AppArmor | SELinux | **Why AppArmor**: Considering that Debian enables AppArmor by default and the subject requires it to be running at startup, it makes it much easier to maintain the same dependencies towards their defaulted modules, instead of complicating things having to resolve ways to generate additional rules for different modules. |
  | Firewall | UFW | firewalld | **Why UFW**: it is Debian’s usual choice. Each rule is one short command, and this server only needs to “deny everything incoming, allow 4242 and 80”. |
  | Virtualization | VirtualBox | UTM | **Why VirtualBox**: Most home computers and laptops run Windows on an AMD (x86) processor, and the 42 computers use VirtualBox, so the same VM can be built at home and evaluated on site. |

</details>

<details open>
<summary><h2>Instructions</h2></summary>

For this entire chapter, I will include all the steps, commands and formulations that permitted me to execute this project successfully. To note that these is not to be followed exactly as indicated if you have posterior knowledge on VMs that might be more functional to each user. Feel free to pck up on these instruction and update them if it makes your Virtual Machine more to your liking.

## 1. Creating the VM in VirtualBox

 ### Windows prerequisites:
  
  • Virtualization (AMD-V / SVM) enabled in the BIOS: Task Manager → Performance → CPU shows “Virtualization: Enabled”.

  • If systeminfo reports “A hypervisor has been detected”, VirtualBox runs in slow mode. To avoid slowing down, turn off Core isolation → Memory integrity, and untick Hyper-V / Virtual Machine Platform / Windows Hypervisor Platform in “Turn Windows features on or off”, then reboot.

  • Install VirtualBox (same or close version to the one at 42). Download the Debian 13 netinst ISO (amd64). Do not open the ISO, just save the download on an accessible folder and select when booting up VirtualBox.

### New VM (Debian OS):

  • Name: Born2BeRoot; ISO: the Debian netinst; type Linux / Debian 64-bit

  • Skip unattended installation (otherwise VirtualBox installs Debian with default, unencrypted partitions)

  • Base memory 2048 MB, 2 CPUs, EFI unticked

  • Disk: 30.8 GB, VDI, dynamically allocated

### Useful VM window keys (right Ctrl = host key):

  • Right Ctrl: release keyboard/mouse from the VM

  • Right Ctrl + F: full screen on/off

  • Right Ctrl + C: scaled 

  • Right Ctrl + Home: VirtualBox menu

## 2. Installing Debian 13

Open the VM program and select your options for your preferences (language, country, etc) The following information is an example of my installation:

  1.  Boot menu: Install (text installer)
  2.  Language: English
  3.  Location: other → Europe → Portugal
  4.  Locale: United States – en_US.UTF-8
  5.  Keyboard: Portuguese
  6.  Hostname: jduque-n42 (or any other, username42)
  7.  Domain name: empty
  8.  Root password: a strong password (never leave it blank, or root gets disabled!)
  9.  Full name: anything
  10.  Username: jduque-n (username)
  11.  User password: Anything (as long as you remember it or note it down)
  12.  Time zone: Lisbon (or Paris, Warsaw, etc...)

  Stop at Partition disks. We'll continue on Chapter 3.

## 3. Partitioning: encrypted LVM

The installer counts in decimal GB, lsblk in binary GiB, so sizes are typed converted (10.7G in the installer = 10G in lsblk).

Real partitions:

1.  Partitioning method: Manual
2.  Select disk sda → Yes, create an empty partition table
3.  FREE SPACE → new partition: 525M, Primary, Beginning, Ext4, mount point /boot
4.  Remaining FREE SPACE → new partition: max, Logical, DO NOT MOUNT!

Encryption configuration:
6.  Configure encrypted volumes → Yes → Create encrypted volumes → select /dev/sda5 → Finish
7.  Erase data: Yes (or Cancel to skip on a new disk). Doesn't matter anyways, it's empty from the start.
8.  Encryption passphrase, twice

LVM:

8.  Configure the Logical Volume Manager → Yes
9.  Create volume group LVMGroup on /dev/mapper/sda5_crypt
10.  Create 7 logical volumes in LVMGroup:

| Name | Size assigned | Use as | Mount point |
| :---- | :---- | :---- | :---- |
| root | 10.7G | Ext4 | / (exactly like that) |
| swap | 2.5G | swap area | none (_) [make sure there's nothing on the box, period!)|
| home | 5.4G	| Ext4 | /home |
| var |	3.2G | Ext4 | /var |
| srv |	3.2G | Ext4 | /srv |
| tmp	| 3.2G | Ext4 |	/tmp |
| var-log |	remaining (approx. 4.3G on my end, but check on yours) | Ext4 |	Enter it manually: /var/log |

12.  Finish LVM, then set each volume’s “Use as” and mount point (its #1 line) as in the table
13.  Finish partitioning and write changes to disk → Yes

## 4. Finishing the install and first checks

1.  Scan extra installation media: No
2.  Package manager mirror: Your country → deb.debian.org, no proxy
3.  Package usage survey: No
4.  Software selection: untick the desktop environment and GNOME, untick SSH server (installed later), keep standard system utilities
5.  Install GRUB on the primary drive: Yes → /dev/sda
6.  Installation complete → Continue (the VM reboots)

After reboot: type the encryption passphrase, log in as jduque-n (username), then check the layout:
```bash
lsblk
```
Should look identical to the image of the partitions in the Description chapter!

Update the system (as root via su - until sudo is installed, chapter 6):

```bash
apt update
apt upgrade
```

## 5. Hostname
The hostname must be the login followed by 42: username42.

```bash
sudo hostnamectl set-hostname username42
sudo nano /etc/hosts
```

In /etc/hosts, set the 127.0.1.1 line to:
```bash
127.0.1.1       username42
```

Check, then reboot so the login prompt shows the new name:
```bash
cat /etc/hostname
cat /etc/hosts
sudo reboot
```
(Before sudo exists, run the same commands as root after su -, without sudo.)

## 6. sudo, groups and strict sudo rules

**Install sudo and set up the groups (as root: su -)**:
```bash
apt update
apt install sudo
usermod -aG sudo username
groupadd user42
usermod -aG user42 username
groups username
```
**Log out and back in (exit twice), then test**:
```bash
sudo whoami
getent group sudo user42
```

- whoami prints root; both groups should list username.

**Setting up password strict sudo rules**:
```bash
sudo mkdir -p /var/log/sudo
sudo visudo -f /etc/sudoers.d/sudo_config
```

**Contents of /etc/sudoers.d/sudo_config**:
```bash
Defaults	passwd_tries=3
Defaults	badpass_message="Wrong password, try again!"
Defaults	logfile="/var/log/sudo/sudo.log"
Defaults	log_input
Defaults	log_output
Defaults	iolog_dir="/var/log/sudo"
Defaults	requiretty
Defaults	secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"
```

**Testing if the configurations were accepted**:
```bash
sudo -k
sudo whoami
sudo cat /var/log/sudo/sudo.log
sudo sudoreplay -d /var/log/sudo -l
```

- Three wrong password prompts should show the custom message, then sudo stops; the log lists each command then stores it in the folder.

## 7. SSH on port 4242

Now it's time to regiter our SSH for the host and the guest access points:
```bash
sudo apt install openssh-server
sudo nano /etc/ssh/sshd_config
```

- In sshd_config, uncomment and change (remove the #):
```bash
Port 4242
PermitRootLogin no
```

- Restart the terminal to apply changes:
```bash
sudo systemctl restart ssh
sudo systemctl status ssh --no-pager
sudo grep -E "^Port|^PermitRootLogin" /etc/ssh/sshd_config
```

- If successful, config status should show ```active (running)``` and ```Server listening on 0.0.0.0 port 4242```.

**VirtualBox port forwarding (Settings → Network → Adapter 1 (NAT) → Advanced → Port Forwarding)**:

- The window should look like this (ignore the other rules already in place, that's from my completed project):

<p>
  <img src="born_images/port_setting_window.png" alt="Partition layout" width="600">
</p>

- To include a new rule, right-click on the open window and select "Add new rule"". Copy the following settings:

| Name | Protocol |	Host port |	Guest port |
| :--- | :--- | :--- | :--- |
| ssh | TCP | 4241 | 4242 |

- Note: As mentioned, we use two different numbers for host and guest to avoid possible crashes associated with access. To make it easier, just subtract 1 to the host port number, makes it easier to remember.

**Connect from Windows (PowerShell)**:
```bash
ssh jduque-n@localhost -p 4241
ssh root@localhost -p 4241
```

- The first logs in; the second must answer ```Permission denied```. As we stated in the beginning of the project, root access should be actively disencouraged to avoid errors that become system-wide.

## 8. UFW firewall

Now we'll proceed with the installation of our respective firewall, which is for this project, UFW:
```bash
sudo apt install ufw
sudo ufw enable
sudo ufw allow 4242
sudo ufw status verbose
```

- What's to be expected: Status: active, default deny (incoming), allow (outgoing), rules for 4242 and 4242 (v6) only (plus 80 once the bonus is installed, chapter 12).

- Here's an illustration of what to expect (ignore the 80 port rule):

<p>
  <img src="born_images/server_port_status.png" alt="Partition layout" width="600">
</p>

- Now to introduce a practice to test how rules can be altered from the terminal: add and delete a rule;
```bash
sudo ufw allow 8080
sudo ufw status numbered
sudo ufw delete allow 8080
```

- The delete and allow 8080 commands removes both the IPv4 and IPv6 rules at once. Deleting by number (sudo ufw delete 3) removes one rule at a time, and the numbers shift after each delete.

From this point in the project, you can now work on a remote SSH session (which is bery helpful because you can't copy-paste commands onto the terminal from Debian directly), in my case I decided to work from a PowerShell terminal. With SSH listening on 4242, the port forwarded and the UFW allowing it, open a remote SSH session with this command: ```ssh username@localhost -p 4241``` (host number, not guest), and run the remaining chapters from there (copy-paste works now!). Chapters 1 to 8 can only be done in the VirtualBox window, until the firewall is configured.

## 9. Password policy

**Aging (future users)**:

We then proceed with adding aging restrictions to any future passwords, by telling howl ong to the passwords last until having to be replaced, a minimum of days they can't be altered after assigning, and when a certain number of days are left to alter does it send a warning message to do so. First, we open the file:

```bash
sudo nano /etc/login.defs
```

When the file opens, you'll see a lot of writing already done for many other settings. Find the following section lower on the file and add the following 3 lines:

```bash
PASS_MAX_DAYS	30
PASS_MIN_DAYS	2
PASS_WARN_AGE	7
```

Make sure they are not left commmente with #! Like this:
<p>
  <img src="born_images/login_password_aging.png" alt="Partition layout" width="600">
</p>

However, these alterations only work for users that are created from this point forward, so we need to apply those rules to existing users.

**Aging (existing users)**:

To apply those rules directly from the terminal, use the following commands:
```bash
sudo chage -M 30 -m 2 -W 7 jduque-n
sudo chage -M 30 -m 2 -W 7 root
sudo chage -l jduque-n
sudo chage -l root
```

It they work well, the chage -l command should give something like this to any of the 2 existing users:
<p>
  <img src="born_images/chage_-l_status.png" alt="Partition layout" width="600">
</p>


**Strength**:

Now, we define the rules for a strong password acceptance. First, we need to install the necessary module:

```bash
sudo apt install libpam-pwquality
sudo nano /etc/pam.d/common-password
```

With the file open, we must introduce all the configrations in common-password, replace the existing pam_pwquality.so line with this one:

```bash
password	requisite			pam_pwquality.so retry=3 minlen=10 ucredit=-1 lcredit=-1 dcredit=-1 maxrepeat=3 reject_username difok=7 enforce_for_root
```

To confirm if both password aging and strength alterations were placed on their files:
```bash
grep "^PASS_" /etc/login.defs
grep pwquality /etc/pam.d/common-password
```

Now lets try changing both passwords for the user and root, to see if the warnings come into place when prompted (required after configuring the policy):
```bash
passwd
sudo passwd root
```

Weak passwords are refused with a reason (BAD PASSWORD: ...).

## 10. AppArmor

Debian installs and enables AppArmor by default. Nothing to install, this only check that it runs at startup:
```bash
sudo aa-status
systemctl is-enabled apparmor
```

## 11. monitoring.sh and cron (crontab)


Now we enter a very important part of the project, which is to write a script that is broascasted every 10 minutes to the VirtualBox console window. The subject im particular requests that the following information is displayed:

• The architecture of your operating system and its kernel version.

• The number of physical processors.

• The number of virtual processors.

• The currently available RAM on your server and its utilization rate as a percentage.

• The currently available storage on your server and its utilization rate as a percentage.

• The current CPU utilization rate as a percentage.

• The date and time of the last reboot.

• Whether LVM is active or not.

• The number of active connections.

• The number of users using the server.

• The IPv4 address of your server and its MAC (Media Access Control) address.

• The number of commands executed with the sudo program.

To that end, we must create a file that holds all the necessary information, named monitoring.sh:
```bash
sudo nano /usr/local/bin/monitoring.sh
```

After the file is created and open (on the same command), we must edit all the parts that allow for the system to fetch the necessary information to showcase to users. For the sake of simplicity, I'll simply illustrate the contents of my monitoring.sh file, and allow anyone trying to replicate the project to edit as you wish, there could be better commands to request that information than the ones here, so feel free to experiment and see ifyou can improve on the file itself. Here's my monitoring.sh:

<p>
  <img src="born_images/monitoring_file.png" alt="Partition layout" width="600">
</p>

Before the Debian 13 version was launched, the ```wall``` utility used to find sessions through utmp file, but now it finds them using systemd-logind, which misses remote SSH terminals, so only the VirtualBox console can read it, but not other terminals. In order to work around it, a function was added to the end of the monitoring.sh file:

```bash
wall "$msg"
for file in /dev/pts/[0-9]*; do
	[ "$file" = "$(tty)" ] && continue
	echo "$msg" | sed 's/$/\r/' > "$file" 2>/dev/null
done
```

- **How does it work**:
  -```wall "$msg"```: Broadcasts the report the normal way. On Debian 13 that reaches the console only. Kept because it's what the subject asks for, and it covers tty1.

  -```for file in /dev/pts/[0-9]*; do"```: Every SSH session gets a pseudo-terminal, which Linux represents as a file: /dev/pts/0, /dev/pts/1... The pattern [0-9]* matches every name starting with a digit, which is all the open terminals. It skips /dev/pts/ptmx, a special control file that isn't a terminal. The loop repeats the next lines once for each terminal, putting its path in $file.

  -```[ "$file" = "$(tty)" ] && continue"```: $(tty) is the terminal running the script right now; [ ... = ... ] tests whether the two paths are equal; && continue: if they are, skip to the next terminal; Why is this part important? R: When you run the script with sudo from PowerShell, wall already prints the message in your own terminal. Without this line you'd get it twice. Under cron there's no terminal, so tty prints "not a tty", which never matches, and every terminal gets the message;

  -```echo "$msg" | sed 's/$/\r/' > "$file" 2>/dev/null"```: echo "$msg" outputs the report; | sed 's/$/\r/' adds a carriage return (\r, "go back to the start of the line") at the end of every line ($). Without it, the lines come out as a staircase, each one starting where the previous one ended, because that terminal only moves down on a newline and doesn't go back to the left; > "$file" writes the result into the terminal file, which makes it appear on that person's screen. Only root can write into other users' terminals, which is why cron runs it as root; 2>/dev/null throws away error messages, for example if a session closed while the loop was running

  -```done"```: Ends the whole loop

So after calling wall, the script follows the entire loop and writes the message directly into each /dev/pts terminal file, skipping its own and adding carriage returns so the lines display. correctly. Afterwards, we must confirm that the file is executable, by executing these commands:

```bash
sudo chmod +x /usr/local/bin/monitoring.sh
sudo /usr/local/bin/monitoring.sh
```

If it works properly, you should get the following broadcast on your VirtualBox console:

<p>
  <img src="born_images/broadcast_message.png" alt="Partition layout" width="600">
</p>

After saving and closing the file, we have To broadcast it periodically, so to make the script executable and scheduled, we wrote a set of instructions on the cron's crontab file. cron is a daemon that runs in the background while the VM is on. By the smallest periodicity allowed, it runs every minute, checks the crontab and runs whatever is due, so the script runs at every boot and every 10 minutes as according to the subject guidelines.

First, we must edit the crontab file, to introduce a periodic broadcast:

```bash
sudo crontab -u root -e
```

Add the following lines at the bottom of the file:

```bash
@reboot /usr/local/bin/monitoring.sh
*/10 * * * * /usr/local/bin/monitoring.sh
```

The whole file should like this at the end:

<p>
  <img src="born_images/crontab_file.png" alt="Partition layout" width="600">
</p>

If you need help understanding what each section signifies, here's a helpful diagram (made using Claude):

<p>
  <img src="born_images/cron_config_explained.png" alt="Partition layout" width="600">
</p>

To check if the crontab is written properly, using terminal commands:

```bash
sudo crontab -u root -l
systemctl is-enabled cron
```

To stop and restart the cron broadcast at will, respectfully:

```bash
sudo systemctl stop cron
sudo systemctl start cron
```

**At this point, the mandatory part of the Vm assembly is over, the next chapters will cover the remaining extra installations to add to oyur system.**

## 12. Bonus: lighttpd and PHP

**Installation of lighttpd**

```bash
sudo apt install lighttpd
sudo ufw allow 80
sudo ufw status
```

In VirtualBox (VM → Settings → Network → Advanced → Port Forwarding), add a rule: protocol TCP, host port 8080, guest port 80. Then open http://localhost:8080 in Windows: lighttpd’s placeholder page appears. You should see the lighttpd's the placeholder page.

**Installation of PHP (never insert the command ```apt install php``` otherwise Apache gets installed as well, which is explicitely forbidden!!!)**

```bash
sudo apt install php-cgi php-mysql
sudo lighty-enable-mod fastcgi fastcgi-php
sudo systemctl restart lighttpd
```

Test the previous link to see if it opens:

```bash
sudo nano /var/www/html/info.php
```

Follow these instructions now:

1. Create ```info.php``` with ```<?php phpinfo(); ?>```
2. Open ```http://localhost:8080/info.php```: you see the PHP Version 8.4 page
3. Delete the file with ```sudo rm /var/www/html/info.php```

It should show a 404 Error after, confirming deletion.

## 13. Bonus: MariaDB

As always, the installation is done on the terminal:

```bash
sudo apt install mariadb-server
sudo mariadb-secure-installation
```

Using -secure-installation hardens a fresh MariaDB: it removes anonymous users and the test database, and blocks remote root login. Root keeps unix_socket authentication, so only the system's root (through sudo) can administer the database.

As you install MariaDB using ```sudo mariadb-secure-installation```, a script pops up with a series of questions. Here are the expected responses to what is asked, and the reason to take them:

| Question | Answer | Reason |
| :--- | :--- | :--- |
| Enter current password for root |	Enter ( leave it blank) | A fresh install has no MariaDB root password. Press enter to let it continue. |
| Switch to unix_socket authentication? | n	| Debian already sets MariaDB's root to log in through unix_socket: it trusts the system's root account, so sudo mariadb works with no separate password to steal. It's already active, so there's nothing to switch. |
| Change the root password? | n | Same reason: root logs in through your system's account, so a MariaDB password isn't needed. |
| Remove anonymous users? |	Y |	MariaDB may have accounts with no name, which anyone could use to connect. This ensures they are deleted. |
| Disallow root login remotely?	| Y | MariaDB's root should only connect from the VM itself, never over the network to avoid security risks. |
| Remove test database? | Y	| It's a demo database named test that every user can access. Not needed to work with. |
| Reload privilege tables now? | Y | Applies all the changes immediately, instead of waiting for a restart. |

**Create the database and its user**
```bash
sudo mariadb
```

This command triggers the MariaDB monitor, which uses SQL language to code. The following instructions are to be followed as written even with uppercase letters. Write the following commands on MariaDB:

```sql
CREATE DATABASE wordpress;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'YourStrongPassword';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
EXIT
```

To check if the database was properly made:
```bash
sudo mariadb -e "SHOW DATABASES;"
``` 

If it worked, it should show something like this:

<p>
  <img src="born_images/mariadb-database.png" alt="Partition layout" width="600">
</p>

wordpress should be in the list. No firewall port should be opened: MariaDB only listens on localhost.

## 14. Bonus: WordPress

To download the compressed archives and unpack the packages for WordPress:

```bash
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
```

It has to be done this way because ```apt``` commands don't work to install WordPress. Afterwards, we have to mode their contents into the document root directory:

```bash
sudo mv /tmp/wordpress/* /var/www/html/
sudo rm /var/www/html/index.lighttpd.html
sudo chown -R www-data:www-data /var/www/html
rm /tmp/latest.tar.gz
```

With the full content of the WordPress files in root, we have to configure the database connection, so that it connects to our MariaDB database:

```bash
cd /var/www/html
sudo cp wp-config-sample.php wp-config.php
sudo nano wp-config.php
```

At this point, a writing file will open, where you'll have to change the value of certain lines to the credentials used to build the MariaDB database. The file should open with this look:

<p>
  <img src="born_images/wordpress_configuration.png" alt="Partition layout" width="600">
</p>

To complete the configuration, you need to change the following values in front of each DB_PROPERTY:

```bash
define( 'DB_NAME', 'wordpress' );
define( 'DB_USER', 'wpuser' );
define( 'DB_PASSWORD', 'your wpuser password' );
define( 'DB_HOST', 'localhost' );
```

Before closing the file, run this command on a second terminal with the same remote SSH access: 

```bash
wget -qO- https://api.wordpress.org/secret-key/1.1/salt/
```

Copy every one of those lines and paste them on top of the ones found on the wp-config.php file (first terminal):

```bash
define('AUTH_KEY',  __);
define('SECURE_AUTH_KEY', __);
define('LOGGED_IN_KEY', __);
define('NONCE_KEY', __);
define('AUTH_SALT', __);
define('SECURE_AUTH_SALT', __);
define('LOGGED_IN_SALT', __);
define('NONCE_SALT', __);
```

Then check the syntax to see if there's no errors on the file:

```bash
php-cgi -l /var/www/html/wp-config.php
```

To end this part, follow the next sequence of actions to activate the server on the WordPress site:
Open ```http://localhost:8080``` → language → fill in site title, admin username and password, email → tick “discourage search engines” (optional, but recommended) → Install WordPress → Log in at ```http://localhost:8080/wp-admin```.

## 15. Bonus: fail2ban

For the very last part of the project's extra modules, we now proceed to install Fail2ban, which protects against spamming attacks. After the instillation, we then open the configuration file in which we'll define how the module will block attacks:

```bash
sudo apt install fail2ban
sudo nano /etc/fail2ban/jail.local
```

Paste these lines onto the file (check the spelling of port, must match the guest port number):

```bash
[sshd]
enabled  = true
port     = 4242
backend  = systemd
maxretry = 3
findtime = 10m
bantime  = 10m
```

Afterwards, save and close the file, then restart the module: 

```bash
sudo systemctl restart fail2ban
sudo systemctl status fail2ban --no-pager
sudo fail2ban-client status sshd
```

The last 2 commands should illustrate something like this:

<p>
  <img src="born_images/fail2ban_status.png" alt="Partition layout" width="600">
</p>

We can then proceed with a ban test (make sure you're logged in on the VirtualBox window first, as a safety net, it's not critical, but you'd have to wait 10 mins to access without the VirtualBox console active):

1.  From PowerShell, ```ssh username@localhost -p 4241``` and type a wrong password 3 times
2.  Try again: the connection is refused
3.  In the VirtualBox window:
```bash
sudo fail2ban-client status sshd
sudo nft list ruleset | grep -B2 -A8 f2b
```
4.  Unban:
```bash
sudo fail2ban-client set sshd unbanip 10.0.2.2
```

## 16. Signature, transfer to 42 and the evaluation cycle:

Freeze the VM on the computer (this method is for the case that the VM was build outside of 42 school computers):
1.  Delete any test users or groups, then write history -c && history -w on the terminal to confirm nothing remains from the log 
2.  ```sudo poweroff```, and wait until it's powered off
3.  Check the Snapshots (view should show only Current State)
4.  In PowerShell, in the VM folder, proceed to generate a set of 40 characters that corresponds to its SHA-1 signature:
```bash
certutil -hashfile Born2BeRoot.vdi sha1
```
This hash string changes if the disk is modified, so by extracting it again proves that the VM wasn't touched after submission.
5.  Note the 40 characters down on a paper or note and copy the whole VM folder to an USB drive (must have exFAT filesystem defaulted, need at least 30 GB for a project of this size)
At 42:
1.  Copy the folder into sgoinfre:
```bash
rsync -ah --progress /path/to/usb/Born2BeRoot ~/sgoinfre/
```
2.  VirtualBox → Machine → Add → Born2BeRoot.vbox (never Import). Don’t start it.
3.  Compute the hash:
```bash
sha1sum Born2BeRoot.vdi
```
4.  Put those 40 characters alone in signature.txt, and confirm with the original signature.
5.  Commit and push signature.txt in to the repository

**Each evaluation (snapshot cycle)**:
Wait for every step to finish before starting the next one:
1.  VM off → take a snapshot
2.  Start the VM, do the evaluation, ```sudo poweroff```
3.  Restore the snapshot (decline saving the current state)
4.  Delete the snapshot
5.  ```sha1sum Born2BeRoot.vdi``` must still match signature.txt
If the hash ever changes, copy the clean folder back from the USB drive.


</details>

<details open>
<summary><h2>Evaluation</h2></summary>
This next section includes several commands to test if the VM can provide all the necessary information about its specifications. Feel free to test them out!
Run these over SSH (or in the VirtualBox window) to confirm everything is in place. Each line says what you should see.

**System**:
```bash
head -n 2 /etc/os-release        # Debian GNU/Linux 13 (trixie)
uname -a                         # kernel and architecture
hostnamectl                      # hostname jduque-n42
dpkg -l | grep -E "xorg|gnome|wayland"   # nothing: no graphical interface
```

**Partitions and encryption**:
```bash
lsblk                            # sda5_crypt and the 7 LVMGroup volumes
sudo cryptsetup status sda5_crypt   # LUKS, active
```

**Users and groups**:
```bash
groups jduque-n                  # includes sudo and user42
getent group sudo user42         # both list jduque-n
getent passwd | awk -F: '$3 >= 1000 && $3 < 60000 {print $1}'   # human users only
```

**sudo**:
```bash
sudo cat /etc/sudoers.d/sudo_config   # the 8 Defaults lines
sudo ls /var/log/sudo                 # sudo.log, seq, 00
sudo tail -n 5 /var/log/sudo/sudo.log # last logged commands
```

**SSH**:
```bash
sudo systemctl status ssh --no-pager  # active (running), port 4242
sudo ss -tlnp | grep ssh              # listening on 4242
sudo grep -E "^Port|^PermitRootLogin" /etc/ssh/sshd_config   # 4242, no
```

Impportant: From PowerShell, ```ssh root@localhost -p 4241``` must be refused!!
**Firewall**:
```bash
sudo ufw status verbose          # active, deny incoming, 4242 and 80 only
systemctl is-enabled ufw         # enabled
```

**Password policy**:
```bash
grep "^PASS_" /etc/login.defs                  # 30, 2, 7
sudo chage -l jduque-n                         # max 30, min 2, warning 7
sudo chage -l root                             # same
grep pwquality /etc/pam.d/common-password      # the strength rules line
```

**AppArmor**:
```bash
sudo aa-status | head -n 3       # module loaded, profiles in enforce mode
systemctl is-enabled apparmor    # enabled
```

**Script and cron**:
```bash
ls -l /usr/local/bin/monitoring.sh   # -rwxr-xr-x (executable)
sudo crontab -u root -l | tail -2    # @reboot and */10 lines
systemctl is-enabled cron            # enabled
sudo /usr/local/bin/monitoring.sh    # prints the 12-line report
```

**Bonus services**:
```bash
dpkg -l | grep -E "apache|nginx"               # nothing: both forbidden
systemctl is-active lighttpd mariadb fail2ban   # active x3
systemctl is-enabled lighttpd mariadb fail2ban  # enabled x3
sudo mariadb -e "SHOW DATABASES;"              # includes wordpress
sudo fail2ban-client status sshd                # the sshd jail
```

In Windows, http://localhost:8080 should show the WordPress site.
After a reboot, confirm that ```sudo ufw status```, ```sudo systemctl is-active ssh lighttpd mariadb fail2ban apparmor``` and ```sudo /usr/local/bin/monitoring.sh``` prove that everything starts on its own.
</details>

<details open>
<summary><h2>Resources</h2></summary>

| Title | Author | Description |
| :---- | :---- | :---- |
| [Born2BeRoot Guide](https://noreply.gitbook.io/born2beroot) | Unknown | A step-by-step detailed guide through creating and configuring your first server using VirtualBox and Debian. |
| [Kernel in Operating System](https://www.geeksforgeeks.org/operating-systems/kernel-in-operating-system/) | [GeeksforGeeks](https://www.geeksforgeeks.org/) | Giving an idea where kernel is placed when mounting an OS |
| [Debian: Chapter 1. Definitions and overview](https://www.debian.org/doc/manuals/debian-faq/basic-defs.en.html) | [Debian OS](https://www.debian.org/) | General explanation about the Debian OS |
| [What is a hypervisor?](https://www.redhat.com/en/topics/virtualization/what-is-a-hypervisor) | Ret Hat | Basis of hypervisors and Type 1 and Type 2 hypervisors |
| [What is SSH? Secure Shell (SSH) protocol](https://www.cloudflare.com/learning/access-management/what-is-ssh/) | Cloudware | Intro to Secure Shell Protocol. |
| [About Logical Volume Management (LVM)](https://ubuntu.com/server/docs/explanation/storage/about-lvm/) | [Ubuntu Server](https://ubuntu.com/server) | Explained what LVM is and what is it made of in theory |
| [SHA-1 Hash basics](https://www.geeksforgeeks.org/java/sha-1-hash-in-java/) | [GeeksforGeeks](https://www.geeksforgeeks.org/) | Explains the basics of Secure Hash Algorithm 1 |
| [UFW: Basics and Installation](https://wiki.ubuntu.com/UFW) | [Ubuntu Wiki](https://wiki.ubuntu.com/) | Instructions on how to install and configure UFW on the VM |
| [Configure AppArmor and fix a denial](https://apparmor.net/monitoring/configure-and-fix-denial/) | [AppArmor](https://apparmor.net/) | To install and configure AppArmor |
| [lightpd: FAQ](https://redmine.lighttpd.net/projects/lighttpd/wiki/FrequentlyAskedQuestions) | [lighttpd](https://www.lighttpd.net/) | Helped me understand how lighttpd works, and also to get the logo to put on the shield.io badges on the start of the page |
| [MariaDB Documentation Guides](https://mariadb.org/documentation/) | [MariaDB Foundation](https://mariadb.org/) | Helped me install, configure and explain how MariaDB works, and provided me with the logo to put on the badge |
| [Fail2ban installation page](https://github.com/fail2ban/fail2ban) | [List of contributing authors](https://github.com/fail2ban/fail2ban/blob/master/THANKS) | To install Fail2ban and to understand how it works |
| [To install PHP without Apache](https://github.com/php/php-src/blob/master/README.md) | [PHP](https://www.php.net/) | Install PHP and avoid including Apache during installation |
| [How to install WordPress](https://developer.wordpress.org/advanced-administration/before-install/howto-install/) | [WordPress](https://wordpress.org/) | Instructions on how to install WordPress through the console |
| [wall(1) — Linux manual page](https://man7.org/linux/man-pages/man1/wall.1.html) | [Michael Kerrisk](https://man7.org/index.html | Explain what ```wall``` is how does ti broadcast to all users in the OS |

### AI use disclosure

I used Claude (Anthropic, paid version) to help understand system architecture, how to write on the Debian OS console, and to review all the subjects explored, as explained in this READ.me. A more detailed set of actions is described below:

- understand the LVM concepts (Physical Volumes, Volume Groups and Logical Volumes), how they are shown in the OS, how to see them.
- helped me find the information to fill in the discussion topics: Debian vs Rocky Linux; apt vs aptitude; AppArmor vs SELinux; UFW vs firewalld; VirtualBox vs UTM
- understand why the host and guest acccess points in the SSH should not have the same value (4241, 4242; 8080, 80);
- provided me with the necessary knowledge on how to elaborate my monitoring.sh script
- help me list all the necessary concepts to learn about this project
- proofread and structure this README.
- help me prepare for my evaluation defense

To be absolutely frank, without having an AI aid, I could not have succeeded troubleshoot some of the more problematic steps, such as configuring a WordPress website 

<p align="right"><a href="#-summary">⬆ back to summary</a></p>
</details>

---

<p align="left">
  Developed by <a href="https://github.com/jduquefernandes">José Maria Fernandes</a>
</p>
	
</details>
