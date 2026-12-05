# Topic6 - EtherChannel, Routed Interfaces, RSTP, HSRP
## Failure Domain
part of the network impacted when a network device or service fails
- ![image](attachments/image%208.png)
	- The failure domain here is the devices in the box behind S2
	- If Edge router goes down, the whole network is the failure domain

## Network redundancy
- achieved by implementing multiple links **from each access switch to different distribution switches** and multiple links from **each distribution switch to different core switches**
- ![image-1](attachments/image-1%205.png)

## Network Latency
- Offer sufficient bandwidth to not cause unnecessary delay and latency
- 1 method is: Link aggregation
	- Combining multiple parallel physical links into 1 single higher-bandwidth logical link
		- Redundancy
			- Cable redundancy, at least 1 physical link is up
		- Load-balancing
			- network traffic load can be spread across all active physical links
	- Cisco switches: can be implemented using **EtherChannel**

## Bandwidth Oversubscription Ratio (BOR)
total provisioned bandwidth to users, expressed as a ratio
- used for balancing budget and bandwidth
- Higher BOR allows serving more customers with less physical capacity
Example:
- ![image-2](attachments/image-2%202.png)
- Suppose that an access switch is supporting 20 users each with 1 Gbps link
	- a 1Gbps link from distribution to access should be sufficient
- If access switch is supporting more than 20 users each with 1 Gbps link
	- then 2 Gbps link will be recommended between distribution and access
If the network traffic pattern of another enterprise is different, then the BOR needs to be adjusted
- it can monitor its network so as to gather data to determine a suitable BOR

## Communication Loops
Layer 2 switches cannot function when multiple paths exist: forming communication loops
- ![image-3](attachments/image-3%202.png)
- Broadcast storm: broadcast and multicast frames are flooded out by the switch will loop endlessly in the network
	- consumes bandwidth, bringing network to a halt
	- ARP
- MAC table instability
	- unicast frames with destination MAC not found in the MAC table will be flooded out by the switch and loop endlessly
	- frames with the same source MAC will be received from different switchports and will keep updating the MAC address table, causing instability
- Multiple copies of same frame
	- destination will keep receiving the same frame causing unnecessary load and confusion
To be feasible for layer 2 Ethernet:
- IEEE develop Spanning Tree Protocol 802.1D (STP) and Rapid STP 802.1w (RSTP) (faster convergence)
	- faster convergence refers to the duration it takes for network to reach a stable state after a change in topology

## EtherChannel (port-channel/channel-group)
3 Link aggregation methods:
- not compatible with one another
### Static Configuration
manually configuring the switch interfaces to be a part of the channel-group
- ![image-4](attachments/image-4%201.png)
### Port Aggregation Protocol (PAgP)
configure the switches to use **Cisco-proprietary protocol** to negotiate formation of channel-group
- ![image-5](attachments/image-5%201.png)

### Link Aggregation Control Protocol (LACP)
configure the switches to use IEEE standard 802.3ad to negotiate formation of channel-group
- ![image-6](attachments/image-6%201.png)

## Layer-2 vs Layer-3 EtherChannel
Layer‑2 EtherChannel
- bundles ports into a single logical switchport 
- carry multiple VLANs (trunk)
- behaves like one switch link.
- between access and distribution: **trunk interfaces**
Layer‑3 EtherChannel
- bundles ports into a single **routed interface** with an IP address
- behaves like one router link
- useful for point-to-point links between distribution and core
	- achieve higher redundancy efficiency
	- corresponding interfaces are routed interfaces
- ![image-9](attachments/image-9%201.png)

## Routed Interfaces
Layer 3 switches are designed to convert a switch interface to become a **routed interface**
- can be configured with an IP address
- core routing capabilities
- ![image-8](attachments/image-8%201.png)

## Rapid Spanning Tree Protocol (RSTP)
RSTP enables switches to dynamically place their ports to either states:
- forwarding
- blocking
	- will not do Frame Forwarding & Address Learning
Helps to break communication loops
- Example:
- ![image-10](attachments/image-10%201.png)
	- SW3 Gi0/2 is in a blocking state that stops processing frames
	- Enables switches to auto re-configure blocking to forwarding state
		- so that the network will continue functioning when any existing forwarding port or link in the network is down
Operation of STP & RSTP divided into 3 phases:
1. Elect root bridge/switch
2. For each non-root bridge/switch, elect root port
3. For each non-root bridge/switch, elect designated and alternate (blocked) ports
- Side note: terms bridge and switch used interchangeably when discussing RSTP because legacy
- Side Note: Cisco switches run Rapid Per-VLAN Spanning Tree (PVST+) which runs an independent instance of RSTP for each VLAN configured
### Elect Root Bridge
When<font color="#00b0f0"> first powered on, the switch assumes it is the root bridge</font>
- will send out a **hello bridge protocol data unit (BPDU)** on all interfaces at periodic interval
- ![image-11](attachments/image-11%201.png)
	- Stage 1: where all switches are turned on and assumed they are the root bridges
RSTP BPDU encapsulated by IEEE 802.2 LLC and 802.3 Ethernet Frame:
- ![image-12](attachments/image-12.png)
	- Root ID
		- 8 bytes
		- contains the <font color="#00b0f0">ROOT bridge ID</font> once root bridge has been elected
	- Root path cost
		- 4 bytes
	- Bridge ID (BID)
		- 8 bytes
		- ![image-13](attachments/image-13.png)
		- <font color="#00b0f0">BID comprises 2 subfields </font>
			- Priority subfield
				- 4-bit priority
					- Multiple of 4096
						- default decimal value of `32768` because default binary is `1000` 
				- 12-bit VLAN ID
					- consider default VLAN 1, the 2-byte priority will have the value `32769`
			- System ID subfield
				- contains <font color="#00b0f0">MAC address of the switch</font> sending out the BPDU
	- Port ID
		- 2 bytes
		- ![image-21](attachments/image-21.png)
		- Port priority is configurable
			- multiples of 16
			- default binary `1000` is equivalent to $8\times 16=128$ in decimal
		- Port Identifier indicates **port number** of the switch
			- non-configurable
The switch with the lowest BID will elect itself as the root bridge and keep sending
- other switches with higher BIDs will **stop sending their own** hello BPDUs but will **forward the hello BPDU from the elected root bridge**
Preferably, <font color="#00b0f0">Distribution switches</font> are recommended to be the **root bridge** instead of access switches
- ![image-14](attachments/image-14.png)
- Can have 1 primary root bridge and 1 secondary root bridge from D1 & D2
### Elect Root Port for each Non-Root Bridge
![image-15](attachments/image-15.png)
- SW1 has the lowest BID (because of lower MAC), and is now root bridge
	- continues sending out its hello BPDU at periodic interval
- SW2 and SW3 stopped sending and begun forwarding
	- the BID field still contains the BID of the switch forwarding (in this case SW2/SW3)
	- the Root ID field contains the BID of the root bridge
- Root Costs between SW2 and SW3 incremented to 20000
	- Conceptually, the root path cost in a forwarded hello BPDU contains the **interface root path cost** of the forwarding switch
		- <font color="#00b0f0">next interface root path cost = previous BPDU root path cost + interface cost that receives the BPDU</font>
		- ![image-16](attachments/image-16.png)
		- Default interface cost for different Ethernet speeds (including EtherChannel)
			- ![image-17](attachments/image-17.png)
		- It is possible to modify the interface cost
			- ![image-18](attachments/image-18.png)
- For non-root switches to choose the **root port** (signifies shortest route?)
	- For each interface that receives the hello BPDU, **will calculate its interface root path cost**
	- The interface with the lowest interface root path cost will be elected as root port.
	- ![image-19](attachments/image-19.png)
		- Since G0/1 is the lowest interface root path cost: it is the root port
	- **Tie-breaker rule:** in the event 2 or more ports are calculated to have the same interface root path cost, follow these **rules in order:**
		1. Port receiving BPDU with<font color="#00b0f0"> lowest sender's BID</font>;
			- can be the same if lower priority but higher mac address, equalling out OR there are 2 links from the same switch
			- ![image-20](attachments/image-20.png)
				- Since G0/1 receives the BPDU from the switch with lower BID, its the root port
		2. Port receiving BPDU with lowest sender's port priority in Port ID;
		3. Port receiving BPDU with lowest sender's port number in Port ID.
### Elect Designated and Alternate (Blocked) Ports for Each Non-Root Bridge
- Each **Non-root bridge** will choose which of the ports **(other than root port)** either be
	- designated port
		- root path cost in BPDU sent is **lower** than the BPDU received
		- **root bridge**: ports of this bridge will <font color="#00b0f0">auto be designated</font>
		- ports that **did not receive BPDU but sent out BPDU** will auto be designated
			- <font color="#00b0f0">ports connected to PC</font>
	- alternate (blocked) port
		- root path cost in BPDU sent is **higher** than the BPDU received
- If tie
	- port which send out the hello BPDU with the <font color="#00b0f0">lower BID</font> will be elected as **designated port**
	- ![image-22](attachments/image-22.png)
		- Tie Condition: Since SW2's G0/1 has lower BID, it is the designated port of that link
- Connected Ports also get designated if they are from root bridge or they did not receive BPDU as mentioned above ^^
- Cisco switch:
	- ![image-23](attachments/image-23.png)
		- Root and `Desg` ports placed in forwarding state
		- `Altn` port placed in blocking (discarding in RSTP) state
- **Standby Root Scenario: Alternate Port Role in blocking State**
	- ![image-26](attachments/image-26.png)
		- SW3 G0/2 can immediately change to root port, in the event that original root port fails
			- changes to forwarding state
			- no need to spend time in learning state -> achieve faster convergence time
### Port Role & Port State
IEEE 802.1w RSTP Port State:
- ![image-24](attachments/image-24.png)
IEEE 802.1D STP & IEEE 802.1w RSTP port states:
- ![image-25](attachments/image-25.png)
- blocking and discarding states still used interchangeably
- Transitionary states are **non-operational** required by the switch to discover the networks
	- PC LED status light remain amble for a while before turning green

## First-Hop Redundancy Protocol (FHRP)
Problem:
- ![image-27](attachments/image-27.png)
	- access switches with redundant links to the distribution switches R1 and R2
	- R1 serving as default gateway
	- If R1 fails, how will R2 serve as alternative default gateway
FHRP will conduct failover to the alternative default gateway
- should be transparent without reconfiguration, with minimum down-time

## Hot Standby Router Protocol (HSRP)
uses a virtual IP address
- Example:
	- ![image-28](attachments/image-28.png)
- R1 & R2 configured to run HSRP
	- 1 of them elected **active** to function as the default gateway 
	- using a<font color="#00b0f0"> virtual IP address</font>: 10.1.1.1
		- all hosts will configure this default gateway IP
	- HSRP also automatically generate <font color="#00b0f0">virtual MAC</font> (VMAC) 
		- to be associated with the virtual IP
		- required by data link layer
- When HSRP active router fails and stops sending periodic HSRP packets
	- standby HSRP router will sense and **take over the role of default gateway**
		- it will send an ARP reply without ARP request, known as <font color="#00b0f0">Gratuitous ARP</font> (GARP)
			- claim ownership of the virtual IP using same VMAC
			- ![garp](attachments/garp.gif)
				- switches will update their MAC address tables with the same VMAC corresponding to a different port number
				- host ARP cache remains unchanged
					- ![image-29](attachments/image-29.png)
- Distribution switches commonly configured as default gateways for different VLANs
	- Instead of 1 distribution switch to be HSRP active router for all VLANs
		- Recommended to load-balance by configuring 1 for some VLANs while another for other VLANs
		- ![image-30](attachments/image-30.png)
