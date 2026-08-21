> **Personal notes.** This wiki is my own operational reference for my own
> machines. Nothing here is a guide, nothing is supported, and most of it
> assumes my exact hardware. Borrow ideas freely, expect nothing to work
> unmodified.

This repo is the **system layer** of my fleet: root-owned files, packages,
services, kernel, fstab. The one-line boundary with the sibling repo
[rice](https://github.com/0n3W4y7ick3t/rice) (which has its own
[wiki](https://github.com/0n3W4y7ick3t/rice/wiki)): if it lives in `$HOME`
it belongs in rice; if it needs root it belongs here. The boundary is
enforced in both directions — several comments in this repo explicitly
decline to duplicate values rice owns (`XMODIFIERS`, `AQ_DRM_DEVICES`), and
every bootstrap ends by *printing* the yadm handoff, never running it.

Rule with a scar behind it: **one checkout per machine**, the normal user
clone at `~/akira/deployLinux`. A second copy once fed a kernel rebuild from
stale configs.

## Targets and machines

| target | model | machine |
|---|---|---|
| `targets/gentoo/` | profile-driven: `provision.sh --profile <name>`; adding a machine = adding `profiles/<name>/`, the scripts never change | neverland (desktop: 9800X3D, RTX 5080, rEFInd) |
| `targets/arch/` | detection-driven, zero profiles: `common/detect.sh` decides GPU/CPU/chassis at run time | archtop (ThinkPad X13 Gen 4, systemd-boot + UKI) |
| `targets/server/` | distro-agnostic core CLI via `detect_pm()` | any headless box |
| `targets/wsl2-arch/` | shell-only package list + yay | WSL2 |

The user layer keys machines off **yadm class** (desktop / x13 / wsl /
server), never hostname — `archtop`'s class being `x13` is a deliberate
reminder that the two are unrelated.

`common/` is shared by every target and deliberately vendors what installs
need (rEFInd tree, patched FiraCode fonts): no network dependency at install
time.

## Pages

- [[Install and Bootstrap]] — blank disk to full environment, and why the steps are ordered the way they are
- [[Gentoo neverland]] — profiles, the no-initramfs kernel policy, portage conventions, OpenRC services
- [[Arch x13]] — the systemd counterpart, the parity table, laptop-specific traps
- [[Gotchas]] — the expensive lessons, NTFS 0xED first among them
- [[Maintenance]] — day-2 pointers
