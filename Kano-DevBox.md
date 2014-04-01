Kano DevBox is a VirtualBox environment to develop Kano applications. 

##Installation and setup

1. Download and install the lastest VirtualBox 4.3 for your system (OS X, Linux or Windows):
https://www.virtualbox.org/wiki/Downloads
![VirtualBox download page](http://i.imgur.com/1mCOfAq.png)

2. Create the network adapters (you only need to do this once):
 - Launch VirtualBox
 - Go to Preferences > Network
 - In NAT Networks tab, click [+], accept default
![NAT Networks](http://i.imgur.com/GPC0nfl.png)
 - In Host-only Networks tab, click [+], accept default
![Host-only networks](http://i.imgur.com/7oUMiAX.png)

3. Download Kano-Devbox image from:

4. Import Kano-Devbox image
 - In VirtualBox select File menu > Import Appliance
 - Select the OVF file
![Select OVF file](http://i.imgur.com/z5eoO11.png)

 - Click Import
 - ![Import OVF file](http://i.imgur.com/GLQOQJW.png)

5. Make a snapshot
 - Click on the Snapshots button
 - Click on the camera icon
 - Name it "start" (for example)
![Snapshot](http://i.imgur.com/puWufgH.png)

6. Now you are ready to start the dev environment!
  - Simply click Start
![Start](http://i.imgur.com/1I8f9q4.png)
  - Happy development!

Note:
VT-x is needed, if not, please enable it in BIOS.
If not possible, please use our non-VT-x image.