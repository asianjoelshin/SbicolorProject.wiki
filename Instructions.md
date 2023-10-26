# Linux
If you havent done so please set up a Linux environment for this project. I work on a Windows OS. Therfore, I use Ubuntu to activate work in a linux environment. If you need to install, please navigate through this tutorial: https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-10#1-overview. After installation, open up your terminal and your ready for the next step.

# Miniconda
We will work in a conda environment. Miniconda is a smaller version of Anaconda where it only have conda, Python, pip, and other few packages installed. Mainly we are interested in Python. 
1) Navigate to this link: https://docs.conda.io/projects/miniconda/en/latest/
2) Under 'Latest Miniconda installer links', right click the name of the OS platform you have. Because I have Linux downloaded from Ubuntu, I will right click on the 'Miniconda3 Linux 64-bit' and click 'Copy Link Address' (https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh)
3) Go to your terminal and type this command to download:
`wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh`
4) See if you have downloaded the file by simpling using the command `ls`. Here we have `Miniconda3-latest-Linux-x86_64.sh`
5) Run this command:
`sh Miniconda3-latest-Linux-x86_64.sh`
6) Please note where and what path your miniconda is installed in. You can simply type `echo $PATH` to see all your paths
7) Refresh your terminal and you should have something like this: `(base) ........`

# Muscle
Working in an environment is important. As the environment has all the tools you will need. Here we will create an environment called `Muscle` and we will download the Muscle packages into this environment.
1) In your `base` environment, run this command:
`conda create -n Muscle`
2) Activate that environment by running this command:
`conda activate Muscle`
3) You should see this: `(Muscle) ..........`
4) Navigate too this link: https://drive5.com/muscle/downloads_v3.htm
5) Because we have a Linus OS, we will download the 64 bits version by right clicking on `muscle3.8.31_i86linux64.tar.gz` and click 'Copy Link Address'
6) In your Muscle environment, run this command:
`wget https://drive5.com/muscle/downloads3.8.31/muscle3.8.31_i86linux64.tar.gz`
7) Run the `ls` command to check if muscle file downloaded
8) Unzip the `.gz` file by running this command:
`gunzip muscle3.8.31_i86linux64.tar.gz`
9) `ls` command to check and run this command if you have a `muscle3.8.31_i86linux64.tar`:
`tar -xf muscle3.8.31_i86linux64.tar`
10) Run this command next: 
`chmod +x muscle3.8.31_i86linux64`
11) Create a directory and move the execuatble file into it by using this command:
`mkdir Muscle`
12) Move the executable file into `Muscle` directory:
`mv muscle3.8.31_i86linux64 Muscle/`
13) Navigate into the `Muscle` directory by doing `cd Muscle`
14) To make things easier lets change the name of `muscle3.8.31_i86linux64` to `muscle` by running this command:
`mv muscle3.8.31_i86linux64 muscle`
15) Add the path of `muscle` by first getting the path:
`readlink -f .` 
16) Your path should look something like this: /home/{$USER}/Muscle
17) Head back to your parent directory by simply running `cd` and run this command:
`nano .bashrc`
18) Navigate to the bottom of the text file and add this line:
`export PATH=$PATH:/home/{USER}/Muscle`
19) Hit `Ctrl + X`, `y`, and `enter` to save
20) Run muscle command by: `muscle --version`
