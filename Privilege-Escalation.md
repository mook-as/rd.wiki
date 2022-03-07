# Privilege Escalation

Rancher Desktop has various needs to run as a privileged user, typically
platform-specific:

### Windows
- [x] (Installer) Install WSL
- [x] (Installer) Update WSL kernel
- [ ] Writing to `C:\Windows\system32\drivers\etc\hosts`
- [ ] Custom networking?

### macOS
- [x] Install `vde_vmnet` tools
- [x] Run `vde_vmnet` tools (sudoers file)
- [x] Create `/private/var/run/rancher-desktop-lima`
  - This gets deleted every boot
  - Use `/var/run` directly, with prefix?
- [ ] `/etc/paths.d` management
- [x] Create docker socket symlink
- [ ] Self-updating of setuid helper
  - Are the SUSE certs (per-dev) using the same cert?

### Linux
- [x] Create docker socket symlink
- [ ] Custom networking

## Desired State
- Privilege escalation is only needed at install time
  - For macOS / Linux AppImage, this may be an optional component installed
    separately.
- The application can still run without privilege escalation with a reduced
  feature set.
  - E.g. fall back to SLIRP-only networking on macOS.

## Implementation Strategies

### sudo
- Only applicable on macOS / Linux
- Issues around conflicting sudoers configuration
- Not great for admin access

### LaunchDaemon
- macOS only
- Single prompt to install
- socket activation
  - include which interface to use in the request?
- Convention seems to be to drop the executable in
  `/Library/PrivilegedHelperTools/`
- Maybe use [SMJobBless](https://developer.apple.com/documentation/servicemanagement/1431078-smjobbless) instead?

### Privileged helper
- macOS/Linux: setuid binary
  - Need to hard-code things, but should be safe with adequate checking
- Windows: privileged service
  - Requires Administrator access to install
  - Also need it for _uninstall_
- Needs to grant privilege escalation every time RD updates (new binary)

## Planning
- Ignore Windows for now
- Make lima.ts fall back when no privileged access
- === release checkpoint here ===
- Temporarily introduce a (hidden) setting to disable privileged access
- Use a setuid helper on macOS / Linux
- Hack up lima to _not_ [use sudo](https://github.com/lima-vm/lima/blob/v0.8.3/pkg/networks/reconcile/reconcile.go#L69)
- Remove setting, check setuid bit on helper instead
