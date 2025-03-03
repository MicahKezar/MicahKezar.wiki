# Overview
On your PC, your processor is working with two different types of applications. The ones that don't have network connectivity (Notepad, Excel, etc), and the networked applications (Google Chrome, Outlook, etc.) Ethernet is a protocol where your device goes "in order to get the data I want, or to send the data I want, I need to go out this cable." Ethernet requires the physical layer. Any networking protocol in charge of pushing data out the cable has to know the rules of what can and cannot be sent through which cables, at what time, when to stop sending data, etc. 

# History
Ethernet was originally developed in 1973 by XEROX. It was patented in 1977. The first IEEE standard was published in 1985 (IEEE 802.3). 
The term "Ethernet" can refer to either Ethernet V2 (DIX) or the IEEE Standard. 

## ALOHAnet
The precursor to Ethernet was called ALOHAnet. It was developed at the University of Hawaii and became operational in 1971. It was a Radio network for communicating across the Hawaiian Islands.   
It would transmit and wait for acknowledgement, and then it would retransmit if there was no acknowledgement. 

The main problem with Aloha is that any device can transmit whenever it wants. It would only know if it was successful if it got an acknowledgement. If it didn't, it would try again. Dr Robert Metcalfe wanted to figure out a way to have devices talk when other devices weren't talking, and to have devices not talk all the time to allow other devices to talk. 

# CSMA / CD
The CS part stands for Carrier Sense. The carrier is the electrical signal going across the wire. The fluctuations and change of electrical voltage. When an ethernet adapter is performing Carrier Sense, it's in receive mode to listen and see if anyone is talking. 

The MA stands for Multiple Access. It can transmit multiple frames one after the other. 

CD is Collision Detect. Only one person can transmit on the cable at a time. With Aloha, it would then listen back for an ACK. If it gets an ACK, the transmission made it. Robert Metcalf didn't like that, so he made it so when the signals are being sent, it can still listen. It shouldn't hear anything back. If I do, that means there's a collision. 

# Auto-Negotiation
Before Auto-Negotiation existed, as soon as you plugged in an ethernet cable, the NIC card would start sending out a little pulse / heartbeat every 16ms. This was an NLP (Normal Length Pulse). When FastEthernet came out, they started sending out 16 pulses every 16ms. This was a Fast Length Pulse Burst. Then 802.3u made use of the FLPB and gave it a greater use than just a heartbeat. So now every bit in that pulse will indicate what the supported speeds and capabilities are, if there's any faults, etc. This auto negotiation message was based off of the 16-bit pulse. 

# Ethernet Frame Structure
The preamble is 7 bytes (10101010). The receiving device will know when to scan the wire to pick up the 1's and 0's. After that, we have the SD (start of frame delimiter) frame (10101011). 

## The 5-4-3 Rule
When I put a bit on the wire (1 or 0), how far do I want it to go? The rules state has to be a certain level at a certain time to be read as a 1 or a 0. If you put electrical energy on a wire, the longer it has to travel, it gets attenuated. If you put a nice solid wave on the wire, that wave gets distorted the further and further it goes. You don't have to use a whole lot of energy to but a signal on that wire. If point A and B are really far apart, and you know that energy is going to dissipate, the source energy has to be really strong. 

Ethernet Hubs and Repeaters were made to strengthen and refresh a signal and send it back on another cable. The repeater is listening just like your NIC. The first few bits (the preamble) are ignored, so those first bits have been dropped off. With more repeaters, your preamble might not be long enough. It might miss the frame entirely. The 5-4-3 rule states you can only have a maximum of 5 segments, they can be connected by no more than 4 repeaters or hubs, and 3 of those segments can have hosts. 

## Media Access Control Address (MAC Address)
48-bit addressing system. AA:AA:AA:AA:AA:AA
First 24-bits are considered the MAC OUI.
Remaining 24 bits are considered vendor assigned.

## Common Ethertypes
* 0x800 = IPv4
* 0x806 = ARP
* 0x86DD = IPv6

There are [many other](https://cavebear.com/archive/cavebear/Ethernet/type.html) type values.

## Ethernet FCS
FCS = Frame Check Sequence.  
Used for Error Detection.  
CRC performed on entire frame and results placed in FCS field.   