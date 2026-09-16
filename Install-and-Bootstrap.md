Blank disk to full environment is three documents, in order. The wiki page is
the map; the documents are the truth:

1. [docs/install-os.md](https://github.com/0n3W4y7ick3t/deployLinux/blob/main/docs/install-os.md)
   — deliberately dumb, one command per step. Gentoo: 17 numbered steps
   (partition, stage3, `ch_gentoo.sh` chroot, fstab, **passwords and user
   before reboot**, rEFInd). Arch: `archinstall` Minimal.
2. [docs/bootstrap-gentoo.md](https://github.com/0n3W4y7ick3t/deployLinux/blob/main/docs/bootstrap-gentoo.md)
   — `detect.sh --report`, BIOS settings (EXPO, ReBAR, IOMMU/SVM), then
   `./provision.sh --profile desktop --hostname neverland`, yadm handoff,
   first-boot checklist. `targets/gentoo/runbook.md` is the terse checklist
   variant with a `Verify:` after every step.
3. [docs/bootstrap-arch.md](https://github.com/0n3W4y7ick3t/deployLinux/blob/main/docs/bootstrap-arch.md)
   — `sudo ./bootstrap.sh --hostname archtop`, same handoff. The bootloader
   section explicitly says "not our business" (see the bootloader entry in
   [[Gotchas]]).

Both bootstraps end by printing the four yadm lines for the user layer —
printing, never running. **mise must be installed before `yadm bootstrap`**
(nvim's tree-sitter CLI and python venv need it).

## Why provision.sh runs 10 → 15 → 20 → 25 → 30 → 40 → 50 → 70

- `10-portage` first: writes `/etc/portage`, enables hyproverlay and GURU;
  everything after assumes it. Skips the sync if the tree is under 24 h old
  unless `SYNC=1`.
- `15-kernel` emerges **linux-firmware before building** — microcode is
  linked in at build time via `CONFIG_EXTRA_FIRMWARE`. Skips entirely unless
  `KERNEL_REBUILD=1`.
- Kernel **before** `20-world`: `nvidia-drivers[modules]` needs
  `/usr/src/linux/Module.symvers`.
- `51-kali-vm` sits outside the loop on purpose: multi-GB download,
  interactive confirm.

Every script is POSIX sh, `set -eu`, idempotent, sources `common/lib.sh`,
and dies without `GENTOO_PROFILE`. `provision.sh` sanity-warns on
GPU/chassis mismatch but never fails on it — hardware might be mid-upgrade.

Packages come from three lists merged with `--noreplace`: the fleet-wide
`world`, the machine's `profiles/<name>/world-extra`, and the `@hyprland`
set. Language toolchains are deliberately absent — go/node/python via mise,
rust via rustup, in the user layer. `llvm-core/clang` is the one that is
still requested, purely so `clangd` exists for nvim.
