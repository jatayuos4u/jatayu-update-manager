# Jatayu Update Manager 1.2.4

Fixes a repeat-update failure on JatayuOS and Debian 13. When systemd has collected a finished worker, an explicit inactive and not-found response can omit ExecStart. Update Manager now accepts that response after verifying that the previous transaction has a final status. Active workers and ambiguous responses still block a new launch.

Install the 1.2.4 Debian package over 1.2.3. Existing transaction records are retained.

Download the Debian package and SHA256SUMS into the same folder. Verify the package with `sha256sum -c SHA256SUMS`, then install it with `sudo apt install ./jatayu-update-manager_1.2.4-1_all.deb`.
