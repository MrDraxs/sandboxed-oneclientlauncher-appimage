The script needs very little: any POSIX sh, bubblewrap, and the usual coreutils/findutils/sed — all standard on a normal Linux install. The launcher itself inside the sandbox has heavier requirements (glibc, GPU drivers, X11/Wayland, audio), because /usr is mounted read-only from the host.

Required by the script

Command	Used for	Package
sh	interpreter + supervisor + /bin/sh -c inside sandbox	base (dash, bash, busybox)
bwrap	the sandbox itself	bubblewrap
id, stat, cut, env, cat, basename, mktemp, rm, mv, ln, readlink, sleep	paths, stamp check, unpack, cache symlink	coreutils (or busybox)
sed	forwarding LC_* locale variables	sed (or busybox)
find	one-time AppImage discovery, with -iname/-prune	findutils (or busybox)

Optional

Command	Needed when	Notes

dbus-run-session	private session bus for the tray icon	practically recommended; without it (or ONECLIENT_SANDBOX_ALLOW_DBUS=1) the launcher's tray code can panic. Packages: dbus (Arch), dbus-daemon (Debian/Fedora), dbus-1 (openSUSE), dbus (Alpine)
timeout	capping the one-time find at 45 s	coreutils/busybox; script falls back if absent
getent	determining $HOME only if HOME is unset	glibc/musl-utils; desktop launches always have HOME

Version constraints

- bubblewrap ≥ 0.5 (uses --cap-drop, --perms, --dir); 0.6+ recommended. Arch has 0.13, Debian 12 has 0.7, Ubuntu 22.04 has 0.6.1.
- stat -c and find -iname are GNU/busybox extensions, so this is Linux-only (BSD/macOS stat -f would need changes).
- The sandbox execs /bin/sh inside, so the host must have /bin/sh and a normal FHS /usr, /bin, /lib.

Kernel / system requirements

- Namespaces: user, mount, pid, uts, cgroup (cgroup is optional — the script uses --unshare-cgroup-try).
- Unprivileged user namespaces must be enabled. If they're off, bwrap fails with a namespace error:
- older Debian/Ubuntu: sysctl kernel.unprivileged_userns_clone=1
- general: sysctl user.max_user_namespaces must be > 0
- Ubuntu 23.10+: unprivileged userns is AppArmor-restricted; use the distro's bubblewrap package (it ships the
  profile), not a hand-built binary.
- A setuid bwrap also works as an alternative.

Needed for the launcher, not the script

Because /usr is bound read-only, these must exist on the host:
- glibc + libstdc++ + fontconfig + freetype + libGL/libEGL (glibc, libstdc++, fontconfig, freetype2, mesa — names vary)
- GPU driver with /dev/dri (Mesa) or /dev/nvidia* (NVIDIA proprietary)
- X11 (/tmp/.X11-unix + ~/.Xauthority) or a Wayland socket
- PulseAudio/PipeWire socket in $XDG_RUNTIME_DIR for sound
- No host Java — the bundled JDK runs inside the sandbox
- No FUSE and no squashfs-tools — I verified unsquashfs isn't installed here and extraction still works (the AppImage runtime does it internally)
- Not NixOS-friendly: there is no /usr to bind (would need script changes)
Install per distro

# Arch / CachyOS
sudo pacman -S bubblewrap coreutils findutils sed dbus

# Debian / Ubuntu
sudo apt install bubblewrap coreutils findutils sed dbus-daemon

# Fedora
sudo dnf install bubblewrap coreutils findutils sed dbus-daemon

# openSUSE
sudo zypper install bubblewrap coreutils findutils sed dbus-1

# Alpine (script-wise; the AppImage is glibc-based and likely won't run)
sudo apk add bubblewrap dbus

Quick self-check:

```bash
for c in sh bwrap id stat sed find env timeout dbus-run-session; do
    printf '%-18s %s\n' "$c" "$(command -v "$c" || echo MISSING)"
done
bwrap --version
sysctl user.max_user_namespaces
```bash

# Not required:
[bash, Java, FUSE, flatpak/firejail, root, systemd (a private dbus-run-session works without it), or squashfs-tools.]
