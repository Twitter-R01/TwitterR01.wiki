For the current project, we use the "Bridges-2" system at Pittsburgh Supercomputing Center (PSC).

### Prior to connecting to Bridges-2, you need to set up an XSEDE account:
1. Go to the [XSEDE account registration page](https://portal.xsede.org/my-xsede?p_p_id=58&p_p_lifecycle=0&p_p_state=maximized&p_p_mode=view&_58_struts_action=%2Flogin%2Fcreate_account) and sign up. 
2. Once the account is set up, contact Alycia Carey to be added to the Twitter R01 project. 
3. Wait a few days for account set-up and to be added to the Bridges-2 system.

### Log in to Bridges-2 and set up your home folder:
1. First set up your Bridges-2 password by visiting the [PSC Password Change Utility](https://apr.psc.edu/) site.
2. Reference the [Bridges-2 User Guide](https://www.psc.edu/resources/bridges-2/user-guide-2/) for additional details on how to connect to the Bridges infrastructure.
3. Upon logging in to Bridges-2, you should be in your Home folder. You can return to this folder at any time by entering `cd ~` at the command prompt.
4. Set up your home folder so that other users from the project group can _read_ and _execute_ files and subfolders:
```
cd ~
chmod -R u=rwx,g=rx,o=x .
```
_**Note:** If you add additional files or subfolders later on, you may need to update permissions for these individually._

Your home folder is a good place to store code repositories or other resources that you frequently use. DO NOT attempt to store large amounts of project data here. There is a separate file system called Ocean, which is mounted to Bridges-2, for large scale data storage.   

### Navigate to Ocean and set up your user folder there:
Each user has a separate folder on Ocean, which is associated with the project group. Total storage space is limited by the annual allocation grant provided by PSC and is shared among all users of the project group. If you have concerns about storage limitations, ask Alycia to provide further information. Overall, please avoid duplicating large amounts of data in your Pylon5 folder if they are already in someone else's Ocean folder. As long as folder permissions are set appropriately, you should be able to read and execute from others' folders without duplicating data unnecessarily. 
1. Navigate to your Ocean folder, as `cd /ocean/projects/sbe180010p/<username>`
2. Set up sharing of files and subfolders, as `chmod -R u=rwx,g=rx,o=x .`
