# Bash history
Use custom `.bashrc` in /etc/skel
Ensure all users with a login shell have a home directory: `sudo usermod -d /home/backup backup`

# SSH logging
Verbose
Edit `/etc/ssh/sshd_config`
`LogLevel VERBOSE`

`sudo systemctl restart sshd`

# Journalctl persistent after reboot
Edit `/etc/systemd/journald.conf`
`Storage=persistent`

`sudo systemctl restart systemd-journald`
