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
- a UFW firewall with only port 4242 open,
- a `monitoring.sh` script that broadcasts system information every 10 minutes.

## Instructions

1. Open UTM and start the `nechmmak42` virtual machine.
2. Enter the disk encryption passphrase at boot (visible in the serial console window).
3. Log in as `nechmmak`, or from the host: `ssh -p 4242 nechmmak@<vm_ip>`
   (`hostname -I` in the VM gives the IP).
4. The monitoring script runs automatically every 10 minutes (root crontab).
   Run it manually with `sudo /usr/local/bin/monitoring.sh`.
5. The disk signature in `signature.txt` is the SHA1 of the VM disk image (`.qcow2`).
   Starting the VM after submission changes it.

## Project description

### Choice of operating system
Debian was chosen: it is recommended by the subject, very stable, well documented and
easy to set up as a server. Its drawback is older (but well tested) package versions.

### Design choices
- **Partitioning**: guided "encrypted LVM" install. `/boot` and `/boot/efi` stay in clear
  (the bootloader must read them); everything else lives in an encrypted LUKS volume
  (`vda4_crypt`) containing an LVM volume group with `root`, `swap` and `home` logical volumes.
- **Users**: user `nechmmak` belongs to the `sudo` and `user42` groups. Root login over SSH is forbidden.
- **Sudo policy** (`/etc/sudoers.d/42`): 3 attempts max, custom error message,
  every command (input and output) logged in `/var/log/sudo`, TTY required, restricted `secure_path`.
- **Password policy**: expiration every 30 days, 2 days minimum between changes, warning 7 days
  before (`/etc/login.defs` + `chage`). Strength enforced by `libpam-pwquality`: 10 characters
  minimum, at least one uppercase letter, one lowercase letter and one digit, no more than
  3 identical consecutive characters, no username, 7 characters different from the old password
  (rules also applied to root, except the last one).
- **Services**: OpenSSH (port 4242), UFW, cron, AppArmor (enabled by default on Debian).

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

## Resources

- Debian installation guide (arm64): https://www.debian.org/releases/stable/arm64/
- Debian wiki – sudo, UFW, SSH: https://wiki.debian.org/
- `man sudoers`, `man login.defs`, `man pam_pwquality`, `man ufw`, `man sshd_config`, `man crontab`, `man wall`
- UTM documentation: https://docs.getutm.app/
