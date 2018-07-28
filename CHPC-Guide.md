Simple walkthrough of the four steps needed to run software on the Center for High Performance Computing nodes: Getting an account, Logging into CHPC, downloading software and transferring data into your environment, and running your intended software programs as a job on a CHPC cluster.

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
#### Data: 
Use **rsync** for medium sized data transfers. (Windows may be limited to Graphical file transfers such as _WinSCP_ and _Cyberduck_, all three are discussed in video tutorial below)

`rsync [OPTIONS] SOURCE USER@HOST:DEST`

_File:_

    rsync -hacvzP ~/Documents/file.nii u1209452@kingspeak.chpc.utah.edu:~/Path/To/File/file_renamed.nii

_Directory:_

    rsync -hacvzP ~/Documents/data/ u1209452@kingspeak.chpc.utah.edu:~/Path/To/File_Directory/

* **-hacvzP** are the individual _rsync_ flags h,a,c,v,z,P. These simply give useful output to the user.
* **~/Path/To/File/** is the destination where you want to copy the source file.nii. ~/Path/To/File is a location you set up in your account's directory structure; the directory structure is constant across the various clusters. Thus, if you copy a file to kingspeak you can access it on ember, notchpeak, and all other clusters.

***
[video tutorial](https://www.youtube.com/watch?v=C7gQLktUCSY&feature=youtu.be)

#### Software:
Software from the internet can be installed using standard protocols like **wget** and **git clone**.

Alternatively CHPC has a utility called **Modules** which allows popular software packages like MATLAB, gcc, anaconda, and much more to be immediately placed onto the computing clusters. 

* Set up modules on your system by copy and pasting the lines below. This is a one time step that configures the module environment.

    `cp /uufs/chpc.utah.edu/sys/modulefiles/templates/bashrc ~/.bashrc`
    
    `cp /uufs/chpc.utah.edu/sys/modulefiles/templates/tcshrc ~/.tcshrc`


* Modules has four main commands:

    `module avail` will show you what software you can immediately load

    `module load matlab` will immediately load the given software name (in this example matlab but could be gcc, python, etc.)

    `module list` shows what packages you already have installed

    `module spider` allows you to search for a software package to load and gives instructions for how to load it. Simply follow module spider with an approximation of the desired software's name i.e. 'module spider matl' will find matlab and instruct you of the full name to load it. 

the video below gives a 10 minute example of using the `module` command to add software to your environment.

***
[chpc's documentation](https://www.chpc.utah.edu/documentation/software/modules.php), [video tutorial](https://www.youtube.com/watch?v=Cu6C5lNLDAY&feature=youtu.be)

#### Customize Environment:
If you want to customize your environment it is heavily recommended that you edit .custom.sh instead of .bashrc or .bash_profile. The .custom.sh script will be run automatically when login. 

* Set up the default CHPC environment from which you can modify by copy and pasting this lines in your terminal:

    `cp /uufs/chpc.utah.edu/sys/modulefiles/templates/custom.sh ~/.custom.sh`
    

    `cp /uufs/chpc.utah.edu/sys/modulefiles/templates/custom.csh ~/.custom.csh`
 
### 4. Running Jobs on CHPC
 
There are two ways to run a software program on the CHPC resources: _interactive_ and _batch_.
* **Interactive** simply gives you console access on CHPC compute nodes. It sets up a terminal in which the operations you run in the terminal use the CHPC resources. 
* **Batch** is running a script that 1) Specifies CHPC resources to use 2) Configures the environment 3) Runs your software program with the specified resources. The batch script is run with the command `sbatch` after which the CHPC resources are allocated and used to run the commands in the script.
  
#### Interactive
To start an interactive job:

    srun --time=2:00:00 --account=owner-guest --partition=ember-guest --nodes=2 --ntasks=32 --pty /bin/bash -l

* **--time** The time you allot for a session (hours:minutes:seconds). Recommended to run only for 1-4 hours.
* **--nodes** recommended 1-2, 3-4 at most
* **--pty** sets up the type of shell you would like to run the interactive job in
* **--account** is an access group that gives you access to resources on the cluster
* **--partition**  is a logical unit which breaks up the cluster into groups based on the qualities or traits of different nodes.

Once this runs you are allocated the resources and switched to a different terminal which you can see on the command line. For example:

   `[u1209452@ember2:]$ srun --time: 2:00:00 ...`
 
   `[u1209452@em037:]$`

Now any command you type will use the computing resources you allocated in the `srun` command. Use the command `exit` at anytime to quit the session and release the CHPC resources.

***

[video slurm basics](https://www.youtube.com/watch?v=49DzPT9HFJM), [video slurm interactive jobs](https://www.youtube.com/watch?v=U2Bpg4sZ8Xg)
#### Batch

Below is a template for a batch script. It allocates the resources with the same flags as the interactive job, however they are just written into the script and called with the #SBATCH directives. Any environment setup can be done before or after the run command is executed.

    #!/bin/bash
    #SBATCH --time=5:00:00
    #SBATCH --ntasks=32
    #SBATCH --nodes=2
    #SBATCH --account=owner-guest
    #SBATCH --partition=ember-guest
    #SBATCH -o outfield_%j.out      #name of the stdout, using the job number (%j)
    
    # set data and working directories
    setenv WORKDIR $HOME/mydata
    setenv SCRDIR /scratch/kingspeak/serial/UNID/myscratch
    mkdir -p $SCRDIR
    cp -r $WORKDIR/* $SCRDIR
    cd $SCRDIR

    # load appropriate modules
    module load intel impi 

    # run the program
    mpirun -np $SLURM_NTASKS my_program > my_program.out #-np flag gives number of processes
    #alternatively to mpirun you can use srun 
    #i.e. srun my_program > my_program.out
    # OR run program directly 
    # python python_file.py > my_program.out

    #copy data from scratch to home directory if needed

    #clean up environment
    rm -rf $SCRDIR

***

Run your batch script (for example myscript.slurm) with _sbatch_

`sbatch myscript.slurm`

Check on the status of your job with _squeue_

`squeue -u 1209452` 

***

[chpc's slurm documentation](https://www.chpc.utah.edu/documentation/software/slurm.php), [video slurm batch jobs](https://www.youtube.com/watch?v=LRJMQO7Ercw&t=167s), [HelloWorld slurm example](https://www.chpc.utah.edu/documentation/guides/HelloWorldMPI.php) 
 