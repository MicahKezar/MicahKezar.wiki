# Cisco Networking Essentials - Overview
## Key Concepts
We will be going over Cisco Equipment, Cisco IOS Software, General Networking & Service Related Knowledge, and related hardware.

## Major Topics
We will talk about:
* Identifying Interfaces, Cabling, and Components
* Introduction to Cisco IOS and the Cisco CLI
* Performing Basic Tasks with the CLI
* Intro to IP Addressing
* Common Networking Applications
* Terminal Emulators and TFTP Servers

## Learning Outcomes
To understand the basics of Cisco Hardware and Networking
To perform basic device configuration tasks with the Cisco CLI
To apply basic networking concepts
And to Utilize terminal emulators and network interfaces

## Prerequisites
None

# Equipment & Hardware
## Identifying Interfaces on Cisco Devices
An interface is a connector that provides either power, or signaling to a device.
Interfaces on Cisco Routers and Switches can also provide power or signaling.
The signaling that we're concerned with doesn't typically carry audio or video, but data.
LAN interfaces don't need to give that much power. WAN interfaces have to carry a lot more energy (or light.)

Cisco Interfaces (sometimes called "ports") can be located in several places:
* Built in to the chassis
* Network Modules (NMs)
* WAN Interface Cards (HWICS)
* Port Adapters (PAs)
* Voice WAN Interface Cards (VWICs)

### Common Interfaces
* RJ-45 (Don't assume the type of protocol running across that cable based off the jack itself)
* GBIC (Gigabit Interface Converter)
* SFP (Small Form Factor Pluggable)
* RPS Interface (For Switch Stacks so the switches can be managed as one unit)

### Why do we need Serial Interfaces?
Historically, Ethernet capped out at a max distance of 100m. What if you wanted a single line that was longer? You would need something other than ethernet. This is where WAN protocols came into play. Serial interface are used for WAN connectivity for when protocols other than Ethernet are needed. It's used for TDM (Time-Division Multiplexing).

Time Division Multiplexing takes each user connected the cable and gives them all a dedicated chunk of time per user. This gives all users their own particular time slot so data can be fit. Serial cables were made for Time Division Multiplexing.

The 3 most common Serial Interfaces are:
* DB-60 5-in-1
* 68-Pin Connector
* Cisco Smart Serial

Other Specialized Interfaces (Voice)
* FXS Interface (connect to regular analogue phones)
* FXO Interface (connect to PBX or key systems to provide off-premises connections to the public switched telephone network.)

Other Specialized Interfaces (Coaxial)
* Cisco 7300 6-Port Clear Channel T3 Line Card
* 1-Port ATM Enhanced DS3 Port Adapter PA-A3-T3

## Identify Cabling
There are two main types of cabling. Copper, and Fiber.
The shape of the port will give you a clue to whether or not it will be copper or fiber. RJ-45, Serial, and Coax are all copper. GBIC and SFP are Fiber.

### Straight-Through Cable
Used for connecting devices together that are on different layers of the OSI model. For example, connect a PC directly to a Switch. A Switch is on Layer 2, and the PC is on Layer 3.

### Crossover Cable
Used for connecting devices at the same Layer together. 
 
## Hardware Memory

ROM = Read-Only Memory
The ROM has things like your Boodloader, POST, and sometimes the full IOS image. 

DRAM = Dynamic Random Access Memory
It only contains its memory when the device is on. Once it's off, the memory is erased. 
It can also be Primary Memory, or Shared Memory. 

DRAM is used for Routing, ARP, and MAC tables. Your Running-Config is also in the DRAM. 

# Software
## Intro to Cisco IOS
Cisco develops different software for different platforms
Most current Cisco devices use IOS-XE or IOS-XR
The CLI is simply a text-based method of interacting with software. There is no GUI, just a command line interface (CLI).

### There are 3 main objectives of the CLI:
* To issue commands for monitoring and verification (```show```, or ```sh``` commands)
* To view real-time operation of protocols/features (```debug``` commands)
* To issue commands to the cisco device for management (```configuration```, or ```conf``` commands)

### Accessing the CLI
There are multiple ways to access the CLI of a Cisco device. 

The most common case is the "Console Port". Once you configure the device, you can use other protocols to access the router/switch remotely. You can use:
* Telnet
* SSH

### CLI Command Features
Cisco IOS commands follow the structure of: command + keyword + argument
You can also abbreviate commands. Instead of typing ```show ip interface brief```, you can do ```sh ip int br```.

The commands are also hierarchical. There's global mode, interface mode, and line mode.

**Router(config)#** - Global Config Mode

**Router(config-if)#** - Interface Config Mode

**Router(config-router)#** - Router Config Mode

### Additional Notes
```end``` does the same thing as ```exit``` in global configuration mode, except ```end``` brings you all the way back to the Privileged EXEC mode. 

## Copying Config Files
To bring a switch to a factory default state on a router, you can simply type ```write erase```, or ```wr erase```. This erases the NVRAM content.

The preferred command for the CCNA is ```erase startup-config```.

Lastly, there's the running config. To clear it, you need to ```reload``` the Router. 

On a switch, it's almost identical. However, you need to erase the ```vlan.dat``` file. The VLAN and VTP stuff will still be on the switch otherwise. 

To delete it, you type ```delete flash:vlan.dat```. Be very careful with this command. Deleting ```flash:``` would be disastrous.  
