# Topic5 - Routing, SVIs, ARP
## Host Route
3 ways a host can communicate to its destinations
1. Itself
	- IP: 127.0.0.1, Loopback address
2. Local host
	- Destinations in the same VLAN, having the same subnet ID
3. Remote host
	- Destinations in different VLANs, having different subnet ID
	- Need the help of a **default gateway**

## Default Gateway
The nearest router/layer-3 switch that is within the **same subnet/VLAN** as the host.
- provide routing service
	- to be able to communicate to destinations in remote networks
	- ![{6926B422-88D9-423E-9007-D2BC77BDA33C}](attachments/{6926B422-88D9-423E-9007-D2BC77BDA33C}.png)
- to configure on Windows Host:
	- Go to Network Connections > Interface > Properties > IPv4 > Properties > Default Gateway

## Routing Table
- Maintained by the network layer of every device
- ![image](attachments/image%207.png)
	- **Network Destination and Netmask**
		- The <font color="#00b0f0">subnet(dest network) and its mask</font>
		- If netmask is 255.255.255.255
			- The Network Destination is the Destination IP
	- **Gateway**
		- <font color="#00b0f0">Next hop</font> to send the packet
		- Value `on-link` means host can reach dst directly
	- **Interface**
		- Physical/Virtual Interface of the host to send packet
	- **Metric**
		- Measure of relative cost
			- If multiple equal-prefix matches -> choose lowest cost
	- `0.0.0.0 0.0.0.0` is the **default route**
		- added into the routing table **only after configuration of default gateway**
		- Represents route to forward to if **host does not know how to route**

## Longest Prefix Matching Rule for Routing Table
Example:
1. PC1 wants to send to PC2 with dst IP `192.168.10.15`
2. Compare dst IP with every table entry
3. ![image-1](attachments/image-1%204.png)
	- dst IP `AND` Netmask -> result
	- if result == Network Destination?
		- Yes: choose this route for selection
4. The route with the lowest cost is selected among the chosen
5. The interface of the chosen route will be used to send out the packet
Default Route `0.0.0.0 0.0.0.0` will work as default because ANDing with the IP address will guarantee a match
- If no match and no default route, packet will be simply discarded.

## Router Routing Table
Router routing 2 VLANs/subnets:
- ![image-2](attachments/image-2%201.png)
- Routing table maintained by R1 after configuring its interfaces with IP addresses:
	- ![image-3](attachments/image-3%201.png)
	- For Cisco
		- the code 'C' represent network/subnet **directly connected** to its interface
			- the router can reach that subnet without forwarding to another hop
		- the code 'L' represent directly connected local IP address
			- <font color="#00b0f0">address of the interface of the router</font>
				- IOS installs automatically so the router can match packets destined to its own IP
			- 0 cost defined but not shown
	- Determining the route will be using the same technique `Longest prefix matching rule`

## Switched Virtual Interfaces (SVI)
![image-4](attachments/image-4.png)
- Layer-3 Switch (switch and router combined) implements SVIs to support VLANs
Routing table of the layer-3 switch: 
- ![image-5](attachments/image-5.png)
- VLANs are shown in place of physical interfaces
- Routing process is the same as a router
	- C: directly connected subnet
	- L: address of the router interface

## Address Resolution Protocol (ARP)
- developed for resolving an IP address to the corresponding MAC address
ARP request:
- a broadcast query from a device, to query for the MAC address of a given destination IP
ARP Reply:
- the device matching the requested IP to reply with its MAC address
ARP Packet Format:
- ARP request and reply uses the same format to be carried over Ethernet
- ![image-6](attachments/image-6.png)
- Total: 28 bytes, diagram read from left to right first, then top to bottom
	- Held in Data field in ethernet frame
- **Hardware Type**
	- Hex 0x0001 indicate Ethernet
- **Protocol Type**
	- Hex 0x0800 indicate IPv4
- **Hardware Length**
	- Hex 0x06 since Ethernet address is 6 bytes
- **Protocol Length**
	- Hex 0x04 since IPv4 is 4 bytes
- **Operation** (choose 1)
	- <font color="#00b0f0">ARP Request</font>: 0x0001
	- <font color="#00b0f0">ARP Reply</font>: 0x0002
ARP Request:
- System A needs to send a packet to System B at dst IP `130.23.43.25` but does not know the MAC. It will send an ARP request.
- ![](attachments/image%206.png)
	- **Target Protocol** address: System B's IP
	- <font color="#00b0f0">Target Hardware</font> address: 0x0000 0000 0000
		- Unknown: left as all zeroes
	- Sender Hardware & Sender Protocol address as System A's MAC & IP
ARP Reply:
- System B with IP address matching target IP will send a ARP reply.
- ![image-8](attachments/image-8.png)
	- Operation changed to 0x0002
	- Sender Hardware & Protocol addresses as System B's MAC & IP
	- Target Hardware & Protocol addresses as System A's MAC & IP
ARP Request and Reply:
- ![traditional-arp-process](attachments/traditional-arp-process.gif)

## ARP Cache
- Every device maintains cache which will be updated when receiving an ARP request
- Example of ARP cache in a host:
	- ![image-9](attachments/image-9.png)
- ARP cache of a router:
	- ![image-10](attachments/image-10.png)
- Age column represents duration since the corresponding IP/MAC address pair was last referenced. 
	- Whenever it is referenced again, aging time is reset
	- If timeout, the pair is deleted automatically

## Hop2Hop vs Host2Host Communication
![image-11](attachments/image-11.png)
- Hop2Hop Communication operates at data link layer which requires
	- De-encapsulation of the original header and trailer
	- Re-encapsulation of a new header and trailer
- Host2Host Communication operates at network layer
	- IP header used to determine the next route at each hop, remains the same header through all hops
