# Jatayu Update Manager 1.2.3

Stable Debian package for JatayuOS and Debian 13 Trixie with KDE Plasma.

- systemd supervises package refreshes and upgrades independently of the desktop window.
- The application menu can recover the previous transaction status with administrator authentication.
- APT rechecks the approved upgrade plan while it holds its frontend lock and blocks installation if the plan changed.
- Safe upgrades can include new dependencies, including kernel images. The upgrade policy blocks package removals.

Download the Debian package and SHA256SUMS into the same folder. Verify the package with `sha256sum -c SHA256SUMS`, then install it with `sudo apt install ./jatayu-update-manager_1.2.3-1_all.deb`.
