# Networking

## Manual
Network configuration is handled by `netplan`. To modify, edit `/etc/netplan/00-installer-config.yaml` and run `sudo netplan apply`.

## Using a network manager
1. Edit `/etc/netplan/00-installer-config.yaml` and add `renderer: NetworkManager` under the `network:`.
2. Add the connection with `nmcli conn add type ethernet ifname eth0 con-name Wired ipv4.method manual ipv4.addresses 10.51.20.90/24 ipv4.gateway 10.51.20.1 ipv4.dns 10.2.1.11,10.2.1.12`
3. `sudo netplan apply`