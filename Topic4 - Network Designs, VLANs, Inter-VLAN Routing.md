# Topic4 - Network Designs, VLANs, Inter-VLAN Routing
## Hierarchical network model
- recommends the use of 3 tiers/layers to suite different purposes of the entire network
	- **Core** tier
		- Goal: provide high-speed backbone connectivity
		- fastest network devices
	- **Distribution** tier
		- Goal: **routing** and network access policy functions to access the network
		- implements routing policies (distribute)
		- route aggregation 
			- combining multiple smaller routes into a single larger route
		- traffic filtering
		- redundancy & high availability
		- WAN gateway
		- layer 3 services
	- **Access** tier
		- Goal: provides network access to users
		- handles local network segmentation
		- lowest network layer
			- direct connection for end devices
			- provides connectivity
		- first layer of defense
			- port security, MAC filtering
			- VLAN membership
Youtube video on network topologies: [https://www.youtube.com/watch?v=ZmLxb8HzQX4](https://www.youtube.com/watch?v=ZmLxb8HzQX4)
- Example: Enterprise LAN in a 3-level building
	- ![image-1](attachments/image-1.png)
		- Access switches are installed equipment room at each level of the building
		- Distribution switches installed in the server room to interconnect access switches
		- Core tier may not be necessary for small LAN

## Collapsed Core Design
Multiple Building LAN:
- ![image](attachments/image%201.png)
- distribution switches at each building may be interconnected directly without the core tier
- <font color="#00b0f0">Collapsed Core Design</font>

## Three-Tier Design
Multiple Building LAN: 
- ![image 1](attachments/image%201%201.png)
- Core tier has the advantage of simplifying the interconnection of distribution switches at different buildings
	- Cost savings on cable-laying
	- Increased cost of core switches
- <font color="#00b0f0">Three-Tier Design</font>

## Layer-3 (Multilayer) Switch
Multilayer switches:
- high-performance
- fast switching and routing capabilities 
- specifically manufactured for **core and distribution tiers**
- could be used for access tier, but not necessary
- ![image 2](attachments/image%202.png)
	- Modularity
		- Each layer serves distinct functions
			- Clear separation
		- Replaceable components
			- only the layer needs to be modified
	- Scalability
		- Growth Adaptability
			- As the organisation grows, additional devices can be added to each such as more access switches
			- Replication across locations
				- Same model can be applied to multiple buildings

## Virtual Local Area Network (VLAN)
VLANs are designed to address key issues through **network segmentation**
1. Network Segmentation
	- To solve the following issues below
	- Key idea: Create <font color="#00b0f0">separate broadcast domains</font>, allowing for more manageable, efficient communication within each group
2. Improved Security
	- **Problem**: Sensitive information can be accessed by unauthorized users if all devices are on the same network segment.
3. Optimised Performance
	- **Problem**: Too many devices on a single network can degrade performance due to excessive broadcasts and collisions.
	- VLANs minimise unnecessary traffic
4. Simplified Management
	- **Problem**: Managing large networks with flat structures can be complex
	- VLANS allow admins to logically group devices by function, location or department
5. Flexibility and Scalability
	- **Problem**: Changing organizational structures or expanding operations can necessitate drastic reconfigurations of a flat network.
	- VLANS allow easy reorganisation, without physically changing infrastructure
6. Cost Efficiency
	- **Problem**: Physical network segmentation often requires additional hardware, such as switches and cabling, which can be costly.
	- VLANs can segment networks using the same physical infrastructure
Concept of VLAN
- To **divide a physical switch into multiple logical switches**
- Each VLAN identified by a **unique VLAN number**
Example: 
- ![image-1 1](attachments/image-1%201.png)
- Physical Switch SW1 divided into 2 logical switches VLAN 10 and VLAN 20
Example of 2 switches sharing VLANs:
- ![image 3](attachments/image%203.png)
- SW1 and SW2 sharing VLAN 10 and VLAN 20
- <font color="#00b0f0">Direct method: using 1 link to support 1 VLAN</font> as show in the bottom of the image
	- If many VLANs, many switchports and links will be needed to interconnect the switches together, leaving few hosts ports. Hence... VLAN trunking

## VLAN Trunking
is for 1 single link to carry multiple VLAN traffic
- ![image-1 2](attachments/image-1%202.png)
- Trunk link carries VLAN traffic

## IEEE 802.1Q VLAN Tagging
specifies how VLAN information is tagged on Ethernet frames
- essential for allowing multiple VLANs to coexist on the same physical network infrastructure
- ![image 4](attachments/image%204.png)
	- Placed in **Type** Field [](.md#Frame%20format%20for%20both%20Ethernet%20II%20and%20IEEE%20802.3%20Ethernet)
	- Type: 0x8100
		- indicating IEE 802.1Q VLAN tag
	- Priority and Flag
		- indicate priority for VoIP traffic, out of scope
	- VLAN ID
		- 12-bit
		- range from decimal 0 to 4095
- ![native-vlan](attachments/native-vlan.gif)
	- VLAN tag is inserted into an Ethernet frame
	- The receiving switch will remove the VLAN tag before forwarding out the original frame to the destination

## Native VLAN
The **Default** VLAN assigned to ports in a trunk link
- <font color="#00b0f0">backward compatible with older switches</font> that do not support VLAN trunking
- untagged Ethernet frames on a trunk port will be **associated with the native VLAN**, traffic is belonging to this VLAN
- ![native-vlan-2](attachments/native-vlan-2.gif)
	- VLAN 20 frames are crossing the trunk without tags
	- Both switches have native VLAN as VLAN 20 configured

## Access vs Trunk Ports
- Trunk port operates differently from access ports
- A need to configure each <font color="#00b0f0">switchport mode</font> as either:
	- access
		- only need to carry frames belonging to 1 VLAN as configured
	- trunk
		- need to carry frames belonging to different VLANs

## Dynamic Trunking Protocol (DTP)
- Cisco proprietary protocol that facilitates automatic negotiation of trunking on interfaces
2 additional switchport modes:
- **Dynamic Auto**: The interface will become a **trunk** if the remote interface is set to trunk or desirable mode.
- **Dynamic Desirable**: The interface actively attempts to negotiate trunking, making it the preferred mode.
If 2 switches are configured differently:
- ![image 5](attachments/image%205.png)
	- Do Not Use for `trunk` and `access` modes as can result in unpredictable network connectivity issue
	- Dynamic Auto: passively select whichever the other mode is, if same `auto` = `access`
	- Dynamic Desirable: actively select `trunk` only switch to `access` when `access` is selected

## Inter-VLAN Routing
Allows hosts communication **between different VLANs** within a network
- <font color="#00b0f0">a need for routing</font>
- essential for networks segmented into VLANs to access shared resources across different segments
- Router is needed to provide inter-VLAN routing service
Legacy Inter-VLAN Routing:
- ![image-1 3](attachments/image-1%203.png)
	- 1 Router connecting to 1 VLAN
		- using 2 links
		- router ports are limited

## Router-on-a-Stick Inter-VLAN Routing:
![image-2](attachments/image-2.png)
- Link the router port to the switch
	- Configure it as VLAN trunking to support multiple VLANs
- Adopted in the past

## Layer-3/Multilayer Switch Inter-VLAN Routing
Trend towards fully-switched Ethernet LAN
- recommended practice to use layer-3 switch
	- essentially a switch and a router combined into a specially designed network device
![image-3](attachments/image-3.png)
- uses [Switched Virtual Interfaces (SVIs)](#Switched%20Virtual%20Interfaces%20(SVI))
