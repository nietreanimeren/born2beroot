*This project has been created as part of the 42 curriculum by mpankrat.*

# Born2beroot

## Description

Born2beroot is a system administration project from the 42 curriculum. Its goal is to introduce virtualization, Linux system administration, security, and server configuration.

The project consists of creating and configuring a virtual machine using VirtualBox or UTM, installing a Linux operating system, and implementing strict security policies.

The main objectives are:

- Understand how virtual machines work.
- Install and configure a Linux operating system.
- Configure partitions using LVM.
- Manage users, groups, and permissions.
- Configure SSH for secure remote access.
- Implement a firewall.
- Apply password and sudo policies.
- Monitor system resources and activity using a Bash script.
- Schedule automated tasks using Cron.

## Operating System Choice

### Debian

I chose Debian as my operating system because of its stability, reliability, and extensive documentation.

Debian is widely used in servers and production environments. It provides a large package repository and uses APT for package management.

**Advantages:**
- Very stable and reliable.
- Large community and extensive documentation.
- APT makes package management straightforward.
- Lightweight installation.
- Strong security support.

**Disadvantages:**
- Packages can be older than those available in other distributions.
- Some newer technologies may take longer to reach stable repositories.
- Certain configurations require manual intervention.

### Debian vs Rocky Linux

| Debian | Rocky Linux |
|---|---|
| Based on the Debian ecosystem | Based on the Red Hat Enterprise Linux ecosystem |
| Uses APT and DEB packages | Uses DNF and RPM packages |
| Uses AppArmor by default | Uses SELinux by default |
| Common in servers and general-purpose systems | Popular in enterprise server environments |
| Large community | Enterprise-oriented compatibility |
| Flexible and lightweight | Strong enterprise conventions |

I chose Debian because of its simplicity, documentation, package management, and suitability for learning Linux system administration.

## System Design Choices

### Virtualization

I used VirtualBox to create and manage the virtual machine.

The virtual machine provides an isolated environment in which the operating system can be installed and configured without modifying the host operating system.

### VirtualBox vs UTM

| VirtualBox | UTM |
|---|---|
| Available on Windows, Linux, and macOS | Primarily designed for macOS |
| Supports hardware virtualization | Uses Apple's virtualization framework where available |
| Broad guest OS compatibility | Supports virtualization and emulation |
| Extensive configuration options | Simple macOS-oriented interface |
| Mature cross-platform ecosystem | Particularly useful on Apple Silicon Macs |

I chose VirtualBox because it offers cross-platform compatibility, extensive configuration options, and is widely used for virtualization.

### Partitioning and LVM

I used Logical Volume Manager (LVM) to organize disk space.

LVM provides flexibility by allowing logical volumes to be resized and managed independently of physical disk partitions.

The partitioning structure separates important system directories and provides swap space.

This approach improves disk management and helps isolate different parts of the filesystem.

### Security Policies

#### Password Policy

Password policies were configured to improve account security.

The configuration includes:
- Minimum password length.
- Uppercase and lowercase requirements.
- Numeric characters.
- Password expiration.
- Minimum number of days between password changes.
- Password history restrictions.

#### SUDO Configuration

Sudo allows authorized users to execute commands with administrator privileges.

The configuration includes:
- Limited authentication attempts.
- Custom password requirements.
- Restricted sudo access.
- Logging of sudo commands.
- Secure sudo configuration using the appropriate configuration directory.

#### User Management

I created a user using my 42 login and added it to the required groups.

The `sudo` group grants administrative privileges, while the `user42` group satisfies the project requirements.

#### SSH

SSH provides secure remote access to the virtual machine.

The configuration includes:
- SSH service enabled.
- SSH listening on port `4242`.
- Root login disabled.

#### Firewall

I configured UFW to control incoming network connections.

Only the required SSH port is allowed, reducing unnecessary network exposure.

### AppArmor vs SELinux

Both AppArmor and SELinux are Linux security modules that enforce mandatory access control (MAC).

| AppArmor | SELinux |
|---|---|
| Uses path-based security profiles | Uses labels and security contexts |
| Generally easier to configure | More complex configuration |
| Commonly enabled by default on Debian | Commonly enabled by default on Rocky Linux |
| Profiles define application permissions | Policies define access rules |
| Easier learning curve | More granular security controls |

I used AppArmor because it is the default mandatory access control system on Debian and provides application-level security through profiles.

### UFW vs firewalld

Both tools manage firewall rules on Linux systems.

| UFW | firewalld |
|---|---|
| Uncomplicated Firewall | Dynamic firewall management |
| Simple command-line interface | Supports zones and services |
| Commonly used on Debian and Ubuntu | Commonly used on Rocky Linux and RHEL |
| Easy to configure | More flexible for complex networks |
| Suitable for straightforward firewall rules | Suitable for more advanced network configurations |

I chose UFW because it is simple to configure and sufficient for the project's firewall requirements.

## Services Installed

### SSH

Provides secure remote access to the virtual machine.

### UFW

Controls network traffic and restricts access to unauthorized ports.

### Sudo

Provides controlled administrative privileges.

### Cron

Schedules recurring tasks, including the monitoring script.

## Instructions

### Requirements

- VirtualBox or UTM.
- Debian ISO image.
- Sufficient disk space and RAM.
- A virtualization-capable computer.

### Installation

1. Download the Debian ISO from the official Debian website.
2. Create a new virtual machine.
3. Configure the allocated memory, CPU, and virtual disk.
4. Start the virtual machine using the Debian ISO.
5. Install Debian using the required partitioning scheme.
6. Configure LVM and the required security policies.
7. Install and configure the required services.
8. Configure SSH, the firewall, users, and sudo.
9. Create the monitoring script.
10. Configure Cron to execute the monitoring script automatically.

### Useful Commands

| Command | Description |
|---|---|
| `uname -a` | Displays system information |
| `lsblk` | Displays block devices and partitions |
| `free -m` | Displays RAM usage |
| `df -h` | Displays disk usage |
| `top` | Displays running processes |
| `hostnamectl` | Displays hostname information |
| `sudo ufw status` | Displays firewall status |
| `sudo systemctl status ssh` | Checks SSH service status |
| `sudo aa-status` | Displays AppArmor status |
| `sudo crontab -l` | Displays scheduled Cron jobs |
| `sudo visudo` | Safely edits sudo configuration |

### Monitoring Script

The `monitoring.sh` script displays information about the virtual machine, including:

- Operating system architecture.
- Kernel version.
- CPU information and usage.
- RAM usage.
- Disk usage.
- Last reboot.
- LVM status.
- Active TCP connections.
- Logged-in users.
- Network information.
- Sudo commands executed.

The script is scheduled using Cron to execute every 10 minutes.

## Resources

### Official Documentation

- [Debian Documentation](https://www.debian.org/doc/)
- [Debian Administrator's Handbook](https://www.debian.org/doc/manuals/debian-handbook/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [OpenSSH Documentation](https://www.openssh.com/manual.html)
- [AppArmor Documentation](https://apparmor.net/)
- [UFW Documentation](https://help.ubuntu.com/community/UFW)
- [LVM Documentation](https://sourceware.org/lvm2/)
- [VirtualBox Documentation](https://www.virtualbox.org/manual/)

### AI Usage

AI tools were used as learning and research assistants during this project.

They were used for:
- Understanding Linux system administration concepts.
- Clarifying differences between Debian and Rocky Linux.
- Comparing AppArmor and SELinux.
- Comparing UFW and firewalld.
- Understanding virtualization technologies.
- Improving the organization and explanations in this README.
- Troubleshooting configuration questions and understanding command behavior.

AI-generated information was reviewed and adapted to the actual configuration of the virtual machine. The implementation and verification of the project were performed by the student.

## Author

Rivers Pankratov
