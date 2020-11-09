[Go back to Home](https://github.com/LukasMert/Birbox_Owncloud_Python/wiki)

Before starting to run this script you must be **connected to the wifi** `WildLifeCamera` with the password `WilfLifeCamera`. You will also need to be **connected to the Raspberry Pi 4 with ssh**.

1.  Download the included .zip file and extract it in the /home/pi folder on your Raspberry Pi. You can use this in the ssh
  + First install git `sudo apt-get install git`
  + After this you need to clone the github repo `git clone https://github.com/LukasMert/Birdbox_Owncloud_Python.git`

2.  Open a command line interface and type: `sudo chmod 777 installationscript.sh`

3.  Run the installation script by typing: `./installationscript.sh` and wait a very long time...

4.  Go to `http://IpadresRaspberryPi/owncloud` and you will see a login screen from owncloud. The ipadres we used is `192.168.50.1`. You can directly go to http://192.168.50.1/owncloud

5.  First choose a **username** and **password** for your account and don't touch anything else.

6.  Click on "**Finish installation**". This will take a while but that is normal.

7.  If everything went right you are now in your ownCloud server.

8.  Click on the **right side** on your **username** and choose **Settings**.

9.  On your **left side** under **Admin** choose **Storage**.

10.  Choose a Folder name, pick "local" at External storage and at Configuration typ: `/mnt/USBDrive`.

11.  Go back to the ownCloud homepage and you will have your new folder where al your video's will be saved and synchronized.