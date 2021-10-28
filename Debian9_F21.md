# Package Manager
Once again, the source list is outdated. Do *NOT* run `sudo apt-get upgrade` after this fix.
1. `sudo mv /etc/apt/sources.list /etc/apt/sources.list.old`
2. Create a new file `/etc/apt/sources.list` with the contents from [here](https://linoxide.com/configure-sources-list-debian-9/).

# Add Administrative User
1. `sudo useradd -m -G sudo -s /bin/bash _username_`
2. `sudo passwd _username_`

To check root privileges, sign in as `_username_` and run `sudo ls -la /root`

To ensure we don't accidentally use the previously logged in person's account, add an account timeout:
1. edit `~/.bashrc` and add `TMOUT=300` to set the timeout to 5 minutes (300 seconds)
2. `source ~/.bashrc` to apply changes

## Fixed sudo group issues
The line `%sudo ALL=(ALL:ALL) ALL` in `/etc/sudoers.tmp` was missing the `%`.