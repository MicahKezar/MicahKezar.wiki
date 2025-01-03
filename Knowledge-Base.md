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