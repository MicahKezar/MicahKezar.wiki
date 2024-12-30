# Intro to Cisco IOS
Cisco develops different software for different platforms
Most current Cisco devices use IOS-XE or IOS-XR
The CLI is simply a text-based method of interacting with software. There is no GUI, just a command line interface (CLI).

## There are 3 main objectives of the CLI:
* To issue commands for monitoring and verification (```show```, or ```sh``` commands)
* To view real-time operation of protocols/features (```debug``` commands)
* To issue commands to the cisco device for management (```configuration```, or ```conf``` commands)

## Accessing the CLI
There are multiple ways to access the CLI of a Cisco device. 

The most common case is the "Console Port". Once you configure the device, you can use other protocols to access the router/switch remotely. You can use:
* Telnet
* SSH

## CLI Command Features
Cisco IOS commands follow the structure of: command + keyword + argument
You can also abbreviate commands. Instead of typing ```show ip interface brief```, you can do ```sh ip int br```.

The commands are also hierarchical. There's global mode, interface mode, and line mode.

**Router(config)#** - Global Config Mode

**Router(config-if)#** - Interface Config Mode

**Router(config-router)#** - Router Config Mode

## Additional Notes
```end``` does the same thing as ```exit``` in global configuration mode, except ```end``` brings you all the way back to the Privileged EXEC mode. 

# Copying Config Files
We are going to go over the process of reverting back to a default configuration file, copying config files to your PC, and then copying config files from your PC.

## Factory Resetting Router Config
To bring a switch to a factory default state on a router, you can simply type ```write erase```, or ```wr erase```. This erases the NVRAM content.

The command ```erase startup``` is another preferred method.

Lastly, there's the running config. To clear it, you need to ```reload``` the Router. 

## Factory Resetting Switch Config
On a switch, the process is almost identical. 
After you run ```write erase```, you need to erase the ```vlan.dat``` file. The VLAN and VTP stuff will still be on the switch otherwise. 

To delete it, you type ```delete flash:vlan.dat```. Be very careful with this command. Deleting ```flash:``` would be disastrous. Afterwards, you can ```reload``` the switch. Don't save the configuration. 

## Saving New Config to Flash Memory
If you ever want to convert a switch back to a default configuration, you can save the new running config to flash memory.

To do this, type ```copy run flash:[insert name here]```. We can do ```copy run flash:default-config```

### Read Config Before Swapping
To read your newly saved configuration file, you can type: ```more flash:Test-Config```.

## Replace Running Config With Newly Saved Config
To revert back to this file, we can do ```config replace flash:default-config```. This will replace the running config with the default-config we made. 

When you use config replace on a switch, it does not affect your VTP file. You aren't TRULY going back to a default configuration. 

## Save Config to PC
There are multiple ways to save your config.

### Text Editor Method
One easy way you can do this is by opening up a text editor. If you only want to copy a part of the config, you can highlight the ```show run``` output, copy, and paste it into notepad. 

The command ```terminal length```, or ```term len```, sets the amount of lines the console will output before you get hit with the  
`--More--` marker.

### SecureCRT Method
In your Cisco CLI, get ready to run your ```show run```. Go to SecureCRT, go to Transfer, Receive ASCII. Save it to your desktop, and give it a name. Click receive. 

The moment you click it, anything that is shown on the monitor will be captured as a text file. Since you already have   
```show run``` ready to send as a command, you can just run the command. 

Then go back to Transfer, uncheck Receive ASCII. The entire config has now been saved. It will save as a .file, but you can use notepad to open it. 

## Send Config From PC to Router/Switch
All you have to do is copy the config file, go to your CLI, type in ```conf t```, and right click paste.

### SecureCRT Method
You can go to to Transfer, Send ASCII, and select the .file you originally got from the Receive ASCII step. It will run the file into the SecureCRT window.

You may have an issue where you were not in a privilege exec mode when running the config. Ensure you either run ```enable``` and ```conf t``` in the terminal, or you can add those commands to the config file by adding:  
```
enable
!
conf t
!
```

# Basic Cisco IOS Software Commands
There are several "Quality of Life" commands that should be known when configuring a Router or Switch.

## Preventing Syslog / Event Messages From Interrupting The Commands You Type
The first basic command we'll learn is to solve the issue of SYSLOG messages popping up while you're typing in commands in the CLI. 
If you go to ```line con 0```, you can type ```logging synchronous```. This will keep the command you're typing in-tact and wont merge lines. 

## Prevent DNS Resolution Attempts for Invalid Commands
To do this, go into your ```conf t```, and run ```no ip domain-lookup```.

## BANNER!!!!!!
This is the best command ever. After the typical "Authorized Use Only" Warning, One of my favorite things to say is "Violators will be subnetted into a thousand little pieces and sent forcibly through the Network Layer."

But the command for the banner/motd is ```banner motd [delimiter]```  
You can also do ```banner login [delimiter]```  
For the delimiter, put a symbol down. For example,   
```
Router(config)# banner motd # 
Enter TEXT message. End with the chartacter '#'
Router(config)# One Line
Router(config)# Another Line
Router(config)# End #
```

## Monitoring Interfaces
There are several ways to monitor or view your interfaces. 

### Display IP Addresses and Interface Status
You can do: ```show ip interface brief```. This will show every Interface with its assigned (or unassigned) IP Address. It will also tell you if it was manually configured, and the status of the port. 

### Display Layer 2 Interface Status
To display the Layer 2 Status, you can do ```show interface [Fast/Gigabit]Ethernet x/x```. 

### Display Switchport Operating Mode and Trunking Info
On Multi-Layer Switches, you can see what the switchport mode is set to. In this case, try:  
```show interface GigabitEthernet 0/0 switchport```  

However, if it says Switchport: Disabled, then that port has no switchport set up:
```
!
interface GigabitEthernet0/1
  no switchport
  ip address 1.1.1.1 255.255.255.0
end
```
This means that port is a Layer 3 Routed Interface, hence why it has an ip address and subnet mask. 

### Display VLAN Trunks
The command is as simple as typing ```show interface trunk```.

### Display Routing Table
Again, the command is as simple as typing ```show ip route```.   
You have the codes at the top to specify how the route was found. R for Rip, O for OSPF, etc.

### Display all routing protocols
You can do ```show ip protocols```.   
This will give you a list of all the protocols being used by the switch. 

### Display Routing Protocol Neighbor Relationships
There are several Routing Protocols that create neighbor relationships, like OSPF, EIGRP, ISIS, BGP, etc. To see these neighbors, you can use:  
```show ip [protocol] neighbor```.

### Display Connected Cisco Devices
This protocol is periodically being sent out across the network to detect all of the Cisco devices on the network. The command will only show devices directly connected to you also using the cdp protocol.  
```show cdp neighbor```, (or ```show cdp neighbor detail``` for more information.)

### Display Memory Locations & File Names
This can be done with ```dir all```. Very simple. 

# Configuration Register
The configuration register is 16-bits located in the NVRAM.
It controls the boot characteristics of the router/switch
It starts with bit 00 and goes up to 15. Bit 04 is not used for anything. 

### The Hex Value by Default is 0x2102
The table below shows how each bit (whether enabled or disabled) can be found within the hex.

| Total Value (Sum of Bits) | **Bit 15** | **Bit 14** | **Bit 13** | **Bit 12** |
|---------------------------|------------|------------|------------|------------|
| **2**                     | 0          | 0          | 1          | 0          |

| Total Value (Sum of Bits) | **Bit 11** | **Bit 10** | **Bit 09** | **Bit 08** |
|---------------------------|------------|------------|------------|------------|
| **1**                     | 0          | 0          | 0          | 1          |

| Total Value (Sum of Bits) | **Bit 07** | **Bit 06** | **Bit 05** | **Bit 04** |
|---------------------------|------------|------------|------------|------------|
| **0**                     | 0          | 0          | 0          | 0          |

| Total Value (Sum of Bits) | **Bit 03** | **Bit 02** | **Bit 01** | **Bit 00** |
|---------------------------|------------|------------|------------|------------|
| **2**                     | 0          | 0          | 1          | 0          |

## **Bits 00-03**  
By Default, the bit positions are 00010.  

> Bits 00-03 controls when the device boots up if it's going to look for the cisco IOS image in flash memory, or if it's going to send out a broadcast netboot request trying to see if there's any TFTP servers with the IOS image, or if it will be in ROMmon.


## **Bit 06**  
Set to 0 by Default.  

> Causes system software to ignore NVRAM contents.  
>
> Why is this important?  
> Let's say you need to do password recovery on a Cisco device. If you don't know the enable password or the enable secret, you have to be physically next to the device. When you power cycle the device and hit the break key when its starting, it will boot into ROMmon.  
>
> From there, you can change your configuration register. If you set bit 06 to a 1, it will tell the device to ignore the startup-configuration file. This will give you access to enable mode. By default, the bit is set to 0. 

## **Bit 07**  
Set to 0 by Default.  

> If enabled to 1, it enables the "Original Equipment Manufacturer" (OEM) Bit. The only thing this does is remove the Restricted Rights Legend from the boot sequence. 
>
> Here's a beautiful screenshot of the Restricted Rights Legend I found online:
> ![image](https://github.com/user-attachments/assets/8136025c-7417-443f-b5a0-3e3dfc844329)

## **Bit 08**  
Set to 1 by Default.  

> Disables the break function. It only works for the first 10 seconds or so during the boot-up process. So if you want to get into ROM-On, you have to hurry up. Otherwise, it will not work.
>
> If you set it to 0, you can break at any time.

## **Bit 09**  
Set to 0 by Default.

> Uses secondary bootstrap. 99% of all Cisco Routers / Switches do not use a secondary bootstrap and Cisco advises against setting a secondary bootstrap. 

## **Bit 10**  
Set to 0 by Default.  

> Broadcasts IP with all zeros.

## **Bits 05, 11-12**  
Set to 000 (9600 baud) by Default.

> Defines the console baud rate.
> Most documents only mention bits 11 and 12. With those two bits, there was supposedly 4 baud speeds. But bit 05 has relevancy.  
> As a result, there's actually 8 possible baud speeds. All 3 bits set to 0 results in 9600 (default.) You can go up to a maximum baud rate of 115,200 if all 3 bits are set to 1. 
>
> What is this used for? For example, if someone removes your Cisco IOS and your flash memory IOS, then you'll have to use XModem or YModem to download your IOS image over the console port. They can be pretty big. It can take many hours if the baud rate is 9600. By changing the configuration register to set the baud rate to something higher, you can minimize the amount of time it would take. 

## **Bit 13**  
Set to 1 by Default.  

> Boots default flash software if network boot fails. 

## **Bit 14**  
Set to 0 by Default.

> Causes IP broadcasts to leave out network numbers.

## **Bit 15**  
Set to 0 by Default.

> Enables diagnostic messages and ignores the contents of NVRAM. If you have a startup-config, it will ignore it.  
> It gives you a bunch of additional information in the bootup process. 

## Modifying the Configuration Register
You simply go to the config terminal and use the command `config-register 0x0000`, or `confreg 0xFFFF`. 

The two most common 0x entries you will use are 0x2102, and 0x2142. 
* 2102 is the default. Load IOS from flash as normal. If there is a startup-config in NVRAM, start it up as normal. Set the baud rate to 9600. 
* 2142 This does everything 2102 does, except 2142 ignores the startup-config. It'll load IOS as normal, set the baud rate to 9600, but the '4' will ignore NVRAM / the startup-config.

# Performing Password Recovery
Note: Password recovery for Nexus Switches is very different. This will focus on Cisco Catalyst routers/switches.

If you don't know the `enable` password/secret, you can recover it. 

You cannot recover an enable secret. The best thing you can do is get back into the running-config and change it to something else, but you'll never be able to get it back.

For password recovery, it must be done physically on a console port with a laptop/pc. 

## Password Recovery on a Router
### Step One
Power Cycle the Router. All unsaved changes will be lost (not that it really matters, you can't access the switch in the first place.)

### Step Two 
Don't let it go through the complete boot sequence. As it's booting up, we want to break the process and get into ROMmon state.  
In SecureCRT, you can go to Edit -> Send Break.

### Step Three
While in ROMmon state, we want to change Bit 06 to a 1, so it ignores NVRAM (startup-config) changes. And if we remember, changing bit 06 to a value of 1 makes the total number for that hex spot 4 instead of 0.  
So, we can type into the ROMmon command line:  
```
rommon 1 > confreg 0x2142

You must reset or power cycle for the new config to take effect
rommon 2 > reset
```
When prompted to enter the initial configuration, type no. 

### Step Four
Import the startup-config by running `enable` and `dir nvram:`. 
Lastly, we can do `copy nvram:startup-config running-config`. Now that we've bypassed the enable blockade, we can run a conf t and change the secret to something we know. `enable secret SuperSecret`.

## Password Recovery on a Switch
This process is a little bit different than the router.

### Step One
Unplug the switch and plug it back in. Once you plug it back in, press the mode button on the front of the switch until the system light briefly blinks amber, then goes back to green. Once this is done, your switch will be in a different `switch: ` state. 

### Step Two
type in `flash_init`, followed by `dir flash:`. Inside this directory, we will want to `rename flash:config.text flash:config.text.old`. We can re-run `dir flash: ` to ensure it took the name.

### Step Three
We can type in the `boot` command, it won't find the configuration file, and we will be back in the initial configuration dialogue. Type no. 

### Step Four
Similar to the steps for the router, we do the same thing (except rename the config.text).
```
Switch>en
Switch#dir flash: 
Switch#rename flash:config.text.old flash:config.text
Switch#copy flash:config.text running-config
```

Now we can `enable secret` to a password we actually know.

# Upgrade Procedure for Cisco IOS
We are going to upgrade/downgrade the software using TFTP, tftpdnld, flash memory, and XModem.

The step-by-step procedure goes as follows: 
* Save the existing IOS image
* Download the new IOS to your laptop (or TFTP server).
* Choose to upgrade/downgrade the device either over the network or locally. (The process of upgrading/downgrading is exactly the same).

## TFTP
Make sure router/switch has an IP address, and that the router/switch can ping the TFTP server.
Delete existing IOS in flash if there is not enough memory

First things first, do `enable` followed by `show version`. In the output, you'll see what the System Image File is.  
Afterwards, if you do `dir flash`, you can see how much free flash memory space you have. 

### Step One
Make sure you have network connectivity on the Router/Switch. `show ip int br`, make sure it has an IP and that it's up, and ping your TFTP server (laptop).

The free program being used is TFTPd64 by Ph. Jounin. You point the Current Directory to where your Cisco IOS folder is, and make sure it's using the correct server interface. (In the example, the laptop on the given interface has the IP 1.1.1.2)

### Step Two
Now we can copy the IOS file. We will run `copy tftp: flash:`. It will prompt you for the address, (in this case, 1.1.1.2).  
Next, it will ask you if you want to change the destination filename. Just keep it the same. 
It should begin to download the IOS file from the laptop TFTP server to the Router/Switch. 
To verify, run `dir flash:`. Check to see if the newly downloaded file is there. 

When the device boots, it will boot the very first flash memory image it will find. To boot to a specific image, do `boot system flash:filename.bin`

## TFTPDNLD 
Same steps as TFTP but done in ROMmon mode. If you type `set` into rommon, you can see the boot image you're currently on. 
``` 
rommon 1 > IP_ADDRESS=1.1.1.1
rommon 2 > IP_SUBNET_MASK=255.255.255.0
rommon 3 > DEFAULT_GATEWAY=1.1.1.2
rommon 4 > TFTP_SERVER=1.1.1.2
rommon 5 > TFTP_FILE=filename.bin
rommon 6 > tftpdnld -r
```

## XModem
This is used for situations where you might not have an IOS at all.  
Step 1! Set the baud rate to the fastest possible. **0x3922 would change your baud rate to the fastest possible.** 
`rommon 1 > confreg 0x3922` and change your baud rate in SecureCRT.

Now we can begin the XMODEM process.  
`xmodem -r filename.bin`
It will then say, "ready to receive file." In SecureCRT, you can go to Transfer -> Send XModem, and select the file. It will take a very long time, but it should work. 

