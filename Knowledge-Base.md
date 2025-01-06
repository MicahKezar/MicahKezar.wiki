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


