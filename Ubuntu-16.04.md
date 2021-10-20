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