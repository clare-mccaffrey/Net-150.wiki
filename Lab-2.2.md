# Lab 2-1 Tech Journal 

*A brief (one sentence) summary describing what you did in the lab.
Any commands or instructions that you found useful and will need to use again in the future.
Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
Individual labs will also contain specific items to include or questions to answer within your tech journal. (For this lab, you'll find them at the very end of this document.)*

**Summary**

In this lab we used the application Wireshark to ping IP addresses and look at where they came from and where they were headed by looking at the destination and source MAC addresses.

**Commands**

ipconfig /all - shows more information about the network than the regular ipconfig command

**Issues**

I had no issues with Wireshark while carrying out the lab, the interface just took some time to get used to

**Questions**

How did you find the Ethernet interface to use for Wireshark?

With ipconfig /all in the command prompt

Did you use any filters to find your ping packets?

Yes, I filtered by icmp in order to only see the ping requests and replies.

Where did you find the MAC addresses within the network packets?

In the second layer of information, Ethernet II. It listed the destination MAC address and the source MAC address
