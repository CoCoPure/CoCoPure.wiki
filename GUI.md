# Gui Setup

## 1.0 Format USB or hard drive

the first thing you need to do is format the disk, to do it automatically type diskformat but if you want to do it manually (to avoid problems) type mlformat. Now you will be greeted by a text informing you about possible commands. First, type list to display all disks, decide which disk you will use to store files, if you have chosen a USB pendrive (the same one with CoCo) so that the system does not damage your files on the computer's hard drive, you can type quit to exit and then diskformat to automatically format your USB drive, but if you want to instalki the system on your computer, it's better not to do it.

>[!NOTE]
>if you really want to install the system on your computer and not on a portable USB drive, use the mlformat command.

## 2.0 Setting up Gui Packages

### 2.1 Connect to wifi

To proceed further we need wifi but how to get it? it's simple On your **Android** phone, go to the settings and search for the USB tethering option, then connect the phone to the computer with a USB cable and turn on the previously mentioned USB tethering option. now you should have wifi.

### 2.2 Downloading Gui Packages

Okay, to have a desktop we need a few packages. so we need to download them from the Internet, the basic GUI package is ddp (Deafult Display Package) to download it, enter the command: ```pd install ddp``` in addition to the desktop, we need a dock, the best choice will be to install the dock and all other packages using the command ```pd install ddp-packages```
now that we have downloaded all the packages, just type `pd ddp-install` and the installation will start automatically

## 3.0 Setting up locales

It would be useful to set our locals now. Normally we do it via terminal, but thanks to ddp-packages we don't have to. First type ```pd ddp-packages-install``` then type ```ddp-gui``` Congratulations, you have just successfully installed the GUI. now just enter ```ddp-packages``` in the terminal and graphically set the location, date, language etc...
