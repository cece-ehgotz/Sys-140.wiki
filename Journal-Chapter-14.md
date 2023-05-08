Cece Ehgotz
10/24/2022
Chapter 14 Reading
 
Networking Overview
	Having two computers that are able to talk to each and send information back and forth is a network. Networks are important for many reasons, businesses need it to function and it allows users to: connect with other users, use the internet, connect to a printer or scanner. There are also different types of networks seen in the picture below, this was found in between paragraphs one and two of the first section.
	The most important part from this section was understanding what a network is and why it's important for us. I found this section fairly easy to understand as we use networks on a daily basis.
 
Network Topologies
	How a network is physically wired is called the network topology. The star topology is one of the more common network topologies and this method is connecting each network device to one central device via a hub or switch. A hub will send data out of all the ports besides the original one that can cause collisions, a switch will only send the data to the port it is supposed to go to. In the case of trouble shooting, a star topology is easy to solve. If a computer or cable fails it will not affect the other computers or cables connected, however if the central device fails the whole network will shut down. 
 
	The important part of this section was knowing that there are different options when it comes to network topologies. This section was also easy to understand as the picture it showed made it easy to see what the different methods look like.
 
The OSI Model
	The Open Systems Interconnect(OSI) was developed by the International Organization for Standardization(ISO) and is the standard for transferring information. The model also includes guidelines such as, how networks with different languages will communicate or being sure data is not sent to the wrong device. Another useful thing the OSI model does is dividing the networks into separate layers; this makes it easier to develop network devices faster for a certain layer and teaching purposes as well. 
 
	This section was a little confusing at first but after re-reading it made a lot more sense. What I think would be the most important part is understanding how the OSI model works and the layers that it creates. 
The TCP/IP Model
	The language of data communication is called network protocol and a protocol suite is, “a group of protocols that are designed to work together.” (section 11, first paragraph, line 1 and 2). One of the most common network protocols that is used today in companies and homes, and also is required if you want to access the internet is called TCP/IP which stands for Transmission Control Protocol/Internet Protocol. TCP/IP consists of multiple protocols.
 
	What you should understand from this section is what a network protocol is and what TCP/IP is. This section was slightly more difficult to understand at first as this was my first time reading about it.
 
Network Addressing
	There are two types of addresses that are given to network adapters: a mac address represented in hexadecimal, that has a unique 48-bit number and is a chip that is burned on the NIC and the IP address that is, “a much more organized way of addressing a computer”(Section 12, 2nd paragraph, line 1). There are also two types of the IP addresses called: IPv4 and IPv6. 
 
	I felt that this section was fairly easy to understand. What I would pull from this section as important would be knowing the two types of addresses. 
More IPv4 Addressing
	IPv4 is used more commonly on LANs and consists of a 32-bit number and is, “entered into a NIC’s configuration parameters.”(section 12, 2nd paragraph, line 5). The addresses are split into 5 classes: A, B, and C are for network devices, D is used for sending traffic like a web conference to a group of devices, and E is for experimentation. The picture below(section 12, between paragraph 5 & 6) is helpful for deciding what type of IP address is being used.
 
This section was also fairly easy as it was just going more in depth of IPv4. What I think is important to understand is the different classes.
Network Troubleshooting
	When beginning your troubleshooting process it’s good to start with figuring out how many devices are being affected, another good place to start is by looking at the network ports and trying a new cable. After checking this you should look at status lights, update devices, and check the IP address. When testing how many devices are affected you can use a command called ping; if you ping a device that cannot access a file on a certain server and it is successful then you know the problem is either the server or file, if the ping is unsuccessful then you know its a problem between the device and the server. 
The ipconfig command will allow you to see wired and wireless NICs. 
The tracert command allows you to see the path from one device to another through the network.
The nslookup command lets you see domain names and associated IP addresses. 
Net command will allow you to manage almost everything on the network
Netdom command will let you manage devices
 
	This section had a lot of information and new commands. I think those are important to remember. This section was also pretty easy to understand
 
How would you classify Champlain's network (for example, is it a PAN, LAN, or WAN)? Justify your answer.
I would classify it as a LAN because Champlain’s network only spreads as far as the campus and only the computers in the campus are able to access it.
Between the OSI and TCP/IP Model, which one seems more useful for describing networks? Justify your answer.
I think the TCP/IP model would be more useful to describe networks because you can see how different pieces of information get passed to the next system. 
Suppose a colleague came to you and said that they could not connect to a website. How might you use some or all of the network tools from this chapter to diagnose the problem?
I would first check if they are connected to the internet, if that's not the issue checking to see if there's any updates would be helpful, using the ipconfig command to let you see what it is connected to, and using the ping command to see if the issue is in the device or the server.
	
Sources:
https://learning-oreilly-com.cobalt.champlain.edu/library/view/complete-comptia-a/9780134393193/ch14.html#ch14lev1sec2 
	

