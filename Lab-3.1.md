# Lab 3-1 Tech Journal 

*A brief (one sentence) summary describing what you did in the lab.
Any commands or instructions that you found useful and will need to use again in the future.
Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
Individual labs will also contain specific items to include or questions to answer within your tech journal. (For this lab, you'll find them at the very end of this document.)*

**Summary**

We used the terminal and Wireshark in an Ubuntu VM to see the basic flow of ARP and how it broadcasts.

**Commands**

sudo ip neigh flush all - clears ARP cache

**Issues**

I had no issues with Wireshark while carrying out the lab.

**Questions**

How do you clear the ARP cache on Linux?

The command sudo ip neigh flush all. The ip neigh flush all is what clears the ARP cache and the sudo part gives you the temporary admin privileges needed to carry out the command.

What filter can you use to view ARP packets in your capture?

The ARP filter