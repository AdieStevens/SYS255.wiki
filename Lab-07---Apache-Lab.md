# Setting up web01
* First I had to configure web01, to do that I had to user my too nmtui, this is where I did my network configuration of my ip address, gateway, dns, and hostname. 
* Then I had to go into my ad02 to configure my web01 into my domain name server 
* From there I had internet and was ready to continue 
* I then had to make a named sudo user 
* After adding my username I had to do the command "usermod -aG wheel adie" in order to add it to the sudo user wheel group 
# Apache Installation and firewall-cmd configuration 
* First we need to install httpd package using yum 
 -yum install httpd
* Then you need to start it and restart it a whenever making changes or when you first download it, refer back to these three commands 
 - systemctl httpd start 
 - systemctl httpd restart 
 - systemctl httpd reload 
* Once you have finished that we now have to add PERMANENT ports 83/tcp and 443/tcp 
 - firewall-cmd --zone=public --permanent --add-port=83/tcp 
 - firewall-cmd --zone=public --permanent --add-port=443/tcp 
* now you might have to use one of those commands to restart or start httpd for our firewall
 - firewall-cmd --list-all 
* This command is to view your ports and see if it worked 
* After this you can browse to your hostname throguh wks01 
# Linux Domain Join 
* We want our Linux to join our domain that way we can manage these two different systems together instead of seperate making it a lot easier and more efficient 
* In order to do this we have to install realm using yum again
 - sudo yum install -y realmd samba-common oddjob oddjob-mkhomedir sssd
* Now we still want to use those three 'systemctl' commands above however for realmd, this is works really well with trouble shooting 
 - to check status you can do 'systemctl status realmd' this will show you if your service is running
* Now that our realm is working we want to join realm 
 -realm join --user=adie-adm@adie.local adie.local (replace your your domain with my name that I used)
* Then after this you can type 'realm list' and if done correctly you should see your domain name in the list
* This has now put our yourname.local onto our active directory so that way we can manage both together. 
* To prove this you can go into active directory users and computers and you will see your 'web01-yourname' in there with your other windows computers. 
# Troubleshooting 
* As always cabling, make sure it matches your firewall 
* 'systemctl' command is a life savior if you are ever unsure of if your service not running use 'systemctl status (service of choice)' to see if it is even turned on 
* Duckduckgo is your best friend and can help you with any commands you are unsure of in linux 
