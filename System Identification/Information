# Linux Security Audit and Hardening

## Project Log — 17 December 2026

### 1. System Identification

Established the initial system baseline using `cat /etc/os-release`, `uname -r` and `uname -m`.

- Operating system: Linux Mint 22.2 (Zara)
- Kernel: 7.0.0-38-generic
- Architecture: x86_64

### 2. Network Port Investigation

Used `ss -lntu` and `sudo ss -lntup` to identify listening sockets and associated processes.

Identified services relating to DNS, printing, network discovery, Steam and Firefox. Investigated the differences between loopback and network-facing sockets.

### 3. Firewall Assessment

Examined UFW, nftables and legacy IPv4/IPv6 firewall configurations.

Identified a lack of restrictive host-level firewall rules as a potential security weakness requiring remediation.

### 4. Baseline Security Audit

Installed Lynis 3.0.9 and conducted an automated security assessment using `sudo lynis audit system`.

| Metric | Result |
|---|---:|
| Hardening index | 58/100 |
| Tests performed | 257 |
| Warnings | 3 |
| Suggestions | 51 |

The primary findings concerned vulnerable packages, a pending reboot and inactive firewall rules.

### 5. Vulnerable Package Investigation

Investigated Lynis finding PKGS-7392 and identified three GStreamer packages requiring security updates.

- Installed version: 1.24.2-1ubuntu0.2
- Available version: 1.24.2-1ubuntu0.3

### 6. Security Patch Remediation

Simulated the proposed changes using `sudo apt-get -s upgrade` before installing the updates using `sudo apt-get upgrade`.

Successfully updated all three packages. Verified that no outstanding updates remained using `apt list --upgradable`.

### 7. System Restart and Verification

Investigated Lynis finding KRNL-5830 and identified D-Bus as the package requesting a restart.

Rebooted the system and verified that the running kernel changed to 7.0.0-44-generic and that the reboot requirement had been cleared.

## Current Progress

- [x] System identification
- [x] Network port investigation
- [x] Firewall assessment
- [x] Baseline security audit
- [x] Security patch remediation
- [x] System restart
- [ ] Firewall hardening
- [ ] Further security improvements
- [ ] Final security audit
- [ ] Evaluation and reflection

## AI Usage and Transparency

AI is being used as a supplementary learning tool for technical guidance, research, troubleshooting and documentation.

My objective is to develop independent cybersecurity competence while learning to use AI responsibly and effectively, rather than becoming dependent on it. Implementation and practical testing are undertaken by myself.


**Functional testing:** Verified that normal web browsing and Steam functionality remained operational following firewall activation. No issues were observed during initial testing.

### Follow-up Security Audit

Conducted a second Lynis audit following security patching, system restart and firewall activation.

The hardening index improved from 58 to 61, with all three original summary warnings resolved. The number of tests remained consistent at 257.

Further hardening suggestions remain subject to investigation and suitability for a personal desktop environment.

### Administrative File Permissions

Investigated a Lynis permission warning relating to `/etc/sudoers.d`.

Verified ownership and permissions using `stat` and `ls -l`, and validated configuration syntax using `sudo visudo -c`.

No unauthorised write permissions or syntax errors were identified. Existing permissions were retained.
### Administrator Account Assessment

Reviewed sudo group membership, UID 0 accounts, root password status and administrative privileges.

Confirmed that root was the only local UID 0 account and that its password was locked.

Investigated four passwordless sudo commands and established their association with the Linux Mint driver and update management packages.

Package integrity verification using `dpkg -V` returned no discrepancies. Existing administrative settings were retained.

### Automated Security Maintenance

Reviewed scheduled maintenance tasks using `systemctl list-timers`.

Examined Linux Mint Update Manager service logs using `journalctl` and cross-referenced the results against APT transaction history.

Confirmed successful automated update activity and retained the existing maintenance configuration.

### Storage Encryption Assessment

Examined storage devices and filesystem configurations using `lsblk` and `findmnt`.

No visible block-level encryption or separately encrypted home filesystem was identified.

Recorded this as a potential data-at-rest security risk in the event of physical theft. Encryption remediation was deferred because of the risks associated with modifying an existing system.

## Conclusion

The project successfully identified and remediated all three original Lynis summary warnings, improving the hardening index from 58 to 61.

Additional investigations covered administrative privileges, file integrity, automated maintenance, storage encryption and Secure Boot.

Some recommendations were deliberately deferred to maintain system stability and avoid unnecessary disruption to an everyday personal computer.

The assessment does not guarantee complete system security. It demonstrates a structured approach to identifying, evaluating, remediating and verifying security findings.
