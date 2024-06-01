## Networking Fundamentals
Here we will discuss the basics of Networking, such as the Protocols and the Layers.

### Network Protocols
Network Protocols allow computers to communicate with each other. This could be between devices locally, or globally. 

Protocols ensure that different computer systems using different hardware and software can still communicate with each other. 

Communication between different hosts via protocols is transferred through packets. 

### Packets
Packets are just streams of bits running as electric signals on physical media used for data transmission. (Ethernet, Wi-Fi, etc).

Every packet has the Header, and the Payload. The header contains important information about the packet, such as where it came from, and where it intends to go. The Payload is the actual data being sent. This could be a piece of E-Mail data, or of a download. 

The header has a protocol-specific structure. This makes sure that the receiving host can correctly interpret the information being sent. 

### The OSI Model

A framework that standardizes the functions of a telecommunication or computing system into seven "layers" as seen below:

![image](https://github.com/MicahKezar/MicahKezar/assets/71364527/c3555811-4a20-406a-a505-24fb3e57df4c)

## Network Layer
The Network Layer (Layer 3) is responsible for logical addressing, routing, and forwarding data packets between devices across different networks. 

The goal of the network layer is to determine the optimal path for data to travel from the source to the destination. 

### Network Layer Protocols
* IPv4 (Internet Protocol v4): 32-bit addresses. Sses four sets of octets (x.x.x.x) 1-255.
* IPv6 (Internet Protocol v6): 128-bit addresses Uses Hex Notation.
* ICMP (Internet Control Message Protocol): Used for error reporting and diagnostics, such as ping, traceroute, etc.
* DHCP (Dynamic Host Configuration Protocol): Often used alongside IP to automatically assign IP addresses to newly connected devices on a network. 

Each packet consists of a header and a payload. The header contains important information, including the source and destination IP addresses, the version number, TTL, and the protocol type.

Larger IP packets can also fragment themselves into smaller fragments when going across networks with varying MTU (Maximum Transmission Unit) sizes.

### IP Addressing Types
Unicast (one-to-one communication).
Broadcast (one-to-all communication within a subnet).
Multicast (one-to-many communication to a selected group of devices).

### Subnetting
Dividing a large IP network into smaller sub-networks. Improves the efficiency and security of a network. Many different notations for separating host and network portions. /24 is most commonly used for home networks (255.255.255.0).

### IP Header Format
* IP Source Address
* IP Destination Address
* Time-to-Live (TTL): 8-bit value indicating the remaining life of the packet.
* Type-of-Service (ToS): 8-bit value used to determine the priority of each packet.
* Protocol: 8-bit value indicating the payload type the packet is carrying.

### IP Header Fields
* Version (4 bits): Indicates the version of the IP protocol being used. For IPv4, the value is 4.
* Header Length (4 bits): Specifies the length of the IPv4 header in 32-bit words. Minimum value is 5, indicating a 20-byte header, and the maximum is 15, indicating a 60-byte header.
* Type of Service (8 bits): Specifies the quality of service. Includes fields such as DSCP (Differentiated Services Code Point) and Explicit Congestion Notification (ECN) to manage packet priority and congestion control. 
* Total Length (16 bits): Represents the total size of the IP packet, including both the header and payload. Max size is 65,535 bytes. If it's bigger than that, the packet will be fragmented.
* Identification (16 bits): Used for reassembling fragmented packets. Each fragment of a packet is assigned the same identification value.
* Flags (3 bits): Includes three flags related to how the packet will be fragmented. Reserved (bit 0) is the reserved bit. Don't Fragment (DF, bit 1) if set to 1, indicates the packet should not be fragmented. More Fragments (MF, bit 2) if set to 1, indicates that more fragments follow in a fragmented packet.
* Time-to-Live (TTL, 8 bits): Represents the maximum number of hops a packet can traverse before being discarded. It is decremented by 1 each hop.
* Protocol (8 bits): Identifies the higher-layer protocol that will receive the packet after IP processing. Common values include 6 for TCP, 17 for UDP, and 1 for ICMP.
* Source IP Address (32 bits)
* Destination IP Address (32 bits)

![image](https://github.com/MicahKezar/MicahKezar/assets/71364527/a492f6b9-4bdb-4dde-8bf8-2d5f2b59f66a)

## Transport Layer
Layer 4, plays a crucial role in facilitating communication between two devices across a network.

Layer 4 ensures reliable end-to-end communication. It handles tasks such as error detection, flow control, and segmentation of data into smaller units.

The Transport Layer is responsible for providing end-to-end communication between two devices, ensuring reliable and ordered delivery of data.

### Transport Layer Protocols
### TCP (Transmission Control Protocol)
* Connection-oriented protocol to deliver reliable and ordered data.
* Ensures the data sent from one application on a device is received accurately and in the correct order by another application on a different device.

TCP Establishes a connection between the sender and receiver before any data is exchanged. 

TCP also guarantees the reliability and ordered delivery of data with acknowledgements (SYN, SYN/ACK, ACK).
* SYN (Synchronize): is the first part of the handshake. The client sends a TCP segment with the SYN flag. The message indicates that the client wants to establish a connection, which also includes an ISN (initial sequence number).
* SYN/ACK (Synchronize-Acknowledge): Once the server gets the SYN segment, the server responds with a TCP segment that has both the SYN and ACK flags. The ACK number is set to one more than the ISN received in the clients SYN segment. The server also generates its own ISN.
* ACK (Acknowledge): Lastly, the client acknowledges the server's response by sending a TCP segment with the ACK flag. The acknowledgement number is set one more than the server's ISN. 

Now that this three way handshake is complete, the devices can exchange data in both directions.

To terminate the connection, it goes SYN, ACK, FIN (or end.) FIN Is the termination request to end the connection.

TCP ensures the data is delivered in the correct order. If the data arrives out of order, TCP reorders them before passing them to the next layer application.

The TCP Port Range is 1024-49151. Some well known services like RDP is 3389, MySQL is 3306, 27017 is MongoDB, etc.

### UDP (User Datagram Protocol): Connectionless protocol that is faster but doesn't guarantee the reliability and order of the data.

UDP Does not establish a connection before sending data and does not provide the same level of reliability and ordering guarantees. Instead, it focuses on efficiency. Each UDP Packet is treated independently, and there is no persistent state between the sender and receiver.

UDP compared to TCP is unreliable. It doesn't provide reliable delivery of data, nor does it guarantee that packets will be delivered, and there is no mechanism for retransmission of lost packets. This however makes UDP much faster. 

UDP is often used for Real-Time Applications where low latency is crucial. Examples are DNS, DHCP, SNMP, and VoIP / SIP. UDP is also used for Audio and Video streaming, and Gaming. 

 