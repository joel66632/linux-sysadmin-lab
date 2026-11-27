# Linux System Administration Lab

Linux server administration lab on Astra Linux 9.7 running in VMware Workstation. The project covers GRUB recovery, SSH hardening, web hosting, storage management, containers, and monitoring.

## Tasks Completed

- **System recovery:** Repaired the GRUB bootloader using a Rocky Linux 9 rescue ISO.
- **SSH hardening:** Configured SSH to listen on a custom port (2222).
- **Web hosting:** Set up Apache with a custom DocumentRoot and tuned the power profile.
- **Storage management:** Added 1 GB of swap and extended an LVM volume from 1 GB to 1.5 GB, mounted at `/mnt/company_data`.
- **Containers:** Built and ran a Podman container from an Astra Linux image, with SSH exposed on host port 4444.
- **Monitoring:** Wrote a Bash script scheduled with cron to run every 2 minutes between 6 PM and 8 PM.

## Tools

Astra Linux, VMware Workstation, Apache, LVM, Podman, cron, Bash

## Files

- `Linux-System-Administration-Lab-Report.pdf`: full lab report with steps and screenshots
