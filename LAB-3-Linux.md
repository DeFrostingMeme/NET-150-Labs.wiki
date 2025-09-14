Lab 03 - Linux (09/14/2025)

I've set up the dhcp server's hostname "dhcp01-alex", IPv4 Address, gateway, DNS, and domain using the nmtui GUI. 

I've added the A and PTR Record for dhcp01-alex through the Windows Server 2019 DNS manager. 

Created User account in wheel group, aka sudo privileges. 

SSH into dchp01 from WSK01 Pinged Gateway, DNS, FW01, WKS01, and google.com 

Pinged dhcp01-alex via name from WKS01 to confirm PTR recorded is working 

Created sys255 Directory 

looked at bash history (Cat .bash_history


Commands: pwd = Present working Directory 

Man "command name" = Manual for Specified Command 

sudo -i + for extend sudo privileged state 

whoami