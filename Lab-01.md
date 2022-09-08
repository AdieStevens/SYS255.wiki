# Lab Overview 
* In this lab we had to configure a network with a WAN and LAN, we will configure our own firewall and windows 10 workstation to communicate with the internet 
* Our firewall will provide us with routing services between our LAN and WAN 
* We first had to cable our firewall so that our first network adapter is assigned to WAN and the second LAN 
* We then can power on our virtual firewall 
* First we had to assign interfaces, in this you had to keep track of our cabling as we had to assign out WAN as the first and then our LAN second 
* Then we had to set interface IP address because we don't want the default ones 
* So for setting the WAN IP address we had to used are assigned ones we got at the beginning of class which are unique for every person, however, we then used the upstream gateway address which is the same for everyone person in class and this is the address that will help us talk to other devices
* Then we had to set our LAN ip address, this one was the same for every student and we did not assign a gateway to this 
* For both LAN and WAN we used /24 bit subnet masks, bypassed the IPv6 address and the HTTP for the GUI and no DHCP 
* 
# Key Takeaways 
* Make sure your cabling MAC address match your MAC addresses in your configuration 
# Troubleshooting 