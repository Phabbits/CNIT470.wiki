# Bash history
Use custom `.bashrc` in /etc/skel
Ensure all users with a login shell have a home directory: `sudo usermod -d /home/backup backup`

# SSH logging
Verbose
Edit `/etc/ssh/sshd_config`

# Journalctl persistent after reboot
Edit `/etc/systemd/journald.conf`
`Storage=persistent`
