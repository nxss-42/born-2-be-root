*This project has been created as part of the 42 curriculum by nechmmak.*

# Born2beRoot

## Description

Born2beRoot is a system administration project: set up a minimal, secure Linux server
inside a virtual machine, without any graphical interface. The goal is to understand how
an operating system is installed, partitioned, secured and monitored.

The machine (`nechmmak42`) runs Debian 13 (trixie, arm64) in UTM and provides:
- an encrypted disk with LVM,
- a strict sudo and password policy,
- an SSH server reachable only on port 4242 (root login disabled),
- a UFW firewall with only port 4242 open (plus port 80 for the WordPress bonus),
- a `monitoring.sh` script that broadcasts system information every 10 minutes.

## Instructions

The VM runs in UTM on a MacBook (Apple Silicon). Two terminals are used:
- the **UTM serial console** (small window opened by UTM), only to type the disk
  encryption passphrase at boot;
- the **macOS Terminal**, connected to the VM through SSH, for every other command
  (copy-paste works there, unlike in the UTM window).

1. Open UTM and start the `nechmmak42` virtual machine (20 GB disk).
2. Type the disk encryption passphrase in the UTM serial console.
3. In the macOS Terminal: `ssh -p 4242 nechmmak@<vm_ip>`
   (`hostname -I` in the VM gives the IP, e.g. `192.168.64.5`).
   Use `sudo <command>` for admin commands, or `su -` to become root (`exit` to leave).
4. The monitoring script runs at boot (`@reboot`) and every 10 minutes (root crontab:
   `sudo crontab -l`). Run it manually with `sudo /usr/local/bin/monitoring.sh`.
5. Signature: the VM disk image is stored by UTM on the Mac in
   `~/Library/Containers/com.utmapp.UTM/Data/Documents/nechmmak42.utm/Data/`
   (`nechmmak42.utm` is the VM package, `Data/` holds the `.qcow2` virtual disk).
   With the VM shut down, in the macOS Terminal:
   `shasum ~/Library/Containers/com.utmapp.UTM/Data/Documents/nechmmak42.utm/Data/*.qcow2`
   It must match `signature.txt`. Starting the VM changes it: evaluate a clone.

## Checks

Useful commands to verify the setup (inside the VM, through `ssh -p 4242`):

| What | Command |
|---|---|
| Operating system | `cat /etc/os-release` (or `hostnamectl`) |
| No graphical environment | `systemctl get-default` → `multi-user.target` |
| AppArmor | `sudo aa-status` |
| UFW and SSH services | `sudo systemctl status ufw ssh` |
| Firewall rules (only 4242) | `sudo ufw status numbered` |
| SSH port | `sudo ss -tunlp \| grep ssh` |
| User groups | `groups nechmmak` |
| Hostname | `hostname` |
| Partitions | `lsblk` |
| Password policy | `sudo chage -l nechmmak` and `cat /etc/security/pwquality.conf` |
| sudo rules and logs | `sudo cat /etc/sudoers.d/42` and `sudo tail /var/log/sudo/sudo.log` |
| Monitoring schedule | `sudo crontab -l` |

## Project description

### Choice of operating system
Debian was chosen: it is recommended by the subject, very stable, well documented and
easy to set up as a server. Its drawback is older (but well tested) package versions.

### Design choices
- **Partitioning** (bonus layout, manual install on a 20 GB disk): `/boot/efi` (vda1) and `/boot`
  (vda2) stay in clear (the bootloader must read them); everything else lives in an encrypted
  LUKS volume (`vda3_crypt`) holding the LVM volume group `LVMGroup` with 7 logical volumes:
  `root` /, `swap`, `home` /home, `var` /var, `srv` /srv, `tmp` /tmp, `var-log` /var/log.
  Separating /var/log, /var and /tmp means growing logs or temporary files cannot fill `/`.
- **Users**: user `nechmmak` belongs to the `sudo` and `user42` groups. Root login over SSH is forbidden.
- **Sudo policy** (`/etc/sudoers.d/42`): 3 attempts max, custom error message,
  every command (input and output) logged in `/var/log/sudo`, TTY required, restricted `secure_path`.
- **Password policy**: expiration every 30 days, 2 days minimum between changes, warning 7 days
  before (`/etc/login.defs` + `chage`). Strength enforced by `libpam-pwquality`: 10 characters
  minimum, at least one uppercase letter, one lowercase letter and one digit, no more than
  3 identical consecutive characters, no username, 7 characters different from the old password
  (rules also applied to root, except the last one).
- **Services**: OpenSSH (port 4242), UFW, cron, AppArmor (enabled by default on Debian).
  Bonus: lighttpd, MariaDB, PHP (WordPress) and fail2ban.

### Debian vs Rocky Linux
| | Debian | Rocky Linux |
|---|---|---|
| Origin | Community project | Rebuild of Red Hat Enterprise Linux |
| Packages | `apt` / `.deb` | `dnf` / `.rpm` |
| Strengths | Simple, huge package base, great docs | Enterprise compatibility (RHEL), long support |
| Weaknesses | Older package versions | More complex setup (SELinux, firewalld) |

### AppArmor vs SELinux
Both are Mandatory Access Control systems: they limit what each program may do, even as root.
- **AppArmor** (Debian): rules are based on file paths, profiles are simpler to read and write.
- **SELinux** (Rocky): rules are based on labels attached to every file and process; more
  powerful and fine-grained, but much harder to configure.

### UFW vs firewalld
- **UFW** ("Uncomplicated Firewall", Debian): simple commands (`ufw allow 4242`) on top of netfilter.
- **firewalld** (Rocky): based on zones and services, can change rules without restart; more
  flexible but more verbose.

### VirtualBox vs UTM
- **VirtualBox**: free, cross-platform hypervisor, mainly for x86 machines.
- **UTM**: macOS hypervisor based on QEMU and Apple's virtualization framework; it runs
  natively on Apple Silicon (ARM). Used here because the host is an M-series MacBook.

## Bonus

- **Partitions**: the 7 encrypted LVM volumes listed above (`lsblk`).
- **WordPress** at `http://<vm_ip>/wordpress`, served only by the required stack:
  - **lighttpd**: lightweight web server (PHP run through FastCGI with `php-cgi`);
  - **MariaDB**: database `wordpress`, used by a dedicated user `wpuser` with rights on that database only;
  - **PHP**: language WordPress is written in (`php-mysql`, `php-xml`).
  - UFW also allows port **80** (HTTP) for the website.
- **Service of my choice: fail2ban.** It watches the SSH log and bans for 10 minutes any IP that fails
  to log in 3 times (`/etc/fail2ban/jail.local`, jail `sshd`, port 4242). Why it is useful: the server
  is reachable over SSH, so it is the main target of brute-force attacks; fail2ban stops them
  automatically, which completes the strong password policy. Check: `sudo fail2ban-client status sshd`.

## Resources

- Debian installation guide (arm64): https://www.debian.org/releases/stable/arm64/
- Debian wiki – sudo, UFW, SSH: https://wiki.debian.org/
- `man sudoers`, `man login.defs`, `man pam_pwquality`, `man ufw`, `man sshd_config`, `man crontab`, `man wall`
- UTM documentation: https://docs.getutm.app/
