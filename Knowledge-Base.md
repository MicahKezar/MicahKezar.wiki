# FTP, TFTP, Telnet, SSH, and Ping
We will describe what all of these protocols do. 

## FTP (File Transfer Protocol)
FTP is used to transfer files between devices on a network
It is a Layer 7 Protocol (application layer) and Uses TCP at Layer 4. It is also Built into a lot of web browsers.
FTP uses two TCP connections. A control connection, and a data connection.  

### The Control Connection
This is the TCP connection that is made when the FTP session is established.  
It is only used for passing control information, such as commands or replies.  
The FTP Server passively listens for Control Connections on TCP Port 21.

### The Data Connection
This is a new TCP session that the server initiates with the host. The server initiates this TCP Data Connection using source port 20. 

## TFTP (Trivial File Transfer Protocol)
Back in the mid-1970's, TFTP was originally designed for transferring small files between devices on a network.  
It is a Layer-7 protocol and uses UDP at Layer-4 on Port 69. 

### TFTP vs FTP

FTP
* FTP has a rich set of commands to allow files to be sent, received, renamed, deleted, etc.
* FTP allows many data representation options. 

TFTP
* TFTP is a lot simpler than FTP and only allows files to be sent and received. 
* TFTP allows only ASCII or binary file transfers.
* TFTP also has no login or authentication mechanisms.

## Telnet
Telnet is TCP Based and uses port 23. It is used to access the CLI of remote devices over IP.  
Telnet typically creates small packets. Data within those packets are sent in clear text. If somebody were to intercept those packets, they could read the clear-text information with no issue. 

When Telnet is invoked, both sides of the connection are assumed to originate and terminate a Network Virtual Terminal (NVT). 
Telnet will either send/receive data or negotiated options. 

Every command typed is being sent to the server via telnet. In Wireshark, you can see the Three-Way handshake of the first three TCP Packets (SYN, SYN-ACK, ACK). The next packet is the TELNET Packet. 
![image](https://github.com/user-attachments/assets/e0314b0f-9c2b-4cfc-b48e-560da0197a32)

In the body of the packet, you can see the plaintext data being sent/received
![image](https://github.com/user-attachments/assets/fa8e3645-9ad5-4525-a2af-ca58b21c275c)



## SSH (Secure Shell)
Uses TCP Port 22.  
It's "Secure" because it encrypts all of the information.  
It also authenticated using passwords or SSH keys. 
SSH Requires IOS images that support IPSec DES (SSH version 1) or 3DES (SSH version 2).

Just like with Telnet, we have our TCP SYN, SYN-ACK, ACK requests followed by the SSHv2 Protocol being established
![image](https://github.com/user-attachments/assets/a4369d9d-0008-4a94-8f8f-c22e662bea8a)

When actually looking at the body of the packet, you can see it is in fact encrypted with AES-256 with a Hash-based Message Authentication Code (HMAC) of HMAC-SHA1.
![image](https://github.com/user-attachments/assets/4ca97de1-5db4-4a65-afde-027d6d4ea147)

## Ping (Packet Internet Groper)
It's used to test IP reachability to remote devices. You send a special ICMP packet to the device you want to know the connectivity of.  
ICMP stands for (Internet Control Messaging Protocol). It uses two message types: 
* Echo Request
* Echo Reply

When you ping a device on the network with ```ping x.x.x.x```, you are sending that device an ICMP Echo Request Packet. Your device then receives an Echo Reply.

![image](https://github.com/user-attachments/assets/d4d64dbf-e652-42fc-b543-570f81ce439c)

# IOS CLI Basics (Lab)
Instructions: 
* Log in to all 3 switches and change the hostname.
* Log in to switch-1 and shutdown the range of GigEth1/0-2
* Configure 10.1.1.x/24 addresses to all 3 of the switches management interfaces (VLAN 1). 
* Configure the default gateway to 10.1.1.10 on all switches.
* Configure Telnet on Switch-1
* Enable the password on Switch-1 and save the new running configuration to starting config.
* Log in to Switch-2 and test the telnet connection to Switch-1.

## Changing Hostname
Pretty self-explanatory.  
```
en
conf t
hostname ______
```

## Shut Down Port Range
Also pretty self-explanatory.   
```
en
conf t
interface range GigabitEthernet1/0-2
shutdown
end
```

## Configure Management IP Addresses (and default gateway)
On all three switches, run these cool commands:   
```
en
conf t
interface vlan 1
ip address 10.1.1.x 255.255.255.0
exit
ip default-gateway 10.1.1.10
end
```

## Configure Telnet on Switch-1
First things first, we must run the command to configure the line for virtual interfaces 0-4. This will allow us to configure all 5 virtual interfaces for remote access.  
```
en
conf t
line vty 0 4
transport input telnet
password cisco
exit
enable password cisco
end
copy run start
```

### Additional Notes on VTY
VTY stands for Virtual Teletype, and it is solely used for inbound connections to the device. As a result, it is the virtual interface that is used to get CLI access to a Cisco Router/Switches.

## Test Test Test!
Run your `ping` commands on everything and see if they can all talk to eachother.

Lastly, try `telnet x.x.x.x` on Switch-2 to Switch-1.
![image](https://github.com/user-attachments/assets/02456533-27e3-40cc-8d6c-71281f1b9e97)

# Common Problems at Layer 1 & Layer 2
Where do we start our troubleshooting process? Is the problem reported by only a single person, or a group of people? If you have a whole bunch of people who are complaining about lack of network connectivity, or the inability to access a certain website, you know for a fact the issue is not every user's laptop/device. It could perhaps be the switch they're all connected to, or the default gateway they're all assigned. 

If it is a single person, is it only affecting a single destination or application? Or is it affecting all network access by that person? 

## Layer 1
Is the Device On? (lol.)  
Is there a missing cable? Is this user supposed to have a hardwired connection?   
Is the Wi-Fi Switch disabled? Maybe the NIC card is disabled?  
Wrong Cable Type? Maybe it's Crossover and not Straight-Through, or vice versa.  
Maybe the entire cable is broken!   

## Layer 2
Has the Ethernet Duplex been hard-coded? 
When Ethernet was first developed, the rules of ethernet said that when one device is sending stuff over the cable, the other devices on the cable have to be quiet.  
If two half duplex devices talk at the same time, you will have a collision. Nowadays, most NIC Cards have Auto Negotiation. As soon as it detects connectivity, the signal will go back and forth and will automatically decide which duplex to talk in.  
If you talk directly to a device, both devices can talk to eachother at the same time with full duplex. If you have a duplex mismatch with one side running at half and one running at full, the full duplex will keep talking but the half duplex will only talk when the full duplex doesn't talk. 

Is the host connected to the wrong SSID?

Is the switchport interface "Administratively down", or in an "err-disabled" state? There's about 15-20 things that can cause an err-disabled issue. Whatever caused this isn't on the physical layer, but it directly impacts the physical layer. If you want to see what caused it, you can run 
```show logging | i err-disable```

Fiber-Optics could be incorrectly cabled. There's a chance you plugged into the wrong port of a fiber-optic patch panel.

Mismatched Ethernet Speed can be an issue. If one side is 10Mb/s and the other side is 100Mb/s, they're talking at completely different rates. 

PPP Authentication over Ethernet (PPPoE) uses an ethernet frame to encapsulate PPP frames. The issue is if that authentication doesn't work, your PPPoE Authentication will fail.  

Router-On-A-Stick is when you connect a switch with a router with a single cable. When trunking from a switch to a router, sub-interfaces are used. Each VLAN carried on the trunk must have an associated sub-interface. A missing sub-interface will lead to a Layer 2 issue. 

On a Switch, if you do ```show interface trunk```, it will show you ports that have VLAN trunking. 

On a Router, if you do ```show run```, the interface receiving the vlans need to have the sub-interfaces. For example, FastEthernet0/1 having the sub-interface FastEthernet0/1.1

dot1Q 1, dot1Q 2, etc, are all of the supported vlans.
 
# OSI Model
The OSI model has seven layers. 

## Layer 7: Application Layer
Interacts with the user applications (Firefox, Outlook, etc),  
Provides initial network connection for user applications,  
Manages the application connections between hosts.

One example of a protocol on the application layer is HTTP/HTTPS.

## Layer 6: Presentation Layer
This layer performs encryption within an application and ensures data is presented correctly to the application used. 

## Layer 5: Session Layer
Helps establish session with reserved port numbers. Session identifier is assigned. Tracks connections between hosts and remote computers/servers. Imagine you having multiple tabs open in Chrome with different sessions of websites.

Well known ports are HTTP(80), HTTPS(443), DNS(53), FTP(20,21), Telnet(23), etc.

## Layer 4: Transport Layer
This laptop is responsible for multiplexing and de-multiplexing, sequencing and reassembling, windowing, buffering, congestion avoidance, etc. 

The two most common ports are TCP and UDP. 

### TCP is: 
* Connection oriented
* Reliable
* Protocol number 6.

### UDP is:
* Connectionless
* Unreliable 
* Protocol number 17.

### How do protocol numbers work? 
There's a field in Layer 3 that wants to know what's next. Is it TCP, UDP, something else, etc. It's called the protocol field. So in the layer 3 bits, if the field has a #6 in it, the bits that follow were put in by TCP. If the bits are #17, the bits were put in by UDP. 

## Layer 3: Network Layer
The networking layer is responsible for identifying unique separate networks (or broadcast domains). 

It also hosts the Internet Protocol (IP). You give a network a unique network IP. It is also responsible for providing mechanisms for fragmentation and reassembly of data, if necessary. 

Protocols that provide Layer-Management such as:
* Network domain / ID discovery
* Network path determination
* Network status updates

## Layer 2: Data Link Layer
Provides node-to-node data transfer. It's a link between two directly connected nodes. 

It defines the protocol to establish and terminate a connection between two physically connected devices, it defines the protocol for flow control between physically connected devices, and it detects and possibly corrects errors that may occur in the physical layer. 

IEEE has the 802 committee, and they have two sub-layers of the Data Link Layer. The Media Access Control (MAC) sub-layer, and the Logical Link Control (LLC) sub-layer. 

### The Mac Sublayer
* Defines addressing structure
* Protocols for accessing the link
* Rules about data transfer

### The LLC Sublayer
* Responsible for identifying and encapsulating network layer protocols

## Layer 1: Physical Layer
Protocols that define electrical or light signals for the transmission of data. Also responsible for cable specifications, and the physical shape and format of NIC connectors. It's also responsible for power regulations and usage. 

## Protocol Data Unit (PDU)
The final, structured data unit created by an OSI layer. 

PDU's created at one layer are meant to be read by the same layer on the receiving device. 

Encapsulation: As each layer receives a PDU from the layer above it, headers are added.
Decapsulation: As each layer receives a PDU from the layer below it, headers are inspected and then removed. 
![image](https://github.com/user-attachments/assets/1e610345-950e-4f20-93ec-975e9478fc2f)

# Explaining Data Flows Using the OSI & TCP/IP Models
The PDU keeps getting moved down the layers, and each layer adds its own header to it. 

In layer 7, User data at the application layer (from lets say an HTTPS website) then moves to the presentation layer. 

In layer 6, The presentation layer adds its header for encryption, and that PDU is used between the host and client for encryption and decryption. The PDU gets moved down to the session layer.

In layer 5, the session layer adds its own header. It has to determine how many HTTPS sessions are being used, etc. It then moves down to Layer 4. 

In layer 4, Most likely it will be given a TCP header. But it can also be a UDP or another. If the PDU at the transport layer is TCP, it would be called a **Segment**. If it's UDP, the transport layer PDU would be called a **Datagram**.

In layer 3, it's given either an IPv4 or IPv6 address, and that string of bits is called a **Packet**. It moves down to the Data-Link layer.  

In layer 2, if it's ethernet, it's given an ethernet header. There's other types, like a PPP header, Frame Relay Header, etc. This whole line of bits is called a **Frame**. Unless it's ATM, then it's called a **Cell**. 

![image](https://github.com/user-attachments/assets/d50a0eaa-0c4b-4acc-9631-56bbe7fa8ee6)
