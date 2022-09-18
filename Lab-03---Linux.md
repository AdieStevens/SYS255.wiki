# Lab Overview 
* First I had to networking my dhcp01 which I did through nmtui application which is pretty straight forward
* Then had to add a named user who is a member of the wheel group
* Sense I set up my dhcp01 device in our 10.0.5.0/24 network I was able to ping ad01 and fw01 so then I knew my networking was right 
* Then had to go back to last weeks lab into my ad01 to add my dhcp01 to add A and PTR records for dhcp01, I did this through service manager ( I talked about this in last lab) 
* Then once I had an A and PTR record for dhcp01 I was able to ping dhcp01 hostname from my wks01 
* Then I wanted to remote access my dhcp01 from ad01 
* Did this using the SSH command in PowerShell  
* Learned a lot about sudo 
* Then we used the command "history | head -n 10" to view our first 10 commands record in my history file 
* Then we learned the ".bash_history" command to view old commands we put in earlier 
* It showed us some security implications, first it is good to have this because we can look at our history and see if any malicious activity was going on, however, it is also a little scary because if we did not clean up our history someone else could see everything we have done. 
* Finally here are three new and important linux commands I learned 
* Find command: Looks for files in your home directory whether that is in home directory or subdirectories 
* Df Command: With this command you get an instant report on how much disk spaces usage on your system 
* Chown command: This command will let you change or give authority to a file to someone else or even yourself if you are on a different system. 

# Key Concepts 
* We can go into our ad01 and add more A and PTR records for different devices to be on our domain name server 
* Remote connect with SSH command in PowerShell 
* History is useful, however, it is also important to clear your history once you are finished using it so it doesn't haunt you later on 
# Trouble Shooting 
* As always cabling 
* If you want to use the SSH command in PowerShell, you cannot be using x86 or ISE 
* Snapshots are very important so if you make a mistake you can always go back and start from scratch 
* This one is a funny one, however, the "ls" command is not the number 1 it is the letter L 
