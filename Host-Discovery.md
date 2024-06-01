# Network Mapping
Refers to the process of discovering and identifying devices, hosts, and network infrastructure elements within the target network. 

Pentesters use network mapping as a step to gather information about the network's layout to further understand the architecture and identify potential entry points for exploitation.

The purpose of mapping a network is to paint a picture of the network architecture to help further understand what systems make up the network. 

## Network Mapping Objectives
* Discovering Live Hosts
* Identifying Open Ports and Services
* Network Topology Mapping (Creating a map or diagram of the target network.)
* OS Fingerprinting
* Service Version Detection
* Identifying Filtering and Security Measures (Discovering firewalls, intrusion prevention systems, etc.)

Nmap is THE BEST TOOL. It stands for Network Mapper. It is an extremely powerful tool for discovering hosts and services, finding open ports, and identifying potential vulnerabilities. 

# Host Discovery Techniques
* Ping Sweeps (ICMP Echo Requests): Sends pings to a range of IP addresses to identify live hosts. By Default, ICMP Echo is not allowed through the Windows firewall. 
* ARP Scanning: Uses Address Resolution Protocol (ARP) requests to identify hosts on a local network. ARP scanning is great for discovering hosts within the same broadcast domain. 
* TCP SYN Ping (Half-Open Scan): Sends SYN packets to a specific port (like port 80) to check if a host is alive. If it is, it responds with a SYN-ACK. This is stealthier than the ICMP ping.
* UDP Ping: Sends UDP packets to a specific port to check if a host is alive. This is especially useful if the host doesn't respond to ICMP or TCP probes.
* TCP ACK Ping: Sends ACK packets to a specific port to check if it's alive. This technique doesn't expect a response, but if a reset (RST) packet is received, the host is alive.
* SYN-ACK Ping: Sends SYN-ACK packets to a specific port to check if a host is alive. If a RST is received, the host is alive.
# Ping Sweeps

# Host Discovery With Nmap