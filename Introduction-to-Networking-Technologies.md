# Components Of Computer Networks

## What is a Computer Network?
Common Vocabulary:
* LANs vs WANs
* Nodes vs Hosts
* Local vs Remote Resources

Local Area Network is the LAN, Wide Area Network is the WAN.

Hosts are a specific node that is responsible for creating data, or being the endpoint for data.
Routers and Switches aren't hosts. They just transport data, they don't originate or create data. 

### Why do we need computer networks?
To exchange data between devices without getting out of our chairs.

## Servers, NICs, Switches, Routers & Firewalls
Clients are Tablets, Laptops, Phones, PC's, etc. 
Servers are significantly more powerful than a client PC. It can handle more requests, simultaneous programs running, more memory, bigger storage, etc.
A NIC is a Network Interface Card. RJ45 is used for pretty much everything, RJ11 is used for phones.

## Wi-Fi & DNA Center
DNA = Digital Network Architecture
Cisco DNA Center is a centralized management dashboard for complete control of a network
Allows for central automation and analytics

# Network Architectures
Networks can be designed in many different ways. Every place may need different hardware, and you can choose how it's all interconnected. All of these things will determine what kind of network architecture you will use. It will dictate things such as:
* Physical Devices and Cabling needed
* Path of data traffic
* Redundancy

## 2-Tier & 3-Tier Architectures
* Enterprise/Campus LAN Networks are typically 2 or 3 tier. 

### 3-Tier
Lowest tier is the access layer. These are the network devices that give all the hosts physical connectivity to the network. Whatever my device touches first is in the access layer. Such as a network based switch, or a wireless accesspoint. It might also implement authentication to make sure certain devices cannot connect.

The next layer is the Distribution Layer. It is composed of Routers or Switches that can do routing. The access layer might not know how to get data from one segment of the network to another, so it uses the distribution layer to route traffic to the proper routes. It is in charge of routing, and to some degree, security. 

The last layer is the Core Layer. It's a super fast layer that is just meant to get data from major sections of the network to other major sections. For example, if you have two separate buildings with their own Access and Distribution devices, but if you need to send across buildings, the core will do super fast switching to send data across the core layer. If anything, the bottleneck would happen at the Distribution layer, because they're worried about the inspection of the packets. The core layer just sends information out. 

### Spine-Leaf Architectures
* Data Center Networks are typically designed as Spine-Leaf architecture
* Interconnections between switches can be L2 or L3.
Switches in the spine-leaf architecture are super expensive with built in redundancy. 
"The Fabric" is the mesh of connected switches between the spine and leaf.

### WAN Architectures
WANs  provide a variety of connection methods
Several transport methods: 
* Point-to-Point (Telephone Company)
* Broadcast WAN (Fiber Ring)
* NBMA (Non-broadcast multiple access)

# Power Over Ethernet
## PSE & PD
Standards-based PoE relies on the IEEE 802.3af, 802.3at, and 802.3bt standards
PoE devices categorized as:
* PSE - Power Sourcing Equipment
* PD - Powered Devices
PSE's are typically network switches or power injectors.

IEEE 802.3af - Type 1: 15.4W

IEEE 802.3at / PoE+ - Type 2: 30.8W

802.3bt / Cisco UPoE - Type 3: 60W

IEEE 802.3bt / UPoE+ - Type 4: 90-95W

## PoE Detection & Negotiation
PoE uses a detection technique to determine if:
* PSE is connected to a PD or not
* How much power the PD requires

General summary of initial steps
* PSE outputs a small amount of power to detect if there is any resistance
* PDs have a special resistor in the NIC that will respond, and limit this incoming voltage and reflect back a certain amount to PSE.
* PSE now knows it's connected to a PD and depending on the voltage it gets back, performs this step a few more times to detect the type and classification of PD. 

## Monitoring PoE On Cisco Devices
``` show cdp neighbor detail```