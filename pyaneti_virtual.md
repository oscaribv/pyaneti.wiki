# Use `pyaneti` in a virtual machine

You also have the option to use `pyaneti` via a virtual machine. You can find here a tutorial to use the [virtual machine with pyaneti](https://www.dropbox.com/scl/fi/m8foarpcywv244inv0dzp/pyaneti_virtual.ova?rlkey=nzcx4ybg3x3z7spek6paiyve7&st=1lb49t7g&dl=0) using [VirtualBox](https://www.virtualbox.org/).

### Download VirtualBox

The first step is downloading [VirtualBox](https://www.virtualbox.org/). The installation process should be straightforward. The example I will show here is running VirtualBox on a Linux machine with Ubuntu 20, but the process should be similar in different operating systems.

### Download the pyaneti_virtual.ova file

The next step is to download the file containing the virtual machine containing `pyaneti`. You can do it following this [link](https://www.dropbox.com/scl/fi/m8foarpcywv244inv0dzp/pyaneti_virtual.ova?rlkey=nzcx4ybg3x3z7spek6paiyve7&st=1lb49t7g&dl=0). Be aware that the file is 3.6 GB so the download can take some time. 

### Use pyaneti in the virtual machine

* At this point, you should have VirtualBox installed on your local machine. Open VirtualBox and you should find a window similar to this 

<p align="center">
  <img width = "500" src="https://github.com/oscaribv/oscaribv.github.io/blob/master/images/virtual_pyaneti/vp1.png"/>
</p>

* The next step is to import the pyaneti_virtual.ova file. Click on the _Import_ button at the top of the VirtualBox window and you should see a window like this. Here you have to indicate the path to the pyaneti_virtual.ova file in your machine, the name and location are likely different to the one shown in this example. Then press the _Next_ button.

<p align="center">
  <img width = "500" src="https://github.com/oscaribv/oscaribv.github.io/blob/master/images/virtual_pyaneti/vp2.png"/>
</p>

* You will see a window like this with a lot of information about the virtual machine being created. If you are happy with all the information given there, click _Import_. This step can take some minutes.

<p align="center">
  <img width = "500" src="https://github.com/oscaribv/oscaribv.github.io/blob/master/images/virtual_pyaneti/vp3.png"/>
</p>

* Once the virtual machine has been imported. You should see a VirtualBox window where the new pyaneti_mate environment should be listed. Select the pyaneti_mate environment and click on the _Start_ button at the top of the VirtualBox panel.

<p align="center">
  <img width = "500" src="https://github.com/oscaribv/oscaribv.github.io/blob/master/images/virtual_pyaneti/vp4.png"/>
</p>

* This will start the virtual operating system (Ubuntu 20 running on the Mate desktop). Wait some time until the OS is started and you will arrive at the login page. The username is _pyaneti_ and you can log in to the session with the password **pyaneti2**.

<p align="center">
  <img width = "500" src="https://github.com/oscaribv/oscaribv.github.io/blob/master/images/virtual_pyaneti/vp5.png"/>
</p>

* Now you have a minimalist desktop with only two icons, click on the Mate terminal icon 

<p align="center">
  <img width = "500" src="https://github.com/oscaribv/oscaribv.github.io/blob/master/images/virtual_pyaneti/vp6.png"/>
</p>

* Now you have a terminal environment where you can use `pyaneti`. The code is already installed and compiled, so you just need to move the pyaneti directory by typing `cd pyaneti/`

<p align="center">
  <img width = "500" src="https://github.com/oscaribv/oscaribv.github.io/blob/master/images/virtual_pyaneti/vp7.png"/>
</p>

* You are ready to run pyaneti! you can run the pyaneti test to be sure that the code is running, type `./pyaneti.py test`, and you should see pyaneti working

<p align="center">
  <img width = "500" src="https://github.com/oscaribv/oscaribv.github.io/blob/master/images/virtual_pyaneti/vp8.png"/>
</p>

From now on, you can follow the rest of the [wiki](https://github.com/oscaribv/pyaneti/wiki) to use `pyaneti` in this virtual environment.