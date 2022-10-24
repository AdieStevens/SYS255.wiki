# Lab Overview / Key Notes 
* New VM 'FS01' as our file server 
* Need to connect this file server from ad02 using RSAT and add File Services 
* Gateway = firewalls LAN ip address 
* DNS = DNS servers IP 
* New Ip address 
* "sconfig" to go and change network configurations on fs01 
* Make sure configurations are set so that it is able to join your domain name server and communicate with your other VMs 
* Now we had to add file server resource manager on AD02 via features 
* Had to add our fs01-adie to our servers on our active directory 
* Had to create a new global security group in our ADs user and computers 
* Created one group called "sales-users" which only had one member - Alice 
* Then two new users in our users OU Bob and Alice 
* Add File server Resource Manager on fs01-adie via AD through server roles 
* Connect to fs01 through the file server resource manager to test command ran above which was just a firewall set rule group 
* Creating a new share through Shares in file and storage services, SMB quick share option, then leave the select by volume options default 
* Then had to create a shared named "Sales" while also looking at local and remote paths to the share to use for later because local path will be in your fs01 and remote path is via ad02
*Then configure settings 
* Then in "Customized Permissions" we need to assign the "Sales-USers" group created with full control custom permissions to the share, then remove "Everyone access to the share" that way only Alice the person in our specified group can see what is going on in this group. 
* Then we just had to test access for Bob and Alice, by going into our share file "sales" and having Alice created a little note for her to see or others in the group.
* Then we signed in via Bobs account to see if we could see the message that Alice sent which we could not, if you could that means that your "Sales" file is shared with everyone and not specified to a certain group 
# Deliverable #5 
# Trouble Shooting 
* REMEMBER: The local path to the share file we created earlier because you will need to add it in your network file on ad02 or else you will not be able to find it. You have to do this on Alice AND Bobs account 
* Take notes of passwords and logins for creating new users, having to go back into our AD and find those out is time consuming and a pain 


