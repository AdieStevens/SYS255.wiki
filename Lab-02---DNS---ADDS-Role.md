# Lab Overview 
* In this Lab we had to configure our virtual machine to provide domain name and active directory services for our 10.0.5.0/24 network 
* First I went to my ad01 workstation to configure in virtual cabling to my LAN that I created in the previous lab ]]
* Then we went to our server manager desktop app and pinned it to our taskbar because we would be working with it a lot this lab 
* We had to configure our network settings to have a certain IP address, netmask, gateway and DNS address. On top of this I needed to make sure my firewall was running or else I would not be able to connect to the internet 
* Then we wanted to make our PC discoverable by other PCs/Devices in our network for later usage 
* Then changed the name of our PC so we could recognize it was our, went into PowerShell and checked to see everything was looking good 
* Then we had to add our first Role which was to make sure our "Active Directory Domain Service" box was checked 
* Then we had to configure our server to be domain, I did this through server manager. 
* Next after rebooting we could login thru our Doman administrator account 
* Then we had to create a DNS record on our server so that anyone using ad01 as a DNS server can resolve the Doman name fw01 
* Went into server manager to get to DNS manager in which we added an entry for fw01, in order to do this we had to make a new zone which was just our network we were working on in order to make an entry for our firewall 
* After making the new configurations our fw01 and ad01 server are both in our reverse lookup zone 
* After this we had to create a named domain users on ad01, one had to be a admin and other regular user 
* In order for our wks01 to join adie.local we had to change its DNS to my ad01's address 
* Now we are able to do a couple commands such as ping addresses however can't ping our firewall host name because It is not a domain joined system yet 
* Now we needed to join my wks01 to my new domain, to do this we had to configure under the "computer name" and change it to domain instead of workgroup. after clicking domain I simply put my domain which was just my name. 
* Now my wks01 has been added to my domain, my two new users have been added and after that I used my regular domain user account to sign back into my wks01 in order to do nslookup commands. 
# Key Takeaways 
* Create a new zone when trying to make a new host because the device needs to know the network the new host is in 
* Server manager desktop app is a good and easy way to manage and change network configurations 
* Make sure to remember all different passwords in case of emergency and to recover any lost data 
* AGAIN make sure cabling is current before touching anything else
# Troubleshooting 
* MAKE SURE FIREWALL IS POWERED ON 
* Anytime a newly reconfigured some parts of my network and it didn't work I would restart my system then it would be good to go 
* I had to create a new domain user or else I would not be able to sign in as a regular domain user rather only a administrative user  