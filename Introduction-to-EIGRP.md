# Enhanced Interior Gateway Routing Protocol
Now an open standard. It used to be a Cisco proprietary protocol, but they made an RFC for it. Now EIGRP can be used on many devices, not just Cisco. However, if you use EIGRP on Cisco products, you'll probably have access to more features, and more ways to tweak it. 

## What is EIGRP?
EIGRP is a hybrid interior gateway protocol. It has characteristics of both Link-State and Distance Vector.
* Link State: Has a full network topology. You can see what sits behind the other routers your sharing information with.
* Distance Vector: Routers only share info about their networks, but you don't have full topology visibility beyond your own network. 

EIGRP identifies the next hop very differently compared to other routing protocols. 
  
RIPv2 only uses hop count. How many hops between routers does it take to get to the destination?   
OSPF calculates the fastest bandwidth and calls it "cost." The faster the bandwidth, the lower the cost.  

EIGRP uses several different variables and combines it into one. It's called distance. It also supports manual and automatic summarization and MD5 authentication.  
