Sometimes you won't have a USB stick handy to copy your newly build UQM .exe to. Perhaps you're using a VM and can't easily mount a USB stick. Fortunately, you can still copy your UQM executable over the network, to another computer or to the machine hosting your VM.

# Using SFTP

### Windows
1. Download and install WinSCP: <http://winscp.net/eng/index.php>
2. (TODO: make a nice HOWTO with screenshots)

### Linux

#### Commandline way
1. Find out what IP address that the machine running uqm-crossbuilder has. You can do this by running <tt>sudo ifconfig</tt> in uqm-crossbuilder:

	command/output here

2. Make sure you have the SFTP client installed on the machine you want to transer the Windows executable to. Most distros include it out of the box. If yours doesn't, please consult its documentation on SSH/SFTP and get a SFTP client set up.

3. On the machine you want to transfer to, bring up a command prompt and connect to uqm-crossbuilder. You should use a command something like this:

	$ sftp user@[INSERT UQM-CROSSBUILDER IP HERE]

4. You can now use FTP commands to get the file you want. Type 'help' for more information.

#### GUI way
KDE, GNOME, and Xfce all provide sftp functionality in their file managers. For example, in KDE's Konqueror, you need to go to a URL that looks like this:

	sftp://user@[INSERT UQM-CROSSBUILDER IP HERE]/
