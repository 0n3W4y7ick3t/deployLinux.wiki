The user-layer counterparts live in the
[rice wiki](https://github.com/0n3W4y7ick3t/rice/wiki/Gotchas). Kernel- and
Arch-specific traps are on [[Gentoo neverland]] and [[Arch x13]]; these are
the cross-cutting ones.

## The NTFS ban (the 0xED story)

ntfs3 rw mounts plus one hard reset blanked Windows C:'s `$LogFile` —
`UNMOUNTABLE_BOOT_VOLUME 0xED`, WinPE `chkdsk C: /f` to recover. The ban is
enforced **three ways** so no single regression can reopen it: fstab uses
ntfs-3g only with C: read-only, `/etc/modprobe.d/ntfs3.conf` blacklists and
`install ntfs3 /bin/false`, and the desktop kernel no longer builds the
module at all. The X13's rw-mounted Windows C: is the one documented
exception and it rides on `powercfg /h off`; do not copy it to the desktop.

## Bootloaders are per-machine on purpose

Settled 2026-08-13, reasoning recorded so it never gets relitigated:
neverland's `/boot` is a directory on the xfs root, so the loader must read
xfs — rEFInd with `xfs_x64.efi` does, systemd-boot can't. The X13 already
has a mkinitcpio UKI that systemd-boot auto-discovers next to Windows'
bootmgfw.efi. GRUB2 was considered and rejected for both.

## Unstable device names

`/dev/nvmeXnY` is **not stable** — the desktop's two NVMe drives have been
observed in both orders across boots. Anything destructive goes by
UUID/PARTUUID/label; the authoritative tables for both machines are in the
repo's `CLAUDE.md`. An earlier recovery recipe pointed at what is today the
NTFS data disk — that class of error is the reason the tables exist.

## Assorted scars

- **Docker needs `CONFIG_NETFILTER_XT_NAT`** — `NF_NAT`/`NFT_NAT` aren't
  enough. Without it `docker run -p` dies with "Extension DNAT revision 0
  not supported", and a later `docker start` leaves the container running
  with no network at all.
- **cronie's spool parent**: `/var/spool/cron` shipped `root:cron 750` while
  `crontab` is setgid **crontab** (a different gid) — every crontab call
  died with "'…/crontabs' is not a directory", pointing nowhere near the
  cause.
- **libvirt's default network stays inactive** after a fresh provision —
  `net-autostart` only applies at the next libvirtd start. The kali VM
  script learned this after a 3.6 GB download; both scripts now check
  `net-info` and `net-start` first.
- **"A VM you cannot see or control is the default outcome here"** — it
  takes all three of `virt-manager[gui]`, `libvirt[policykit]`, and actual
  group membership.
- **Fresh-stage3 dependency cycle**: `pillow[truetype]` → harfbuzz → glib →
  docutils → pillow; `20-world.sh` breaks it with a one-shot
  `pillow[-truetype]`.
