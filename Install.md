## VirtualBox and Ubuntu VM

1. Download [VirtualBox](https://www.virtualbox.org/wiki/Downloads)

    * Select the operating system that you are _currently_ running (your "host")

2. Download [Ubuntu Desktop 16.04 LTS](https://www.ubuntu.com/download/desktop)

    * Select "Not now, take me to the download"

3. Open VirtualBox

4. Click New

   * Name the VM something. 

   * Type: Linux
   
   * Version: Ubuntu (64-bit)

5. Select memory size (1024 or 2048 MB)

6. Create a virtual hard disk now

   * VDI

   * Dynamically allocated

   * Select disk size (10 - 20 GB)

7. Click Start

7. Select the ubuntu-16.04.3-desktop-amd64.iso file you just downloaded

    * Click Start


7. Walk through Ubuntu installation

    * Select English and click "Install Ubuntu"

    * Check "Download updates while installing Ubuntu" and click "Continue"

    * Keep "Erase disk and install Ubuntu" checked (this will **NOT** delete your host operating system) and click "Install Now"

    * Click "Continue" if asked to write changes to disk

8. More Ubuntu Installation

    * Select your region and click "Continue" (should be default)

    * Select "English (US)" for keyboard layout and click "Continue" (should be default)

    * Name your computer, give it a password and click "Continue"

8. Wait...

8. Click "Restart Now"

8. If prompted to "Please remove the installation medium, then press ENTER:" just press enter

9. Install VirtualBox Guest Additions (full screen, shared clipboard, etc.). Once logged in, click "Devices" in the VirtualBox toolar then "Insert Guest Additions CD image..."

    * click "Run", type in your VM's password then click "Authenticate"

    * Press enter when finished

    * Enable bi-directional clipboard

        * In toolbar: Devices -> Shared Clipboard -> Bidirectional

    * Restart the VM (top right corner)

    * **NOTE:** If you do not see the "Insert Guest Additions CD image" option or this method does not work, follow this [alternative guide to install Ubuntu Guest Additions](https://virtualboxes.org/doc/installing-guest-additions-on-ubuntu/)

## Install Server Dependencies

**Note:** password is Ubuntu VM password and type "y" then hit enter when prompted

1. Open terminal ("Search your computer" from the dock and type "terminal")

2. Install [git](https://git-scm.com/)

    `sudo apt-get install git`

3. Install [node.js](https://nodejs.org/en/)

~~~
sudo apt-get install nodejs
sudo apt-get install npm
sudo ln -s /usr/bin/nodejs /usr/bin/node
~~~

4. Install [MySQL](https://www.mysql.com/)

    * Run the command

    `sudo apt-get install mysql-server`

    * Use blank root password for all (about 3 enters in total)

    * verify

        `sudo mysql -uroot`

        * **Note:** blank password

        * **Note:** "exit" or Ctrl-D to exit MySQL prompt

        `mysql -u auth -p -h ec2-13-59-191-87.us-east-2.compute.amazonaws.com`

        * **Note:** use given password


### TODO: more requirements (bower, angular, etc.)

5. Install Bower

    `sudo npm install -g bower`

## Setup Repo

1. [Setup git ssh key](https://github.com/jmcusick/speedruns/wiki/Setup-Git-SSH-Key)

11. Pull repo from github
    
~~~
cd ~/Documents
mkdir gsa
cd gsa
git clone git@github.com:jmcusick/speedruns.git
~~~

3. **Add credentials file (see discord)**

## Change to Local Server

1. Open ~/Documents/gsa/speedruns/angular/package.json

1. Change "start" line to read:

    `"start": "http-server -a 127.0.0.1 -p 8000 -c-1 ./app",`

## Start Front-End Server

1. `cd ~/Documents/gsa/speedruns/angular`

2. `npm start`