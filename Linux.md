# Assignment Takeaways 
* Five common linux directories 
1. Boot Directory: This directory basically just has all the files that are essential to boot the system entirely 
2. Bin Directory: The bin directory has a lot of essential programs for your system to boot and run, it is also known to store all binary executables. 
3. Root Directory: The Root Directory is basically your directory where everything is stored on your device. 
4.Dev Directory: This is the device file, it will store these files that represent devices 
5.Home Directory: This is a home folder that is given to every user, it is the folder underneath your username and It will contain your data files
* Command "cd" to change directories 
* "Mkdir" command to create a new directory and "cp" command to copy a file, and "tree" command to show directories and where they are under 
* VIM and NANO are the two major text editors used in Linux 
* /etc/passwd is the file that contains list of users accounts in Linux and "cat" command provides contents of that file or others 
* "useradd" after the name to add new user 
* "grep" command to search for words or files as a pipe 
* Setting static IP address on CentOS: You first use the application on linux called “nmtui”. You would then go to the device name and hit ok (You travel through this menu using the up and down arrow keys). After this you go down to your IPv4, it will be set as automatic and you want to switch it to manual. After that you click on the show button across from IPv4. In there it will show your IP (You add netmask at the end of your address. Ex:10.0.5.2/24) , gateway, DNS, you go to each of these and click enter on top of them, and then you put in whatever addresses were assigned to you. Then you would add your domain if you have one.  
* A shell in Linux is the terminal users interact with 
* The difference between sudo and su: Both of these commands grant higher level privileges to the user, however, the big difference is “su” requires the information (password) of the account that is being targeted, however, the “sudo -i” command only asks for the user's password.  
* By using the command “info” you can get more information on a certain command if you are confused or what more info on it. This is what happens when you type “info tree” 
* Finally the "whoami" command will tell you the user on the system



