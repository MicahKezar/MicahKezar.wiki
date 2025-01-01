# FTP, TFTP, Telnet, SSH, and Ping
We will describe what all of these protocols do. 

## FTP 
FTP is used to transfer files between devices on a network
It is a Layer 7 Protocol (application layer) and Uses TCP at Layer 4. It is also Built into a lot of web browsers.
FTP uses two TCP connections. A control connection, and a data connection. 

### The Control Connection
This is the TCP connection that is made when the FTP session is established.  
It is only used for passing control information, such as commands or replies.  
The FTP Server passively listens for Control Connections on TCP Port 21.

### The Data Connection
This is a new TCP session that the server initiates with the host. The server initiates this TCP Data Connection using source port 20. 
