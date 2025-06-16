# What Is a Bridging Loop?
Let's say we have two switches connected over two ports. If PC A (on port 1) sends a broadcast frame to Switch 1, the switch will copy the frame and send it to Switch 2 over both ports. The port on switch 2 getting the frame from switch 1 will also associate that port with PC A. Switch 2 takes that frame and continues to flood it back to switch 1. Switch 1 is going to see that PC A moved ports (which it didn't.) 

PC A will lose connection, and both switches are rapidly changing their MAC Address Tables. This will eventually overload the CPU. 

# Introduction to Rapid Spanning-Tree
Originally introduced in 2001 as IEEE 802.1w standard. They then upgraded it to IEEE 802.1d in 2004. Usually called CST (Common Spanning Tree). With Spanning Tree, there is no redundancy in traffic paths for frames. 

# How RSTP Works
The 'tree' in Rapid Spanning Tree means that you take a topology with switches or bridges that's highly redundant. There's lots of ways two points in a network can talk to each other. With this redundancy though, you risk bridging loops. It takes the highly redundant network, trims off the redundancy, and creates a tree-like structure. 

There's only one path between any two points. In order for this to work, you need to elect a switch as the "root bridge."

The next step, all other switches that aren't the root bridge have to elect a root port.

Then on every cable connecting two switches together or a cable going to a host, they have to be elected as a designated port. Everything that's non-designated gets blocked.

## Root Bridge Election
* Switch with lowest Bridge ID in the network becomes the Root Bridge.

Spanning Tree is preemptive. At any point in time, a new bridge or switch can be introduced to a nice stable network, and if that new switch is technically better than the existing root bridge, the new switch can take over that role. There are optional security measures to put in place to prevent that, but it can happen.  

When a switch detects one or more of its interfaces have come up, the switch will start advertising itself as the root bridge. It sends out BPDU's saying its name and that it's ready to be a root bridge. If there's another switch that is already the root bridge, an election process will take place. 

The bridge ID Contains:
* Bridge Priority (Default: 32768)
  - range 0 to 61440 in increments of 4096.
* System ID Extension take the 16-bit priority and add a system ID extension of:
  - 0-4095

Your Bridge ID and System ID are a combined value. The System ID is typically your VLAN number. Since it's taking up the first 4095 bits, your Bridge Priority is forced to go in increments of 4096. 