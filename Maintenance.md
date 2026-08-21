Day-2 operations live in
[docs/maintenance.md](https://github.com/0n3W4y7ick3t/deployLinux/blob/main/docs/maintenance.md);
this page just points at what's in there so it doesn't get forgotten:

- the routine emerge cycle and the kernel-upgrade procedure (which is
  [[Gentoo neverland]]'s `build.sh`, plus the hyprexpo rebuild the rice wiki
  nags about — re-emerge on the desktop, `hyprpm update` on the laptop);
- the cleanup/retention table — distfiles a month, binpkgs kept,
  `/var/tmp/portage` transient;
- an 18-row **symptom → cause table** — check it before diagnosing from
  scratch, several of the [[Gotchas]] are in there;
- the services list and a "what not to do" list.

Standing cadence on the boxes themselves: weekly fstrim and the Sunday-night
emerge sync are installed by the service scripts, not by hand.
