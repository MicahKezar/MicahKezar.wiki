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
