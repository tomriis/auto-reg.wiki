Short walkthrough of the four steps needed to run software on the Center for High Performance Computing nodes: Getting an account, Logging into CHPC, downloading software and transferring data into your environment, and running your intended software programs as a job on a CHPC cluster.

The goal is to list on a single page the necessary info for each step and the corresponding shell commands to copy and paste. 

### 1. Getting an Account
*  Complete the CHPC account Application ([fill out form here](https://www.chpc.utah.edu/role/user/account_request.php))
*  Wait for approval by your PI or staff member at CHPC

***

[chpc's documentation](https://www.chpc.utah.edu/userservices/accounts.php) 

### 2. Logging into CHPC
_ssh_ (secure shell) into a computing cluster using your uNID (Windows computers must first install ssh)

`ssh -X u1209452@kingspeak.chpc.utah.edu`

* The **-X** flag enables the use of X11 for graphical applications.
* **kingspeak.chpc.utah.edu** can be replaced with any other cluster hostname i.e. ember.chpc.utah.edu, notchpeak.chpc.utah.edu, etc.
***
[video tutorial](https://www.youtube.com/watch?v=hP2GDWCTKg4)
### 3. Downloading your Software and Data
**Data:** Use _rsync_ for medium sized data transfers. (Windows may be limited to Graphical file transfers such as _WinSCP_ and _Cyberduck_, all three are discussed in video tutorial below)

`rsync [OPTIONS] SOURCE USER@HOST:DEST`

_File:_

   `rsync -hacvzP ~/Documents/file.nii u1209452@kingspeak.chpc.utah.edu:~/Path/To/File/file_renamed.nii`

_Directory:_

    rsync -hacvzP ~/Documents/data/ u1209452@kingspeak.chpc.utah.edu:~/Path/To/File_Directory/

* **-hacvzP** are the individual _rsync_ flags h,a,c,v,z,P. These simply give useful output to the user.
* **~/Path/To/File/** is the destination where you want to copy the source file.nii. ~/Path/To/File is a location you set up in your account's directory structure; the directory structure is constant across the various clusters. Thus, if you copy a file to kingspeak you can access it on ember, notchpeak, and all other clusters.

***
[video tutorial](https://www.youtube.com/watch?v=C7gQLktUCSY&feature=youtu.be)

**Software:**
Software from the internet can be installed using standard protocols like _wget_ and _git clone_.

Alternatively CHPC has a utility called _Modules_ which allows popular software packages like MATLAB, gcc, anaconda to be immediately placed onto the computing clusters. 

_Modules_ has two main commands:

the video below gives a 10 minute example of using _Modules_ to add software to your environment.

***
[chpc's documentation](https://www.chpc.utah.edu/documentation/software/modules.php), [video tutorial](https://www.youtube.com/watch?v=Cu6C5lNLDAY&feature=youtu.be)


**Customize Environment:**
To customize your environment it is heavily recommended that you edit .custom.sh instead of .bashrc or .bash_profile. .custom.sh will be run automatically at each login. 

 
### 4. Running Jobs on CHPC
 

 

 