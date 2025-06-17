## Enable RSTP
```(config)# spanning-tree mode rapid-pvst```

## Enable PortFast for RSTP Edge Port recognition  
PortFast tells RSTP that the port configured is an edge port  
```(config-if) #spanning-tree portfast [trunk]```  
or  
```(config)# spanning-tree portfast default```  
If you're trunking to something and it's not capable of reflecting BPDU broadcasts back to you, you can enable trunk. For example, trunking to a server with virtual machines. 

## Deterministically set RSTP Root Bridge per VLAN
```(config)# spanning-tree vlan <vlan-id> root primary```  
If you did this on a switch that's already root, it would knock the bridge priority down from 32768 to 24576. If you did this on a switch that is not root, it will lower the bridge ID just enough to beat the root bridge. They are increments of 4096. If the root bridge has a priority of 4096, it will decide based off of the lowest MAC address. So if you did ```spanning-tree vlan 2 root primary``` on a switch with a lower MAC address value, you will become the root bridge. This will not work if your MAC address is higher. You will have to use the second command. 
or  
```(config)# spanning-tree vlan <vlan-id> priority <value>```
If you set your priority value to 0, you can "beat" the root bridge with a priority of 4096. 

## Verify RSTP Root Bridge
```Switch# show spanning-tree root```
```Switch# show spanning-tree vlan <vlan-id>```

## Example
Let's say you have 3 switches in a triangle layout. You need to enable spanning tree on all of the switches.   
```Switch# show spanning-tree summary```  
"in PVST mode" means you're not using spanning tree.  
```(config)# spanning-tree mode rapid-pvst```  
Now, the summary should say "in rapid-pvst mode".

When you run ```show spanning-tree vlan 1```, the Root ID will show the Root Bridge priority, and Bridge ID is what your priority is. You can also compare the MAC addresses. If you're root, the command will say "This bridge is the root". You can also do ```show spanning-tree root```. The output will show you the root per VLAN. If the root cost is 0, you are the root for that particular vlan. 


