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

To delete it, you type ```delete flash:vlan.dat```. Be very careful with this command. Deleting ```flash:``` would be disastrous. Afterwards, you can reload the switch. Don't save the configuration. 

If you ever want to convert a switch back to a default configuration, you can save the new running config to flash memory.

To do this, type ```copy run flash:[insert name here]```. We can do ```copy run flash:default-config```

To revert back to this file, we can do ```config replace flash:default-config```. This will replace the running config with the default-config we made. 