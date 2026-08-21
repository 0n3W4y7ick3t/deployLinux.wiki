`targets/arch/bootstrap.sh` is the systemd counterpart of Gentoo's
`40-services.sh` — same files, same reasons, different mechanism — plus flat
package lists (`pkgs-core`, `pkgs-desktop`, `pkgs-desktop-extra`,
`pkgs-laptop`, `pkgs-aur`). No profiles: `common/detect.sh` decides
GPU / CPU vendor / chassis / bluetooth at run time (`--desktop` forces the
class when SMBIOS can't tell). Adding an Arch machine is adding nothing.

## The parity table

| what | Gentoo | Arch |
|---|---|---|
| editor/browser env | `/etc/env.d/99local` + env-update | `/etc/environment` (pam_env), generated from the same file |
| zram (RAM/3, zstd) | zram-init + `/etc/conf.d` | `zram-generator.conf` |
| weekly TRIM | cron.weekly script | `fstrim.timer` |
| EPP pin | `/etc/local.d/epp.start` | `/etc/tmpfiles.d/epp.conf` |
| ntfs3 ban, BBR, issue, keyd, root-zsh | identical files | identical files |

**Change one, check the other.**

## Arch-specific traps

- `hostname` the command doesn't exist (it's in inetutils) — `uname -n`.
- A sysctl file alone doesn't enable BBR: `tcp_bbr.ko` needs a
  `modules-load.d` entry or it's a silent no-op.
- power-profiles-daemon fights TLP; both declare `Conflicts=`, PPD wins the
  restart race and SIGTERMs tlp mid-apply. Mask PPD first.
- iwd must be **enabled**, not left to D-Bus activation.
- AUR is never installed as root; the script prints the
  `yay -S --needed - < pkgs-aur.txt` line instead of running it.
- Package lists: `#` only at line start — an inline comment gets handed to
  pacman as a target.
- Hyprland plugins come from **hyprpm**, not AUR (no package exists for the
  hyprexpo fork): it builds from source against the headers Arch's hyprland
  package ships, which is why `cmake` and `meson` are in `pkgs-desktop.txt`.
  Rebuild with `hyprpm update` after every hyprland upgrade.

## X13 hardware notes

- The ESP must stay in `/etc/fstab` (not gpt-auto): with xfs root,
  `mkinitcpio -P` otherwise writes the UKI into an empty directory and the
  box boots an old kernel against new modules.
- Wifi (WCN6855) dies after a Windows **restart** — state carryover. Shut
  Windows down instead.
- Its Windows C: is mounted rw at `/mnt/DATA` — a documented, deliberate
  exception to the NTFS ban, survivable only while `powercfg /h off` holds.
  Do not copy the exception to the desktop (see [[Gotchas]]).
- fcitx5 saves in-memory config on SIGTERM, so during user-layer deployment
  `yadm checkout` must come after the kill.
