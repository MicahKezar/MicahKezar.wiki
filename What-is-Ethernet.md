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

