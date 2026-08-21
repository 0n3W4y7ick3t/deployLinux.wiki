## Profile model

A profile is a directory: `targets/gentoo/profiles/<name>/` with a six-line
`profile.conf` (plain sh vars: `WANT_VIRT`, `WANT_OLLAMA`, `EXPECT_GPU`,
`EXPECT_CHASSIS`…), `make.conf.head`, `world-extra`, `fstab`,
`refind_linux.conf`, and `kernel/`. Adding a Gentoo machine = adding a
profile directory; the numbered scripts never change.

## Kernel policy: custom, no initramfs, regenerated every time

The config is never carried forward — `build.sh` regenerates it from
`make defconfig` + `merge_config.sh` with `config-fragment` + `olddefconfig`.
`config-checklist.md` holds the human-readable rationale per group.

No initramfs makes a cascade of things mandatory, all learned the hard way:

- cmdline `root=PARTUUID=`, never `UUID=` (nothing early-userspace resolves it)
- `CONFIG_DEVTMPFS_MOUNT=y`
- microcode linked in via `CONFIG_EXTRA_FIRMWARE` (Zen5 = family 0x1A blob)
- root filesystem and its controller `=y`, never `=m` — which is also why the
  dist-kernel is unusable here (ships ext4/xfs as modules)

**Select-only Kconfig symbols fail silently**: symbols without a prompt
(`HMM_MIRROR`, `DRM_TTM_HELPER`) can't be set by fragment, `merge_config`
only warns on conflicts, and `olddefconfig` drops unsatisfiable symbols
wordlessly. So `build.sh` **asserts ~25 symbols after generating** — root fs,
no-nouveau, DRM_TTM_HELPER, FUSE present + NTFS3 absent, the libvirt
networking set, `NETFILTER_XT_NAT`, even the Tux logo.

Two more kernel-adjacent scars:

- `sys-kernel/installkernel` must stay in world (not implicit since
  2024-02-26); without it `make install` writes an unversioned bzImage and
  silently skips the postinst hooks.
- The nvidia module rebuild must **not** live in the postinst hook —
  `make install` leaks MAKEFLAGS/KBUILD_* into the hook and adopts its exit
  status, so a failed module rebuild aborted the kernel install. `build.sh`
  rebuilds it afterwards, non-fatally.

## Portage conventions

`/etc/portage` is generated from the repo, never hand-edited in place.
`package.use/deps` stays separate from the topical files and every line
names its consumer. Keywords: hyproverlay + GURU. `make.conf` is
`make.conf.shared` + the profile's head fragment.

## Services (OpenRC): 40-services.sh

One idempotent script: runlevels (elogind → boot; zram-init, dbus, dhcpcd,
bluetooth, docker, tailscale, keyd, cronie, sshd, libvirtd → default), keyd
caps⇄esc, the uinput udev rule, `/etc/issue`, env.d + env-update, root's
zsh, zram at RAM/3 zstd, BBR sysctl, tailnet-only sshd, the desktop EPP pin,
weekly fstrim, Sunday emerge-sync cron. Its systemd mirror is the Arch
bootstrap — **change one, check the other** (see [[Arch x13]]).

Disk identity tables (UUID/PARTUUID/label for both machines) live in the
repo's `CLAUDE.md` — consult them before anything destructive, because
`/dev/nvmeXnY` names swap between boots (see [[Gotchas]]).
