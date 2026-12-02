# Test Environment — Omarchy QA Testing

## 1. Environment Overview

Testing is performed inside a dedicated virtual machine using QEMU/KVM on a Linux Mint host.

This configuration enables independent testing of stable releases and release candidates while maintaining separation from the host operating system.

## 2. Host Environment

| Component | Specification |
|---|---|
| Operating system | Linux Mint 22.1 |
| Laptop | Lenovo Y520-15IKBN |
| Processor | Intel Core i7-7700HQ @ 2.80 GHz |
| Physical CPU cores | 4 |
| Logical CPUs | 8 |
| RAM | 16 GB |
| Storage | 234 GiB root filesystem |
| Hardware virtualization | Intel VT-x |
| Hypervisor | QEMU/KVM |
| Virtual machine manager | virt-manager |
| Libvirt version | 10.0.0 |

## 3. Virtual Machine Configuration

| Component | Configuration |
|---|---|
| VM name | omarchy-stable |
| Architecture | x86_64 |
| Virtual CPUs | 4 |
| RAM | 6144 MiB |
| Virtual disk capacity | 60 GiB |
| Disk format | QCOW2 |
| Disk allocation | Dynamic |
| Chipset | Q35 |
| Firmware | UEFI |
| Virtual Secure Boot | Disabled |
| Display protocol | SPICE |
| Video controller | Virtio |
| 3D acceleration | Enabled |
| OpenGL | Enabled |
| Network | NAT |
| Disk encryption | Enabled |

## 4. Tested Software Versions

| Component | Stable baseline | Release candidate |
|---|---|---|
| Omarchy | 4.5.0-3 | 4.6.0rc1-2 |
| Release channel | Stable | RC |
| Linux kernel | 7.2.15-1-omarchy | 7.3.6-1-omarchy |
| Hyprland | 0.56.2 | 0.57.2 |
| Folio | Not tested | 0.7.5-2 |
| Browser | Not recorded | Google Chrome 158.0.8127.88 |
| Release validation date | 2026-11-26 | 2026-11-27 |
| Folio exploratory testing dates | N/A | 2026-12-01 and 2026-12-02 |

## 5. Virtual Display Configuration

The following display configuration was recorded during stable baseline testing:

| Component | Value |
|---|---|
| Monitor identifier | Virtual-1 |
| Display device | QEMU Monitor |
| Resolution | 1280 × 800 |
| Refresh rate | Approximately 75 Hz |
| Display scale | 1 |
| Monitor count | 1 |

## 6. Recovery Snapshots

| Snapshot | Version | Created | Restoration verified |
|---|---|---|---|
| baseline-stable-4.5.0-clean | 4.5.0-3 | 2026-11-26 | Yes |
| baseline-rc-4.6.0rc1-2 | 4.6.0rc1-2 | 2026-11-27 | Not yet tested |

The stable snapshot was successfully restored and verified by creating a temporary test file after snapshot creation and confirming its absence following restoration.

Snapshots are used as recovery points and do not replace independent backups.

## 7. Environment Verification Commands

The following commands are used inside Omarchy to collect environment information and verify system health.

```bash
omarchy version
omarchy channel current
uname -r
hyprctl version
hyprctl monitors
df -h /
systemctl --failed
systemctl --user --failed
journalctl -b -p err --no-pager
```

The following commands are used on the Linux Mint host to verify virtualization capabilities and available storage.

```bash
virt-host-validate qemu
virsh --version
df -h /
```

## 8. Security and Data Management

- Testing is conducted using a dedicated local guest account.
- Personal credentials and sensitive files are excluded from testing activities.
- Test documentation is maintained outside the virtual machine.
- Screenshots and logs are reviewed for sensitive information before publication.
- Recovery snapshots are maintained before potentially disruptive testing.

## 9. Environment Limitations

Virtualized testing may produce behaviour that differs from installation on physical hardware.

The current environment is not suitable for reliably validating:

- Physical GPU compatibility
- Physical multi-monitor configurations
- Battery management
- Physical Wi-Fi and Bluetooth compatibility
- Hardware-level performance
- Hardware-specific power management

Potential virtualization-related issues are investigated before being classified as Omarchy defects.

## 10. Environment Maintenance

Environment specifications are updated whenever relevant hardware, software, release channels or virtual machine configurations change.

## 11. Environment Configuration Changes

### 2026-12-02 — Macedonian Keyboard Layout

- **Reason:** Support Unicode and Cyrillic filename testing in Folio.
- **Configuration file:** `~/.config/hypr/input.lua`
- **Previous keyboard layout:** US (`us`)
- **Updated keyboard layouts:** US and Macedonian (`us,mk`)
- **Layout switching shortcut:** Left Alt + Right Alt
- **Configuration backup:** `~/.config/hypr/input.lua.bak`
- **Baseline snapshots:** Unchanged.
- **Classification:** Test environment configuration change, not a software defect.

### 2026-12-02 — Host Mouse Shortcut Interference

- **Affected functionality:** Individual item selection using Alt + Click in Folio.
- **Initial behaviour:** Inconsistent selection of multiple individual items.
- **Investigation:** Linux Mint Cinnamon was configured to use Alt as its window manipulation modifier.
- **Isolation method:** Temporarily disabled the host mouse modifier using `gsettings`.
- **Retest result:** Alt + Click selection and deselection worked correctly.
- **Related test cases:** FO-029 and FO-030.
- **Environment restoration:** Original Linux Mint configuration restored after testing.
- **Classification:** Host environment interference; no Folio defect confirmed.