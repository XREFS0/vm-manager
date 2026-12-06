<p align="center">
  <img src="assets/banner.svg" alt="XREFS0 — Multi-VM Manager" width="100%">
</p>

<p align="center">
  <b>PROVISION · OPERATE · MONITOR — QEMU VIRTUAL MACHINES FROM ONE TERMINAL SURFACE</b>
</p>

<p align="center">
  <a href="#overview">OVERVIEW</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="#variants">VARIANTS</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="#capabilities">CAPABILITIES</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="#supported-images">IMAGES</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="#quick-start">QUICK START</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="#security">SECURITY</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="#connect">CONNECT</a>
</p>

---

## OVERVIEW

**XREFS0 VM Manager** is a zero-dependency control surface for QEMU on Linux. It bootstraps official cloud images with cloud-init, then gives you a complete machine lifecycle console — create, boot, inspect, reconfigure, resize, monitor, destroy — without dashboards, daemons, or external APIs.

Every virtual machine lives in its own directory under `~/vms`, fully described by a plain-text config. One script, one terminal, full control.

---

## VARIANTS

| FILE | ACCELERATION | NETWORK | DEPLOY WHEN |
| --- | --- | --- | --- |
| `vm-manager.sh` | KVM · `-cpu host` | user-mode NAT | **Default.** Maximum speed, isolated network, SSH via forwarded port |
| `vm-manager-tap.sh` | KVM · `-cpu host` | TAP bridge (`tap0`) | The VM must sit on a real L2/bridge network |
| `vm-manager-nokvm.sh` | TCG · `-cpu qemu64` | user-mode NAT | Host has no hardware virtualization (nested / emulated) |

---

## CAPABILITIES

| ACTION | WHAT IT DOES |
| --- | --- |
| **CREATE** | Pick from 8 official cloud images, size the disk, build the cloud-init seed, boot immediately |
| **START / STOP** | Clean process control with PID tracking and state awareness |
| **INFO** | Full machine record — compute, disk, network, credentials, live state |
| **EDIT** | Change hostname, user, password, or SSH port on the fly (seed rebuilt, disk preserved) |
| **RESIZE** | Grow the qcow2 disk in place, no rebuild |
| **PERFORMANCE** | Live CPU / RAM / disk profile of the running QEMU process |
| **DELETE** | Removes the VM, its disk, seed image, and configuration |

---

## SUPPORTED IMAGES

| DISTRO | RELEASE | DEFAULT USER | DISK FORMAT |
| --- | --- | --- | --- |
| Ubuntu | 22.04 LTS (jammy) | `ubuntu` | qcow2 |
| Ubuntu | 24.04 LTS (noble) | `ubuntu` | qcow2 |
| Debian | 11 (bullseye) | `debian` | qcow2 |
| Debian | 12 (bookworm) | `debian` | qcow2 |
| Fedora | 40 (Cloud) | `fedora` | qcow2 |
| CentOS Stream | 9 | `centos` | qcow2 |
| AlmaLinux | 9 | `alma` | qcow2 |
| Rocky Linux | 9 | `rocky` | qcow2 |

---

## QUICK START

```bash
# 1 — get the script
git clone https://github.com/XREFS0/<repo>.git
cd <repo>

# 2 — make it executable
chmod +x vm-manager.sh

# 3 — launch the console
sudo ./vm-manager.sh
```

Machines are stored in `~/vms` by default. Override with an environment variable:

```bash
VM_DIR=/srv/machines sudo ./vm-manager.sh
```

---

## REQUIREMENTS

| DEPENDENCY | PURPOSE |
| --- | --- |
| Linux + bash ≥ 4 | runtime |
| `qemu-system-x86_64`, `qemu-img` | hypervisor + disk tooling |
| `cloud-localds` (`cloud-image-utils`) | cloud-init seed ISO |
| `wget` | image download |
| `openssl` | password hashing |
| `/dev/kvm` | hardware acceleration (KVM variants only) |

```bash
sudo apt install qemu-system qemu-utils cloud-image-utils wget openssl
sudo usermod -aG kvm "$USER"
```

---

## SECURITY

> **Change the default password before exposing the VM.**

- The default guest password equals the distro name (`ubuntu`, `debian`, …) — set a strong one at creation.
- `ssh_pwauth` is enabled and `root` receives the same password; SSH is forwarded on **all interfaces**.
- To bind SSH to localhost only, edit the `hostfwd` rule from `tcp::$SSH_PORT-:22` to `tcp:127.0.0.1:$SSH_PORT-:22`.
- These machines are meant for trusted networks and lab environments — harden them before production use.

---

## CONNECT

<p align="center">
  <a href="https://www.facebook.com/XREFS0"><b>FACEBOOK</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://t.me/MrMasaOfficial"><b>TELEGRAM / CONTACT</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://t.me/XREFS0_CHANNEL"><b>TELEGRAM CHANNEL</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="http://xrefs0.com/"><b>WEBSITE</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://www.youtube.com/@XREFS0"><b>YOUTUBE</b></a>
</p>

---

<p align="center">
  <sub>© 2026 XREFS0 — built to run, not to decorate.</sub>
</p>
