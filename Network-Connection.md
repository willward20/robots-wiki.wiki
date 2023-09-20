## SSH using Base Station Radio
You can SSH into all of the robots wirelessly using the yellow base station. 
1. Locate the gray base station antenna and screw it on to the outside of the base station. 
2. Open the case and connect the battery.
3. Press the silver switch on the outside of the case. You should see lights turn on on the microhard radio transmitter.
4. Turn on the robots. They will automatically connect to the radio after a few minutes. 
5. Connect to the base station radio network from your laptop/remote computer. (See the quick start guide for base station SSID)
6. In the terminal, SSH into each robot using `$ ssh USERNAME@ROBOT_IP` (see the Quick start guide for network information). When prompted, enter the password. 

If you are not prompted for a password, it means that the robot has not connected to the radio yet. Keep trying to connect until it works. It may take a couple of minutes. Ensure that you are using the correct IP address and that your computer is connected to the correct Wi-Fi network.

## Ethernet SSH Connection on Windows
If Wi-Fi is not available, you can still SSH into the robots from a Windows laptop using an ethernet cable by following these instructions.

* search "view network connections"
* then open the Control panel application "View network connection" 

<img src="https://github.com/willward20/robots-wiki/assets/84404674/2bd2e4a0-56fd-45e7-aa4e-7f00ba7ed524" width="900">

* right click "Ethernet"
* then click "Properties" in the drop-down menu

<img src="https://github.com/willward20/robots-wiki/assets/84404674/9f54cf76-fbe7-4101-b111-b5e9d3a30caa" width="300">

* click "Internet Protocol Version 4"
* click "Properties"

(Insert image here later)

* click "Use the following IP address"
* change IP address to match the robots, except the last number should be unique
* change subnet mask to 255.255.255.0
* click "OK"
* click "close"

## HDMI Connection
In the event that you are unable to log in to the robots remotely, you can connect an external monitor directly to each robot's CPU(s) and log in to a terminal. If a terminal login prompt does not automatically appear after the robot turns on (and instead you just see a blank screen with a blinking cursor in the top left corner of the screen), press CTRL-ALT-F2. After a few seconds, the login screen should appear. If not, just keep pressing CTRL-ALT-F2 repeatedly until the login prompt pops up. 

## Connecting to the ROS Network
In order to view images from each robot's camera and visualize data graphically, you will need to connect to the robots through the ROS network. After installing ROS on your remote computer, you need to add the IP address and hostname of each of the robot's computers to your laptop's `/etc/hosts` file. 

**NOTE:** This means that you must add the IP/Hostname for both the **primary** and **secondary** CPU's onboard the Husky. Camera and LiDAR publishing nodes are hosted by the secondary CPU, so you need the secondary CPU to be added to the hosts file in order to receive those messages on your remote laptop.

The end product should like this (CPU IP addresses and hostnames can be found in the quick start guides for each robot): 

<img src="https://github.com/willward20/robots-wiki/assets/84404674/4c052427-f977-43ac-a2af-1429de4b5c39" width=600>

Next, you need to set your laptop's ROS "master" environment variable equal to the hostname of the robot you want to receive data from. For each robot, this looks like:
* Jackal 1: `export ROS_MASTER_URI=http://Hostname-Jackal-1:11311`
* Jackal 2: `export ROS_MASTER_URI=http://Hostname-Jackal-2:11311`
* Husky: `export ROS_MASTER_URI=http://Hostname-Husky-pri:11311`

**NOTE:** Even though both of the Husky's CPU's are hosting ROS nodes, you only set the ROS_MASTER_URI to the primary computer. As long as you have both CPUs in your host file, you will be able to access topics published by both computers. Once you've set the ROS_MASTER_URI variable, you can check that you're receiving messages from both computers using `rostopic list --host`. This will list all of the current rostopics and divide them by host computer. 


