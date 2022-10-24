# DHCP Through FS01 
* First we need to go into our ad02 service manager, we had to go to add roles and features. 
* Then we had to go to fs01 and add the DHCP server role and add the remote system DHCP server tools. 
* Once this is down it can get confusing and tricky, however, we had to go back into fs01 to login and configure our dhcp 
* From here down I had to do research online in order to figure out how to configure DHCP through windows 
* so we had to get to our dhcp server and to do that we had to type "netsh" "dhcp" and "server" now you are there 
*To see your configurations on dhcp you can type "show optiondef", however, first we need to configure 
* We need to set a gateway : "set optionvalue 3 IPADDRESS 10.0.5.2" 
* Then a subnet : " set optionvalue 1 IPADDRESS 255.255.255.0 
* Then our DNS address : "set optionvalue 6 IPADDRESS 10.0.5.6 
* Then our domain name server : "set option 15 STRING adie.local 
* Now to make a range 
* "add scope 10.0.5.0 255.255.255.0 scopeName scopeComment 
* go to scope : scope 10.0.5.0 
* then type "add iprange 10.0.5.150 10.0.5.200" or whatever you want your range to be 
* then go back to server just by typing "server" 
* "show serverstatus" 
* "show optionvalue" 
* These will show you if anything went wrong and your configurations 
* Then after that wks02 should pickup an IP address from your new DHCP if it does not trying releasing and renewing the IP address 
* To see that wks02 leased an IP address we can go back into ad02 and go to DHCP manager > Ip address lease > then it will say wks02.adie.adie.local leased an address. 