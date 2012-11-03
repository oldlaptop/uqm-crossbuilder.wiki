Welcome to the uqm-crossbuilder wiki!

# Getting started

You must first record the uqm-crossbuilder ISO to a blank CD or set up a Virtual Machine.

## Virtual Machine method
1. Download the uqm-crossbuilder ISO image from the [Downloads](https://github.com/oldlaptop/uqm-crossbuilder/downloads) page.
2. Install Oracle VirtualBox from <https://www.virtualbox.org/> or on Linux via a package manager. The package is called "virtualbox"
3. Create a new Virtual Machine. You don't have to give it any other specs than assign some memory. 1024MB ought to be enough.
4. Start the Virtual Machine and give it the uqm-crossbuilder ISO image when asked
5. Follow the instructions below

## Windows XP/Vista CD method
1. Download the uqm-crossbuilder ISO image from the [Downloads](https://github.com/oldlaptop/uqm-crossbuilder/downloads) page.
2. Download and install ISO Recorder: <http://isorecorder.alexfeinman.com/isorecorder.htm>
3. Record the ISO image to a blank CD. The ISO Recorder website has a good tutorial for this: <http://isorecorder.alexfeinman.com/HowTo.htm>

## Windows 7 CD method
1. Download the uqm-crossbuilder ISO image from the [Downloads](https://github.com/oldlaptop/uqm-crossbuilder/downloads) page.
2. Use Windows 7's built in ISO recording ability to record the image to a blank CD. Microsoft gives instructions on this here: <http://windows.microsoft.com/en-US/windows7/Burn-a-CD-or-DVD-from-an-ISO-file>

Now you can reboot your computer with the CD in your drive. Hopefully you boot from the CD and get a nice boot menu, from which you can choose either 'Live 486' or 'Live 486 (failsafe)'. It is recommended to choose 'Live 486' unless this option causes serious problems.

If your computer does not boot from the CD, you probably need to alter your BIOS settings. A good tutorial for this is available here: <https://help.ubuntu.com/community/BootFromCD>

Once you have booted from the CD, you should get a Linux command prompt. Your home directory contains these files (you can see them with the ls command):

	cross-build.sh  uqm-0.7.0-source.tgz  uqm-win-alterations.patch  uqm-win-alterations.patch~

As you can see, we provide you with a copy of the UQM source code right out of the box. All you have to do is compile it!

First, extract the UQM source code with the tar command. You want to do something like this:

	tar -zxvf uqm-0.7.0-source.tgz

Now, you need to copy cross-build.sh into the UQM source directory you just unpacked. This special script tells UQM all about the cross compiler. The command you run will look something like this:

	cp cross-build.sh uqm-0.7.0/

Now, enter the UQM source directory:

	cd uqm-0.7.0

You are now ready to build UQM! Try this command to start:

	sh cross-build.sh uqm

Once it's all finished, you will need to copy the .exe file you just made to a USB disk, or your computer's hard drive. A good tutorial on how to mount a USB drive, ready to copy files, is available here: <http://linuxcommando.blogspot.com/2007/12/how-to-mount-usb-flash-drive-from.html>