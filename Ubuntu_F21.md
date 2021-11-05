# Networking
Uses the services networking.service and resolvconf.service.

To set up:
- Edited `/etc/network/interfaces` to uncomment `source /etc/network/interfaces.d/*.cfg`
- Edited `/etc/network/interfaces.d/default.cfg` adding lines:
```
auto ens33
iface ens33 inet static
  address 10.51.XX.30
  netmask 255.255.255.0
  gateway 10.51.20.1
  dns-nameservers 10.2.1.11 10.2.1.12
```
- `systemctl restart networking` 

# Package Manager
Per `man apt`, "update is used to download package information from all configured sources." This means, that it would not be considered patching or upgrading the system which is out of scope (like running `apt-get upgrade`). With this in mind, the repository can be fixed to allow the usage of `apt-get update` so that new packages can be installed.

With the legacy machine, several signatures are invalid. Checking the sources we see it is using Ubuntu 12.04 sources, Precise Pangolin.

Suggested fix:
Copy `/etc/apt/sources.list` to `/etc/apt/sources.list.old`.
Create a new `/etc/apt/sources.list` with:
```
deb https://us.archive.ubuntu.com/ubuntu/ xenial main restricted
deb https://us.archive.ubuntu.com/ubuntu/ xenial universe
deb https://us.archive.ubuntu.com/ubuntu/ xenial multiverse
```
Update.

# Add Administrative User
1. `sudo useradd -m -G adm,sudo -s /bin/bash _username_`
2. `sudo passwd _username_`
To check root privileges, sign in as `_username_` and run `sudo ls -la /root`

To ensure we don't accidentally use the previously logged in person's account, add an account timeout:
1. edit `~/.bashrc` and add `TMOUT=300` to set the timeout to 5 minutes (300 seconds)
2. `source ~/.bashrc`
