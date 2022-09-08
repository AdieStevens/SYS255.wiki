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
* it was now time to go to our workstation, in which first thing we did before powering on was cable our LAN network adapter and made sure it was the same as our other LAN configuration 
* After that we changed the hostname of our device to know it is ours, then made a new administrator account in order to use certain commands. 
* Finally the last thing was to go into our workstation and configure our IPv4 in our ethernet adapter settings, we configured it with the same gateway as our LAN device so we could communicate 
* After this we had internet and were able to communicate with other devices 
# Key Takeaways 
* Make sure your cabling MAC address match your MAC addresses in your configuration 
* Default gateway is the address in which your computer sends its packets to in order to reach devices outside your network 
* Tracert command tracks where your packets are going and the route they took 
* All together just configuring my own firewall to my own workstation as I didn't know how to before, and by doing this I was able to access internet 
# Troubleshooting 
* This lab was a pain to say the least 
* First off I didn't check my cabling MAC address so I had to go back and configure that 
* Once I was finished for some reason I couldn't access internet, however, I could still ping champlain.edu. So I tried a couple things, first I double checked all my information to see if it was correct, then once it was I tried again, and still didn't work. So finally I tried using a different computer in my lab and for some reason that seemed to fix it. 