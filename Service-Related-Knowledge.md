# Using Terminal Emulators & Text Editors
## What is a terminal emulator?
It's a computer program that simulates the functionality of a traditional physical computer terminal, allowing users to interact with a remote server or system through a text-based interface (usually ASCII). Two examples of Terminal Emulators are PuTTY, and SecureCRT. Both of which are very good. 

In order to connect via Serial, you need a Serial Cable, and a Serial to USB adapter. Once you plug it in, you can open Device Manager, and go to Ports (COM & LPT). In the dropdown menu, you will see the listed Serial Cable and its associated COM port. For example, it could be COM4.

Inside your Terminal Emulator (PuTTY or SecureCRT), you select Serial as the protocol, and change the port to the specific COM port. In this case, COM4. 

## Out-of-Band Settings
There are several settings that can be configured. Here are some default settings:
* 9600 BAUD
* 8 data bits
* No parity
* 1 stop bit

If you got the BAUD rate incorrect, you may notice either nothing at all, or a bunch of weird characters. 

## Text Editors and Configuration Files
A text editor is an application that is used to create text (Notepad, Notepad++, VIM, Nano, etc.)

You can run `terminal length 0` in the terminal to set the output length to unlimited. So now if you do a `show run`, you can see the entire running config without having to hit space bar every 5 seconds. 

When you highlight everything, it automatically copies. Then you can paste it into your favorite Text Editor. 

You can also use the "Receive ASCII" option in SecureCRT, and do a show run. The terminal output will be pasted into a file document. 

## Using TFTP Servers
tftpd64 from codeplex is a way to self-host your own TFTP server so you can send cisco update files to routers/switches. 

For server interface, you would want to use a wired connection. You can click the dropdown menu and select the network interface you want to use. Your router/switch has to have connectivity to the IP address of the network interface you're using. In the example, having an ethernet connection from your laptop to your router/switch. 

The last step is to navigate to the directory that you have your Cisco IOS images in. You can also change your base directory in the settings if you want to consistently point to the same directory by default. 

You can potentially speed up the TFTP session by clicking "Use anticipation window of ___ bytes." Some people report that it works very well, while others say it doesn't. 

Now from the router, you can run ```copy tftp: flash:```, then it will ask you for the IP or hostname of the device. Lastly, it will ask you for the source filename. You can skip the destination filename (to keep it the same). 

