# Lab 5-2 Tech Journal 

*A brief (one sentence) summary describing what you did in the lab.
Any commands or instructions that you found useful and will need to use again in the future.
Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
Individual labs will also contain specific items to include or questions to answer within your tech journal. (For this lab, you'll find them at the very end of this document.)*

**Summary**

This lab was in a quiz format and was about subnet charts. we used the VSLM table to help us split a starting network address into multiple subnets. We then found the subnet addresses, broadcast addresses, lowest host addresses, and highest host addresses. 

**Commands**

[VLSM-Table.pdf](https://github.com/clare-mccaffrey/Net-150/files/8147656/VLSM-Table.pdf)

**Issues**

I had no issues with this lab.

**Questions**

What steps would you take to subnet a network?

First figure out what slash notation (determining how many bits you need to take from the host ID) you need in order to house all the subnets and IPs within those subnets that are needed. Once you do this you can find the new subnet mask, you do this by taking however many bits you borrowed and adding then up to become the new 4th octet in your subnet mask (ex. 255.255.255.0 changed to a network with 6 subnets takes 3 bits from the host ID so you would add 128+64+32 to get 255.255.255.224 as your new subnet mask).

Given a subnet network address, how would you determine...
The broadcast address?

The broadcast address is the subnet address -1 but skipping 0 (so they won't match up exactly). 

The range of usable IP addresses?

The lowest useable IP is +1 from the subnet address and the highest is -1 from the broadcast address. 