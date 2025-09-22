Downloaded DHCPv4 Server Daemon
Set up my linux dhcp server so now it will automatically give addresses between 10.0.5.101 and 10.0.5.125.
I set the lease time in the dhcpd.conf file to 1 hour and 4 hour max. (You have to restart the dhcp server after every edit)
systemctl status dhcpd



The Wireshark 
DHCP Discover = host system yelling out asking for a dhcp server
DHCP Offer = dhcp server offering host system a ip address and other network information
DHCP Request = Host Accepts ip address offer
DHCP ACK = dhcp server confirms that this is now your address


Commands:
firewall-cmd --list-all    A good help command for firewall
systemctl status dhcpd

[[Linux File Permissions]]
[[Securing SSH]]