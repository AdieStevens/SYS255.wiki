# Key Notes from this lab 
* Make sure internet explorer enhanced security configuration is turned off for admin 
* PuTTY: you would type your local server, which mine was dhcp01-adie and then hit 'load'. For me this only worked a few times so that I gave up and went over to powershell and ssh through that. 
*SSH: 'ssh adie@dhcp01-adie' is how I would get to my dhcp server. 'su root' is how I would get to my root account  
* install dhcp via yum 'sudo yum install dhcp' 
* Use root account to configure dhcp configuration (vi /etc/dhcp/dhcpd.conf 
* make sure you check your syntax such as the character ';' to end all statements and to open and close your new configurations with '{}' 
* Once created we want to restart dhcp "systemctl restart dhcpd' 
*Then check status "systemctl status dhcpd' 
*Then enable "systemctl enable dhcpd" 
* configure dhcp into our firewall so it can get through 
* "firewall-cmd --add-service=dhcp --permanent" 
* "firewall-cmd --reload" 
* "firewall-cmd --list-all" 
*Then should list your permanent dhcp in services 
* Then go to workstation and change from static to dynamic, click "obtain an IP address automatically' in adapter options properties 
* "/ipconfig all" in your wks01 should show your new address that is only leased for an hour 
*This happens by the dhcp finding a ip address to lend, then wks01 requests it then it is theres for a time being 
*You can go into vi and configure a new defualt lease time under your configuration "defualt-lease-time 3600;", then to have a max lease time you can type "max-lease-time 14400;" 
* then if you want to update this on your wks01 you go into powershell and use the following commands "ipconfig /release" "ipconfig /renew" "ipconfig/all", there you should have your new lease time and your network is configured through dynamic routing via dhcp. 

# Troubleshooting  
* PUTTY works only a couple times before it then gives out so ssh works pretty much same way and a lot more freindly then PuTTY in my personal experience 
* When in VI check all your syntax to make sure you don't have a little error that kills all your code 
* If dhcp01 password not working try clicking the key "NumLock" on keyboard" 
