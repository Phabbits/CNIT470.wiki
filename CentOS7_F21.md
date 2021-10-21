# Networking
## Manual
Edit `/etc/syscofig/network-scripts/ifcfg-eth0` with the appropriate values.

## Using a network manager
CentOS has the network manager NetworkManager built-in, which has the command line tool `nmcli`. The ethernet interface is `eth0`.

To add a new connection:
1. nmcli conn add type ethernet ifname eth0 con-name Wired ipv4.method manual ipv4.address-data 10.51.20.10/24 ipv4.gateway 10.51.20.1 ipv4.dns 10.2.1.11,10.2.1.12
The device is set not to be managed by NetworkManager, so to connect with this new connection profile:
2. Edit `/etc/sysconfig/network-scripts/ifcfg-eth0, and change `NM_Controlled` to `yes`.
3. `sudo systemctl restart network`
The interface will now be managed by NetworkManager, and automatically connect with the `Wired` connection profile.