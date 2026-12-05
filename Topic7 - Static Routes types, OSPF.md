# Topic7 - Static Routes types, OSPF
## Auto set routes behaviour on router
- When router R1 was configured with IP addresses and subnet masks on its interfaces
	- ![image](attachments/image%209.png)
	- it automatically updates its routing table with the routes directly connected
		- ![image-1](attachments/image-1%206.png)
- However, to be able to route to networks not directly connected to it:
	- Static routes
	- Dynamic Routing Protocols

## Static Routing
static routes to remote networks/subnets may be manually configured into its routing table
- Different types:
	- **standard** static route
		- Directly connected static route
		- Next-hop static route
		- Fully-specified static route
	- **default** static route
	- **floating** static route
	- **summary** static route

## Dynamic Routing Protocols
- developed to enable routers and layer-3 switches to advertise and learn routes from one another
- Control & Data Planes are different responsibilities within a router
	- Control Plane:
		- manages routing protocols and learns routes
		- exchanges routing information, and updating routing tables
		- OSPF,RIP,EIGRP,BGP
	- Data Plane:
		- forwards packets based on established routes
		- sends and receives user traffic/packets
		- ethernet, IP
		- **uses routing table** for forwarding decisions
- Enterprise LAN:
	- routing protocol designed to run internally: **Interior Gateway Protocol (IGP)**
- Between different enterprises and organisations:
	- routing protocol: **Exterior Gateway Protocol (EGP)**
- ![image-2](attachments/image-2%203.png)
	- For EGP
		- Border Gateway Protocol (BGP) is the standard worldwide. 
			- uses concept of an autonomous system (AS)
				- idea is to group routers(networks) within an enterprise/organisation as a single entity and be identified by a **unique AS number (ASN)**, obtainable from IANA via the RIRs
				- An AS is a collection of IP networks and routers operated by a single organization that presents a common routing policy to the Internet
				- ![image-3](attachments/image-3%203.png)
	- For enterprise LAN
		- different IGP may run
			- RIP (outdated)
			- EIFRP (Cisco-proprietary protocol)
			- OSPF
				- standard routing protocol, widely adopted

## Stub network
1 single entry/exit point for an organisation to the Internet, the organisation's network is called a stub network
- typically through a single router
- obtaining an AS number to run BGP can be troublesome
- should **configure default static route**
	- common approach

## Standard Static Route
Within a LAN, where the network topology is known, standard static route is configured
- Example: R1 wants to route packets to remote subnet 172.16.2.0/24:
	- ![image-4](attachments/image-4%202.png)

| **Method**                          | **Description**                                                        | **Use Case**                                                                                |
| ----------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **Directly Connected Static Route** | Specifies the exit interface through which packets should be sent.     | Use when the destination is directly reachable via the specified interface.                 |
| **Next-Hop Static Route**           | Specifies the next-hop IP address that packets should be forwarded to. | Use when routing through intermediary devices, especially when managing multiple next hops. |
| **Fully Specified Static Route**    | Specifies both the exit interface and the next-hop IP address.         | Use when you need clear and precise routing paths, particularly in complex networks.        |
- Example: **Directly connected static route**: `ip route 172.16.2.0 255.255.255.0 s0/0/0`
	- ![image-5](attachments/image-5%202.png)
	- routing table shows 
		- <font color="#00b0f0">code</font> `S` (means static route)
		- ![image-6](attachments/image-6%202.png)
		- note: considered to be directly connected
		- If misconfigured on an ethernet interface, <font color="#00b0f0">ARP requests</font> sent from R1 will lead to connectivity issues
		- only used for point to point serial interface
- Example: **next hop static route**: `ip route 172.16.2.0 255.255.255.0 172.16.4.2`
- aka **recursive static route**
	- ![image-7](attachments/image-7.png)
	- routing table shows
		- `172.16.2.0/24` <font color="#00b0f0">is reachable via next-hop IP</font> `172.16.4.2`
		- ![image-8](attachments/image-8%202.png)
		- Extra step: needs to <font color="#00b0f0">recursively find</font> from the routing table to determine the interface to <font color="#00b0f0">reach next-hop IP address</font> 
			- in this case, recursively find `172.16.4.2` from the routing table, determine interface `s0/0/0`
- Example: **fully specified static route**: `ip route 172.16.2.0 255.255.255.0 s0/0/0 172.16.4.2`
	- uses both **exit interface and next-hop IP address**
	- ![image-9](attachments/image-9%202.png)
	- No need for recursion lookup
		- only 1 pass through routing table required
	- ![image-10](attachments/image-10%202.png)

## Default Static Route & Stub Router
Stub router 
- is known as the router serving as the single entry/exit
Default static route:
- typically configured on stub/edge router to route to the ISP all the packets destined to remote networks
- can be propagated internally using routing protocol
- ![image-12](attachments/image-12%201.png)
- ![image-11](attachments/image-11%202.png)
- ![image-13](attachments/image-13%201.png)
	- also known as **gateway of last resort**
		- since packets with destination IP not matching any other entries will be used last resort be matched by default route and be forwarded to gateway

## Floating Static Route
- a backup route in the event of a link failure of a primary route
- Example: 
	- ![image-14](attachments/image-14%201.png)
		- A branch office edge router R1:
			- has 2 different routes to reach HQ
- Floating static route is configured using <font color="#00b0f0">administrative distance option</font> (specify priority)
	- lower distance = higher priority
- Table of default administrative distance of common types of routes:

| Route Source       | Administrative Distance |
| ------------------ | ----------------------- |
| Directly Connected | 0                       |
| Static Route       | 1                       |
| OSPF               | 110                     |
- Example: 
	- ![image-15](attachments/image-15%201.png)
		- Primary route via private WAN configured using default static route with default distance of 1
		- Secondary route via ISP configured using floating static route with distance of 5
- ![image-16](attachments/image-16%201.png)
	- <font color="#00b0f0">Metric</font> `[1/0]` indicates default distance 1
- Scenario where primary route fails:
	- ![image-17](attachments/image-17%201.png)
		- Floating static route will take over
		- Routing table: ![image-18](attachments/image-18%201.png)
			- metric `[5/0]` indicates distance of 5

## Summary Static Route (Route aggregation/Supernetting)
- To reduce number of entries in the routing table (for ISPs with thousands of routes for orgs), useful to **replace many similar routes** with <font color="#00b0f0">summary static route</font> to improve performance
- Example: ![image-19](attachments/image-19%201.png)
	- A summary static route with a shorter prefix length of `200.13.16.0/20` to ISP_A
- Calculation (summary route):
	- ![image-20](attachments/image-20%201.png)
	- Longest prefix matching rule to determine a route
- Example: If Organisation changes to ISP_B
	- it needs to change its network block `200.23.18.0/23` to the new ISP
	- Backbone ISP will only need to add the specific route `200.23.18.0/23` to ISP_B
	- ![image-21](attachments/image-21%201.png)

## Open Shortest Path First (OSPF)
- link state routing protocol
	- requires every router to learn and use Dijkstra's algorithm
	- algorithm: compute lowest-cost paths to remote subnets for adding into routing table
- Divided into 3 phases:
	- Phase 1: Discover adjacent neighbouring routers
	- Phase 2: Learn network topology
	- Phase 3: Compute lowest-cost paths to remote subnets 
- Current version uses OSPFv2 for IPv4
- Format:
	- ![image-22](attachments/image-22%201.png)
	- IP Header
		- Destination IP(multicast):
			- `224.0.0.5` if sending to all routers running OSPFv2
			- `224.0.0.6` if only sending to OSPF designated routers
	- Protocol Number = decimal 89
	- Type field
		- indicate 5 different types of OSPF packets
	- Router ID
		- 32-bit unique identifier of the router sending the OSPF packet
		- Denoted as Dotted decimal form
		- Determined in order of precedence:
			1. Configured explicitly for Router ID
			2. If Router ID not configured:
				- compare IP addresses of the<font color="#00b0f0"> loopback interfaces</font> if configured
					- the numerically largest IP will be the router ID
			3. If loopback addresses is not configured, compare IP addresses of the <font color="#00b0f0">physical interfaces </font>which **must be configured**.
				- The numerically largest IP will be the router ID
	- Area ID
		- contains area number where OSPF router is located
			- Purpose: able to support large enterprise LAN with hundreds of routers
			- separate routers into smaller groups to improve performance
			- ![image-23](attachments/image-23%201.png)
			- <font color="#ff0000">This Module: only focus single-area OSPF</font>
### Discover adjacent neighbouring routers:
Enable OSPF for an interface
- Method 1: 
	- ![image-24](attachments/image-24%201.png)
		- `network` command used to indirectly enable interface of a router to run OSPF
			- uses a wildcard mask `0.255.255.255`
				- specify the number of bits for the network/subnet prefix
				- wildcard mask is the opposite of subnet mask 
					- by using '0' instead of '1' to denote network prefix
				- written in dotted decimal notation
				- Conversion from subnet mask to wildcard mask:
					- ![image-25](attachments/image-25%201.png)
			- size of subnet configured in `network` command can <font color="#00b0f0">be equal or larger</font> than the subnet configured on the router interface
- Method 2:
	- ![image-26](attachments/image-26%201.png)
		- `ip ospf` command in interface configuration mode
Interface state:
- Change from `Down` to `Init`
- Starts multicasting <font color="#00b0f0">OSPF Type 1 Hello Packet</font> out its interface
	- for discovery of neighbouring routers
- Example:
	- ![image-27](attachments/image-27%201.png)
		- During the `Init` state
			- If router **does not receive** Hello packet from a neighbouring router
				- it send its Hello packet without `Neighbour` field
			- If router has **already received** a Hello packet
				- it send its Hello packet **with** the **Router ID of the neighbouring router** in the `Neighbour` field
Format of OSPF Hello packet after OSPF Header:
- ![image-28](attachments/image-28%201.png)
	- Neighbour field
		- indicate list of neighbouring routers
For multiaccess Ethernet LAN (multiple routers connected to a subnet)
- direct exchange of OSPF packets between routers can become excessive:
	- ![Demo-Saturacion-con-LSA](attachments/Demo-Saturacion-con-LSA.gif)
- Concept of <font color="#00b0f0">Designated Router</font> (DR) and <font color="#00b0f0">Backup Designated Router</font> (BDR)
	- reduce amount of exchanges
	- all other non-DRs (DROTHER) **ONLY** exchange OSPF packets with DR and BDR
	- DR responsible to send updates to other routers
		- BDR take over if DR fails
	- ![Role-of-the-DR](attachments/Role-of-the-DR.gif)
	- Election of DR and BDR:
		- Based in this order:
			1. Priority: 
				- **highest** OSPF priority will be elected DR
				- second highest as BDR
			2. Router ID: if priorities are same
				- Router with **numerically largest** router ID will be elected DR and the second BDR
		- **DONE in PHASE 1**
			- uses DR and BDR fields in the **OSPF HELLO packet**
			- any router that joins the subnet will <u>not</u> take over even with higher priority or router ID
After <font color="#00b0f0">receiving Hello packet **with its OWN Router ID** </font>in the `Neighbour` field in the `Init` state:
- Transit to `2-Way` state to start OSPF Phase 2
### Learn Network Topology
- Routers will start learning the topology from each other
Transit from `2-Way` to `ExStart` state to initialise the exchange of <font color="#00b0f0">OSPF Type 2 DBD Packet</font>(Database Description), and then transit to `Exchange` state to start exchanging the DBD packet.
- ![image-29](attachments/image-29%201.png)
- Every Router needs to maintain an OSPF database called <font color="#00b0f0">link-state database</font>, which contains the topology of network.
	- instead of sending full LSAs (link-state advertisement) to a new neighbour
		- routers first exchange compact summaries (DBD Packets)
			- contain only LSA headers (metadata)
			- reduces packet size for transmission
			- also enable routers to **verify whether their databases are complete**
- OSPF DBD Format:
	- ![image-30](attachments/image-30%201.png)
- If the latest DBD packet contains more current link-state entries (means it is time to update)
	- Router transit to `Loading` state, which will use
		- OSPF Type 3 Link State Request (LSR) packets to request for details of required links
		- OSPF Type 4 Link State Update (LSU) packets containing details of the requested links
		- OSPF Type 5 Link State Acknowledge (LSAck) packets used for acknowledging the LSUs
- When databases are updated and synchronised
	- Routers transit to `Full` state
	- ![image-31](attachments/image-31.png)
### Compute Lowest-Cost Path to Remote Subnets
Each router uses **Dijkstra's Algorithm**, to compute lowest-cost path from itself to other routers
- Example **Iteration 1**:
	- ![image-32](attachments/image-32.png)
		- R1 will try to determine **cost** from itself to all other routers in the network topology
			- routers <font color="#00b0f0">not directly reachable </font>are given max cost tentatively
			- if more than <font color="#00b0f0">1 path of the same lowest-cost</font>, any 1 or more path may be chosen
- Example **Iteration 2**:
	- ![image-33](attachments/image-33.png)
		- R1 will update `cost to R4` since the new cost is lower (15<20)
			- next lowest-cost path is selected
- Example **Iteration 3**:
	- ![image-34](attachments/image-34.png)
		- R1 update cost to R5 since new cost from itself via R3 and R4 is lower
		- R1 to R2 cost is computed
- Example **Iteration 4**:
	- ![image-35](attachments/image-35.png)
		- No update of cost to R5 via R2 since higher
		- Lowest cost path to R5 is selected and the algorithm ends.
- R1 can update the routing table with the lowest-cost paths to remote subnets
	- ![image-36](attachments/image-36.png)
		- R1 updates its routing table with paths to remote subnets `10.6.0.0/16` and `10.7.0.0/16` reachable via R3
		- <font color="#00b0f0">O represents OSPF</font> 
			- For subnet 10.6.0.0/16,
				- Metric is `[110/7]`
					- <font color="#00b0f0">110 is the default OSPF administrative distance</font>
					- 7 is the total path cost to the subnet
						- <font color="#00b0f0">sum of the outgoing interface cost </font>
							- From R1 to R3, R1 outgoing int is `5`, R3 outgoing to the network is `2`
- After iteration 2 (R1 to R3 to R4):
	- Routing table: 
		- ![image-37](attachments/image-37.png)
		- Remote subnets 10.8.0.0/16 and 10.10.0.0/16
			- 5+10+2
			- 5+10+10
- After iteration 3 (R1 to R2, R1 to R3 to R4):
	- Routing table:
		- ![image-38](attachments/image-38.png)
		- Remote subnets 10.5.0.0/16 and 10.9.0.0/16
- After **iteration 4** (R1 to R3 to R4 to R5):
	- Routing table: 
		- ![image-39](attachments/image-39.png)
		- Remote subnet 10.11.0.0/16
<u>Load Balancing</u>:
- Criteria: Same lowest-cost to the same subnet
	- By default: equal lowest-cost paths is 4
		- configurable using maximum-paths subcommand under the `router ospf`
- Different load-balancing implementations by different vendors
	- per-packet basis
	- per-destination IP address basis
- 3 different ways to configure interface cost:
	- configure reference-bandwidth in Mbps (10000 denotes 10Gbps)
	- configure interface bandwidth in kbps (128 denotes 128 Kbps)
	- configure interface cost directly
- If not configured, the interface cost is determined based on formula
$$
\begin{gathered}
\text{Interface cost}=\frac{\text{Reference-bandwidth}}{\text{Interface-bandwidth}}\\
\\
\text{where default reference-bandwidth is 100Mbps}
\end{gathered}
$$
- Table of default interface cost **for various bandwidth**:
	- ![image-40](attachments/image-40.png)
		- 10gbps, 1gbps, 100mbps have the same Interface cost
		- will not allow Dijkstra's algorithm to properly select fastest link speed
	- **Recommended to configure the reference-bandwidth** to <font color="#00b0f0">match largest interface bandwidth available</font> in enterprise LAN
		- ![image-41](attachments/image-41.png)
		- ![image-42](attachments/image-42.png)
			- changed cost to 10 

## OSPF Passive Interface
OSPF not required on access switch SW1 and laptops
- ![image-43](attachments/image-43.png)
- can be optionally configured
- to save bandwidth and for better security

## OSPF Default Route Propagation
- ![image-44](attachments/image-44.png)
	- By default, R1 will not propagate its default route to internal routers
	- Can be configured to do so, `default-information originate`
		- so that internal routers and switches can forward user packets destined for the Internet through the edge router
