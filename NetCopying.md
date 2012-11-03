Sometimes you won't have a USB stick handy to copy your newly build UQM .exe to. Perhaps you're using a VM and can't easily mount a USB stick. Fortunately, you can still copy your UQM executable over the network, to another computer or to the machine hosting your VM.

# Setting up VirtualBox for net copying
1. Start up the VirtualBox VM manager.
2. Go to the settings for your uqm-crossbuilder vm:
(!)[Screenshot of VirtualBox VM manager showing the configuration of a uqm-crossbuilder machine](http://plantmonster.homeip.net/~oldlaptop/uqm-build-appliances/screenshots/virtualbox-netconf-1.png)
3. Under the Network section, change Connection Method to 'Bridged adapter':
(!)[Screenshot of VirtualBox network configuration](http://plantmonster.homeip.net/~oldlaptop/uqm-build-appliances/screenshots/virtualbox-netconf-2.png)

# Using SFTP

### Windows
1. Download and install WinSCP: <http://winscp.net/eng/index.php>
2. (TODO: make a nice HOWTO with screenshots)

### Linux

#### Commandline way
1. Find out what IP address that the machine running uqm-crossbuilder has. You can do this by running <tt>sudo ifconfig</tt> in uqm-crossbuilder. It will output something like this (the number you want is the inet addr on eth0, in this case 192.168.1.36):

		eth0      Link encap:Ethernet  HWaddr 08:00:27:09:05:4c  
		          inet addr:192.168.1.36  Bcast:192.168.1.255  Mask:255.255.255.0
		          inet6 addr: fe80::a00:27ff:fe09:54c/64 Scope:Link
		          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
		          RX packets:1114 errors:0 dropped:0 overruns:0 frame:0
		          TX packets:142 errors:0 dropped:0 overruns:0 carrier:0
		          collisions:0 txqueuelen:1000 
		          RX bytes:125328 (122.3 KiB)  TX bytes:15380 (15.0 KiB)
		
		lo        Link encap:Local Loopback  
		          inet addr:127.0.0.1  Mask:255.0.0.0
		          inet6 addr: ::1/128 Scope:Host
		          UP LOOPBACK RUNNING  MTU:16436  Metric:1
		          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
		          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
		          collisions:0 txqueuelen:0 
		          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

2. Make sure you have the SFTP client installed on the machine you want to transer the Windows executable to. Most distros include it out of the box. If yours doesn't, please consult its documentation on SSH/SFTP and get a SFTP client set up.

3. On the machine you want to transfer to, bring up a command prompt and connect to uqm-crossbuilder. You should use a command something like this:

		$ sftp user@[INSERT UQM-CROSSBUILDER IP HERE]

4. You will now be prompted for a password. This is 'live' unless you changed it.

5. You can now use FTP commands to get the file you want. Type 'help' for more information.

#### GUI way
KDE, GNOME, and Xfce all provide sftp functionality in their file managers. For example, in KDE's Konqueror, you need to go to a URL that looks like this:

	sftp://user@[INSERT UQM-CROSSBUILDER IP HERE]/
