# Jatayu Update Manager

**Jatayu Update Manager 1.2.3** is a graphical APT update manager for [JatayuOS](https://jatayuos.in), based on Debian 13 Trixie and KDE Plasma.

## Download and install

- [Jatayu Update Manager 1.2.3 Debian package](https://github.com/jatayuos4u/jatayu-update-manager/releases/download/v1.2.3/jatayu-update-manager_1.2.3-1_all.deb)
- [Release notes and SHA-256 checksums](https://github.com/jatayuos4u/jatayu-update-manager/releases/tag/v1.2.3)

From the download folder:

```bash
sha256sum -c SHA256SUMS
sudo apt install ./jatayu-update-manager_1.2.3-1_all.deb
```

## Features

- English and Hindi interface with saved language preference
- Displays APT safe-upgrade candidates and installed/available versions
- Explicit refresh of package lists via Polkit
- Confirm-before-upgrade; no arbitrary shell command execution
- Update history and operation log
- Dark/light palette, translated empty states and package search
- Remembers the time of the last **successful refresh**

## Requirements

Debian 13 (Trixie), Python 3, PyQt6, python3-apt, APT, Polkit/pkexec, systemd, and a working desktop Polkit authentication agent.

## Build a Debian package

On Debian 13 / JatayuOS:

```bash
sudo apt update
sudo apt install --no-install-recommends build-essential debhelper dh-python dpkg-dev python3 python3-apt python3-pyqt6 pkexec polkitd
dpkg-buildpackage -us -uc -b
```

The package is written to the parent directory, e.g. `../jatayu-update-manager_1.2.3-1_all.deb`.

## Test and run from source

Run tests without root:

```bash
PYTHONPATH=src python3 -m unittest discover -s tests -v
python3 -m compileall -q src helper scripts
```

## Scope and limitations

- Refresh executes `apt-get update`, and install uses `apt-get -y --with-new-pkgs --no-remove upgrade` via a fixed Polkit helper. The same removal-free plan is used for discovery and preview.
- This is **not** a full distribution upgrade, Flatpak manager, or security-update classifier.
- APT may hold back packages. Package listings rely on APT metadata.
- The displayed progress bar is indeterminate; the operation pane reports the outcome and systemd records worker output.
- The GUI cannot cancel an ongoing upgrade. Do not kill dpkg during package configuration.
- History reads only `/var/log/apt/history.log`, not rotated logs.
- The project does not yet provide an official signed JatayuOS APT package repository.

## Security

The GUI runs without root. Polkit authorizes fixed APT actions. systemd supervises the worker independently of the desktop, and APT rechecks the approved plan under its frontend lock. The [November 2026 security review](SECURITY_AUDIT_2026-11-25.md) describes the earlier RC3 implementation.

## Development

- `src/jatayu_update_manager/`: Qt GUI, update information and translations
- `helper/`: restricted privileged APT helper
- `polkit/`: authorization policy
- `debian/`: Debian package build files
- `tests/`: initial unit/smoke tests

## License

MIT. See [LICENSE](LICENSE) and [debian/copyright](debian/copyright). The maintainer email in `debian/control` should be confirmed by the JatayuOS maintainers before final publication.

## Project

- Website: https://jatayuos.in
- Main OS repository: https://github.com/jatayuos4u/jatayuos
- Update Manager: https://github.com/jatayuos4u/jatayu-update-manager


## 1.2.1 security hardening

Version 1.2.1 RC1 is published for testing. It adds a simulated APT transaction review; the privileged helper re-simulates the exact installation plan and rejects mismatches or removals. UI closing is blocked while commands run, but process-crash durability is not guaranteed. Integration tests on an actual JatayuOS VM remain required.
