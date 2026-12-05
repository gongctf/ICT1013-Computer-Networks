# Topic2 - Layer2, MAC, Frame Forwarding, Address Learning
## Hop-to-hop
Node-to-node delivery of data at the data link layer

## Framing/Encapsulation
At data link layer, encapsulating the network layer data with <font color="#00b0f0">a header and a trailer to form a frame.</font>

## Addressing
Appending **link address (MAC Address)** as part of the header for identifying the source and destination nodes in the network.

## Flow and error control (optional data-link operation)
Assure reliable delivery of data over the link with additional control mechanism implemented by some data link layer protocols

## IEEE 802.3 Ethernet
IEEE's standard for a set of specifications developed for wired Ethernet networks.
- Divides the data link layer into 2 sublayers:
	- Logical Link Control (LLC)
		- Can provide optional flow and error control
	- Medium Access Control (MAC)
		- Crucial for framing and addressing

## Ethernet II
An upgrade of the initial Ethernet standard created in the 1980s. Became a widely accepted protocol till today.
- Only does MAC
- Most popular

## Frame format for both Ethernet II and IEEE 802.3 Ethernet
![image_20240112043414628](attachments/image_20240112043414628.png)
- Preamble/Preamble with SOF 
	- Not part of the ethernet frame
	- added only for layer 1 synchronisation
- Data Length Constraints (46-1500)
	- Why 46?
		- required for proper CSMA/CD operation, based on the first-generation bus-topology (10Mbps Ethernet)
	- Why 1500?
		- defined to avoid monopolisation of the medium and due to high memory costs during design phase.
		- However, modern switched Ethernet can support jumbo frames that exceed this size.
- Ethernet Header Components
	- destination address
	- source address
	- type/length
		- <font color="#00b0f0">IEEE 802.3's Length</font> Field: If numeric value is **1500 or less**
			- Cannot be more than 1500 because data constraint
		- <font color="#00b0f0">Ethernet II's Type</font> Field: 
			- If numeric value is **1536 (0x0600) or more**
				- Considered Ethertypes for different protocols, refer to [IEEE 802 Numbers](https://www.iana.org/assignments/ieee-802-numbers/ieee-802-numbers.xhtml)
			- If numeric is **1500 or less**
				- Considered Length
- Frame Check Sequence (FCS)
	- Forms the trailer of the Ethernet frame
	- Enables error detection
	- Allows the receiver to identify and discard the erroneous frames, 
		- differ from error and control mechanisms that require transmissions
- Inter-Frame Gap
	- A mandatory 96-bit idle time
		- indicates end of a frame before next transmission

## Bus topology
![image_20240102031807067](attachments/image_20240102031807067.png)
- Used in first generation of Ethernet
- Not implemented now because reliability

## Star topology
![image_20240102030628322](attachments/image_20240102030628322.png)
- Ethernet is universally implemented in these topologies

## Hub (repeater)
- ![image_20240114225225078](attachments/image_20240114225225078.png)  
	- Star topology Ethernet LAN with a hub connecting the end devices together  
	- A hub is a layer 1 device which just **repeats the transmission signals**
- ![image_20240112025809179](attachments/image_20240112025809179.png)
	- If 2 or more hosts were to transmit simultaneously, data collision would occur which results in data error.  
	- To prevent data collision, **medium access control (MAC)** protocol is required to coordinate sharing of the network medium.
	 - In Ethernet, **Carrier-Sense Multiple-Access with Collision Detection (CSMA/CD)** is implemented as the MAC protocol.

## Switched Ethernet (Switches)
![image_20240114231544229](attachments/image_20240114231544229.png)
- Modern Ethernet LAN mostly use this device
- Layer 2 device 
	- has internal memory buffer for storing frames
		- Each link connecting end device to switch becomes a dedicated link with no more sharing of the network media

## Switchport
- A port on the switch.
- It has Full-duplex characteristic:  
- Each network cable connecting to the switchport has multiple physical wires, able to operate in full-duplex. (data can be sent and received simultaneously)
- Able to use different wires to transmit simultaneously without causing data collisions
	- CSMA/CD is not needed because collisions do not occur
		- Still implemented in Ethernet technology
![image_20240112030227589](attachments/image_20240112030227589.png)
- to be backward compatible to support the possibility of connecting a hub to a switchport
	- each switchport is able to operate in half-duplex mode where only 1 node is able to transmit at a time
	- CSMA/CD still needed

## Ethernet Address (MAC address)
![image_20240102070228654](attachments/image_20240102070228654.png)
- standardised 48-bit
	- First 24-bit
		- Assigned by IEEE for identifying **vendor or manufacturer**
	- Last 24-bit
		- Assigned by vendor for identifying **individual NIC card or interfaces manufactured**
- Usually in hexadecimal digits
- aka physical address, hardware address, burned-in-address
	- burned into the NIC or interface, cannot be changed

## Ethernet Unicast, Broadcast and Multicast Address
- ![image_20240112062528500](attachments/image_20240112062528500.png)
Unicast
- one-to-one communication
- Address: Standard 48-bit MAC address not belonging to broadcast or multicast
Broadcast
- one-to-all communication
- Address: FF:FF:FF:FF:FF:FF
- Broadcast IP: 192.168.x.255, actually could be specified in network layer 
Multicast
- one-to-many communication, not all
- Address: Range 01:00:5E:00:00:00 to 01:00:5E:7F:FF:FF
- Reserved STP/LLDP/STP BPDU address:
	- **01:80:C2:00:00:00** (bridge‑filtered; not forwarded)
Broadcast:
- ![ccna_introduction_to_networks_5.1.3.4-broadcast-mac-address](attachments/ccna_introduction_to_networks_5.1.3.4-broadcast-mac-address.gif)  
Multicast:
- ![image_20240112064546325](attachments/image_20240112064546325.png)  
- ![ccna_introduction_to_networks_5.1.3.5-multicast-mac-address](attachments/ccna_introduction_to_networks_5.1.3.5-multicast-mac-address.gif)
Unicast:
- ![ccna_introduction_to_networks_5.1.3.3-unicast-mac-address](attachments/ccna_introduction_to_networks_5.1.3.3-unicast-mac-address.gif)  

## Collision Domain vs Broadcast Domain
Collision Domain
- Network segment where 2 or more devices can transmit at the same time
- Can cause frame collisions
- Impact: Collisions reduce effective throughput
- Mitigated by CSMA/CD or full-duplex switchports
Broadcast Domain
- Network area where a broadcast frame is forwarded to all devices
- Impact: Large broadcast domains can cause congestion and broadcast storms
- Mitigated by subnetting and VLANs
Example 1:
- ![image_20240112073134162](attachments/image_20240112073134162.png)
	- Nodes connected by a hub/repeater
Example 2:
- ![image_20240112073539955](attachments/image_20240112073539955.png)
	- Nodes connected by a switch/bridge
Example 3:
- ![image_20240112073939895](attachments/image_20240112073939895.png)
	- Nodes connected by a router

## MAC address Table: Frame Forwarding & Address learning
Before any frames are sent:
- ![image_20240113152116267](attachments/image_20240113152116267.png)
	- MAC address table is initially empty when first power-up
When the first frame from a computer is sent:
- Src: 0200.1111.1111, Dst: 0200.2222.2222
- ![image_20240113153428705](attachments/image_20240113153428705.png)
	1. The MAC address table will record the Source MAC address and its corresponding port F0/1 where the frame is received. 
	2. Next, the switch will search the Destination MAC address in the table
		- If not found, the switch will **flood the frame to all of its port except the incoming port where the frame is received.**
			- Barney will reply to Fred while Wilma & Betty will discard the frame.
			- Barney will send a frame that will contain the source MAC address: 0200.2222.2222 and destination MAC address of Fred.
				- Thereafter, the switch will update the MAC address table to match Barney's corresponding port
		- If found, the switch will only forward the frame out to the corresponding port
			- A switch is better in terms of network performance and security since it will not flood the frame to all ports unnecessarily

## Multiple Switches
In an Ethernet LAN with multiple switch connected, each switch will maintain its own MAC address table, request packet:
- ![hssh-a_to_b](attachments/hssh-a_to_b.gif)
- Applying the same address learning and frame forwarding techniques, reply packet:
	- ![hssh-b_to_a](attachments/hssh-b_to_a.gif)
