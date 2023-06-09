# How to install ROS onto your computer.  

The Robot Operating System (ROS) is one of the most popular frameworks to program robots. 

Even though most computation can be handled on the board our robots, it's still very useful to set up ROS on your computer for development, testing, and visualization. ROS used to only be available for Linux (at least painlessly), specifically, on Ubuntu. However, thanks to recent developments on [RoboStack](https://robostack.github.io/) it can now run on Windows and Mac too. RoboStack builds an ROS environment on Conda; Other methods including using a VM like Parallel or Docker.

What’s Conda? It’s a Python environment similar to Anaconda but more barebones. It provides fast access to Python/Conda commands without a ton of extra packages pre-installed.

We’ll be using this [Github by RoboStack](https://github.com/RoboStack/ros-noetic) and this [installation guide.](https://robostack.github.io/GettingStarted.html#installation-mamba)  

## Windows OS

### ROBOSTACK ROS-Noetic on Windows 11

### Installing Mamba

If you already have Conda installed on your base environment, run the following command on the Command Prompt to install Mamba:  

`conda install mamba -c conda-forge` 

Otherwise, download the [Mambaforge installer](https://github.com/conda-forge/miniforge) for Windows x86_64. Double-click on the .exe file in File Explorer and follow the Installation Wizard until Mambaforge is completely set up. In the meantime, open up Command Prompt with Administrator permissions/rights.  

Alternatively, for a **non-interactive install**, execute the following command on the Command Prompt:  

`start /wait "" Mambaforge-Windows-x86_64.exe /InstallationType=JustMe /RegisterPython=0 /S /D=%UserProfile%\Mambaforge`  

_Be sure to change the directory of your Command Prompt to the same location as where the Installer application is._  

Also alternatively, running this command will create a shell script for Mambaforge:  

`wget -O Mambaforge.sh  "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Windows-x86_64.exe""`  

If the command does not work for whatever reason, consider using alternative commands such as _curl_ and _Invoke-WebRequest_.  

Execute the shell script on PowerShell: `bash Mambaforge.sh -b -p "${HOME}/conda"`

### Installing ROS

## MacOS

### ROBOSTACK ROS-Noetic on Mac Intel/M1/M2

### Install Mamba/MambaForge

The first step is to download Mamba or an equivalent (MambaForge or MiniMamba). Mamba is the C++ equivalent of Conda (Python). This should be done in your base environment.

**If you already have Conda downloaded, skip to the appropriate section. Otherwise, download Conda-Forge instead.**

Navigate to the _conda-forge_ website, a community project with a more barebones structure: [Conda Forge](https://github.com/conda-forge/miniforge)

Once here, follow the installation instructions at the bottom, using either the `curl` or `wget` commands in your terminal. 

Follow the instruction commands in your terminal. Repeatedly press enter in order to read through the license, before accepting it. It should install the correct form of mambaforge for your specific operating system.

**If you already have Conda, then you can download Mamba using the command:**

`conda install mamba -c conda-forge`

Note: Even if you have conda already installed, it’s common to face issues with M1/M2 computers. In this case, we suggest you use the MambaForge installer as written above.

Great! Now after using either approach, you should be able to use mamba commands. To test this, run `mamba info`.

If you have a command not found error, try running this command:

`export PATH=~/mambaforge/bin:$PATH`

If you have any other errors, try troubleshooting using this link: `https://robostack.github.io/FAQ.html`

### Create a Virtual Environment

Now that Mamba is installed, navigate to the appropriate directory (the fork of this project). Do not install Robostack in your main folder. 

Then, create a Virtual Environment using mamba:

`mamba create -n ros_env`

`mamba activate ros_env`

To properly set up the environment, run the following commands:

`# this adds the conda-forge channel to the new created environment configuration`

`conda config --env --add channels conda-forge`

`# and the robostack channel`

`conda config --env --add channels robostack-staging`

`# remove the defaults channel just in case. This might return an error if it is not in the list which is ok`

`conda config --env --remove channels defaults`

### Install ROS

Now that your environment is set up, install ros-noetic into the environment (ROS1)

`mamba install ros-noetic-desktop`

Then, deactivate the environment using `mamba deactivate` so that it installs, before reactivating it using `mamba activate ros_env`

Finally, install additional compilers/packages:

`mamba install compilers cmake pkg-config make ninja colcon-common-extensions`


And you're done! Ensure your ROS is set up correctly with the following commands:

`mamba activate ros_env`

`roscore`

and

`mamba activate ros_env`

`rviz`