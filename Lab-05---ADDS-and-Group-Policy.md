# Key Notes 
* Goal: Create an Organization unit, create group policy that enforces certain options, apply these settings 
* After we made our organization unit, with accounts, computers and groups within then we added our users 
* Drag your work station into our computer folder in which where you want to apply these policies 
* Add global security group through groups folder and only add those who you want to be in that group 
* Then create a GPO in our domain 
* Make sure in its security policy you add who you want to and remove who you don't want this to apply to 
* Then make sure apply group policy is unchecked in your advanced settings 
* Once we have done these steps and defined who this policy applies to we can author what the group policy actually does 
* We then go into our GPO and click whatever service we want to apply whether that be removing recycling bin or making are last user login not show, make sure you enable whatever function you are doing. 
* Then we can go into our wks01 in which we defined our group policies and see our changes! 
* 'gpresult /r' will show our applied group policy objects 
* 'gpupdate /force' and gpresult /scope computer /r' will show the new policy you created (whatever you named it) (Also run those commands as administrator even if already on admin account) 
