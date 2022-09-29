# Steps to secure ssh 
* First you want to go into your NANO text editor by doing command "sudo nano /etc/ssh/sshd_config" 
* This will bring you into the NANO text editor and if you scroll down you will see "PermitRootLogin Yes" 
* Change that to no 
* Once changed, ctrl o is to save editing changes and ctrl x to quit 
*  Then you going to want to restart your sshd servies by typing "systemctl restart sshd.service" 
* Once that is finished to see your logs you can type command "cat /var/log/secure | grep "not met" 
* Then you are finished, if you want to undo go through same process and change that "no" to a "yes" 
