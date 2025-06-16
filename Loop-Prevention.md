# What Is a Bridging Loop?
Let's say we have two switches connected over two ports. If PC A (on port 1) sends a broadcast frame to Switch 1, the switch will copy the frame and send it to Switch 2 over both ports. The port on switch 2 getting the frame from switch 1 will also associate that port with PC A. Switch 2 takes that frame and continues to flood it back to switch 1. Switch 1 is going to see that PC A moved ports (which it didn't.) 

PC A will lose connection, and both switches are rapidly changing their MAC Address Tables. This will eventually overload the CPU. 

# Introduction to Rapid Spanning-Tree
Originally introduced in 2001 as IEEE 802.1w standard. They then upgraded it to IEEE 802.1d in 2004. Usually called CST (Common Spanning Tree). With Spanning Tree, there is no redundancy in traffic paths for frames. 