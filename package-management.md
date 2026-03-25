# Package Management — Ubuntu Cheat Sheet

> **Strategy**: Use **apt** for system tools, libraries, and dev dependencies. Use **Snap** for self-contained desktop/GUI apps. Use **.deb** as a fallback when a package isn't in either store.

---

## Table of Contents

- [apt](#apt)
- [.deb Files](#deb-files)
- [Snap](#snap)
- [Flatpak (Reference)](#flatpak-reference)
- [Cross-Manager Tips](#cross-manager-tips)

---

## apt

### Update & Upgrade

```bash
sudo apt update                     # Refresh package index
sudo apt upgrade                    # Upgrade all upgradeable packages
sudo apt full-upgrade               # Upgrade + handle changing/removing deps (safer for dist upgrades)
sudo apt autoremove                 # Remove unused dependency packages
sudo apt autoclean                  # Clear old cached .deb files
sudo apt clean                      # Clear entire local apt cache
```

### Search & Info

```bash
apt search <keyword>                # Search for packages by keyword
apt show <package>                  # Show package details (version, deps, description)
apt list --installed                # List all installed packages
apt list --installed | grep <name>  # Filter installed packages
apt-cache policy <package>          # Show available versions and current installed version
```

### Install & Remove

```bash
sudo apt install <package>                      # Install a package
sudo apt install <package>=<version>            # Install a specific version
sudo apt install --reinstall <package>          # Reinstall a package
sudo apt remove <package>                       # Remove package (keep config files)
sudo apt purge <package>                        # Remove package + config files
sudo apt purge --auto-remove <package>          # Purge + remove orphaned deps
```

### Hold / Unhold (Prevent Unwanted Upgrades)

```bash
sudo apt-mark hold <package>        # Pin a package at its current version
sudo apt-mark unhold <package>      # Allow a package to be upgraded again
apt-mark showhold                   # List all held packages
```

> Useful when you want to keep .NET SDK 8 while SDK 9 is available.

### Manage Repositories

```bash
sudo add-apt-repository ppa:<ppa-name>          # Add a PPA
sudo add-apt-repository --remove ppa:<ppa-name> # Remove a PPA
ls /etc/apt/sources.list.d/                     # List added repos
cat /etc/apt/sources.list                       # View main sources list
```

---

## .deb Files

### Install

```bash
sudo dpkg -i <file>.deb             # Install a .deb file
sudo apt install -f                 # Fix broken dependencies after dpkg install
```

### Inspect Before Installing

```bash
dpkg --info <file>.deb              # Show package metadata
dpkg --contents <file>.deb         # List files that will be installed
```

### Remove

```bash
sudo dpkg -r <package-name>        # Remove (keep config)
sudo dpkg -P <package-name>        # Purge (remove config too)
```

### Query Installed Packages

```bash
dpkg -l                             # List all installed packages
dpkg -l | grep <name>               # Filter by name
dpkg -L <package-name>              # List files installed by a package
dpkg -s <package-name>              # Show status/info of installed package
```

---

## Snap

### Find & Info

```bash
snap find <keyword>                 # Search the Snap Store
snap info <snap-name>               # Show info, channels, and version
```

### Install

```bash
sudo snap install <snap-name>               # Install (confined/sandboxed)
sudo snap install <snap-name> --classic     # Install with classic confinement (full FS access)
sudo snap install <snap-name> --channel=edge  # Install from a specific channel
```

> **Classic vs Confined**: Most IDEs and dev tools (e.g., VS Code, IntelliJ) require `--classic` because they need unrestricted file system access.

### List & Status

```bash
snap list                           # List all installed snaps
snap list <snap-name>               # Show version and revision of one snap
```

### Update

```bash
sudo snap refresh                   # Update all snaps
sudo snap refresh <snap-name>       # Update a specific snap
snap refresh --list                 # List snaps with pending updates (no install)
```

### Revert

```bash
sudo snap revert <snap-name>        # Roll back to the previous revision
snap list --all <snap-name>         # Show all installed revisions
sudo snap revert <snap-name> --revision=<rev>  # Revert to a specific revision
```

### Remove

```bash
sudo snap remove <snap-name>                    # Remove snap (keeps data by default)
sudo snap remove <snap-name> --purge            # Remove snap + all its data
```

### Channel Management

```bash
sudo snap switch <snap-name> --channel=stable   # Switch to stable channel
sudo snap switch <snap-name> --channel=beta     # Switch to beta channel
sudo snap refresh <snap-name> --channel=edge    # Refresh to edge channel
```

### Enable / Disable

```bash
sudo snap disable <snap-name>       # Disable without removing
sudo snap enable <snap-name>        # Re-enable a disabled snap
```

### Snap Logs & Debugging

```bash
snap logs <snap-name>                           # Show recent snap logs
snap logs -n 50 <snap-name>                     # Last 50 log lines
journalctl -u snap.<snap-name>.<app> -f         # Follow live snap service logs
snap connections <snap-name>                    # Show interface connections (permissions)
sudo snap connect <snap-name>:<plug> <slot>     # Manually grant a permission
```

### Snap Daemon

```bash
sudo systemctl status snapd         # Check Snap daemon status
sudo systemctl restart snapd        # Restart Snap daemon
```

---

## Flatpak (Reference)

> Included as a reference. Not the primary manager in this setup, but useful to know if a specific app is only on Flathub.

### Setup

```bash
sudo apt install flatpak
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
sudo reboot                         # Required to apply portal integration
```

### Basic Usage

```bash
flatpak search <keyword>            # Search Flathub
flatpak install flathub <app-id>    # Install from Flathub
flatpak list                        # List installed Flatpaks
flatpak update                      # Update all Flatpaks
flatpak uninstall <app-id>          # Remove a Flatpak
flatpak uninstall --unused          # Remove orphaned runtimes
flatpak run <app-id>                # Run a Flatpak app
```

---

## Cross-Manager Tips

### Figure Out How a Binary Was Installed

```bash
which <command>                     # Show binary path
whereis <command>                   # Show binary, source, and man page locations
type <command>                      # Shell built-in, alias, or binary
```

```bash
# If it's in /usr/bin or /usr/local/bin → likely apt or .deb
dpkg -S $(which <command>)          # Find which apt/deb package owns a file

# If it's in /snap/bin → Snap
ls /snap/bin | grep <command>

# If it's in /var/lib/flatpak → Flatpak
flatpak list | grep <name>
```

### List Everything from All Managers

```bash
dpkg -l | grep '^ii'                # All apt/deb installed packages
snap list                           # All installed snaps
flatpak list --app                  # All installed Flatpak apps (if flatpak is installed)
```

### Check Package Version vs Available

```bash
apt-cache policy <package>          # apt — installed vs candidate version
snap info <snap-name>               # Snap — installed vs latest in channel
flatpak remote-info flathub <id>    # Flatpak — info from remote
```
