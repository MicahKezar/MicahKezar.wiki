# Root Ports
All non-root switches have to elect an interface on themselves called a Root Port.  
What is a Root Port? It is an upstream facing towards the Root Bridge. 
It is elected based on the lowest Root Path Cost. It is the cumulative cost of all links to get to the root.

There are a lot of ways to get to the Root Bridge, so you need to find the best path to get to the Root Bridge the quickest.  

## Cost
The cost is a field within a BPDU. When the BPDU comes from the root, it costs 0. Let's say the receiving switch has 2 connections to the root. One cost is 30, and the other is 20. The receiving switch has its own cost (let's say 10.) Now you have 40 and 30. The switch will pick 30 because lower is always better. 

The Cost is based on inverse bandwidth. Higher bandwidth, lower cost. Not linear. 

### Tie in the Cost
If there is a tie in cost, the bridge will go back to the two BPDU's and compare the lowest upstream Bridge ID. The one with the lowest Bridge ID wins. 

If there's a tie in cost and Bridge ID, and both uplinks are going to the same switch, there is one more component to the BPDU for a tiebreaker. The Port ID. The default Port ID is 128. 

![image](https://github.com/user-attachments/assets/f62bda52-0513-48fb-b9c3-2b946a07ccdd)
![image](https://github.com/user-attachments/assets/f62bda52-0513-48fb-b9c3-2b946a07ccdd)
