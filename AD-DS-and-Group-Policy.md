# Key takeaways from this assignment 
* IMPORT COMMANDS FOR TROUBLE SHOOTING AND CHECKING GROUP POLICIES 
1. Gpresult /r command: This will show your applied group policy objects
2. Gpupdate /force command: If at first you do not see your new policy added into your domain try gpupdate /force which will reapplie all policy settings  

* Computer group policy settings are applied when the computer restarts and the user group policy settings are applied when the specific user logins.  
* It is important for Windows Domain Controllers to replicate active directory information because if you want to update data or information in the active directory you also need it to be updated on your other Domain Controller therefore both active directory are the same. 
* The whole point of a OU is that we can apply group policy settings to specific users or groups and even computers within our domain that we created 
* If you want to create a group policy to test out on a certain account or computer before making changes everywhere you can accomplish this by making a test GPO in a completely separate OU. You do this by going to our service manager as we did in our previous labs, then you go into “Group Policy Settings”, in our forest where we manage our GPOs. From there you click the checked out copy of the GPO to be tested. You then take the GPO to the test OU and then click ok. From there you can test in your GPO in your separate test OU to see if these policies you want to apply are valid for your actual domain. Once you are finished you can delete the test.