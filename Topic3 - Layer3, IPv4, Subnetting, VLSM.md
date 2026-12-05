# Topic3 - Layer3, IPv4, Subnetting, VLSM
## Network Layer
- provides transport layer with service of **host-to-host** or **source-to-destination** delivery of data
	- may be separated by 0 or more nodes
Different options for implementing the network layer:
- ![image](attachments/image.png)

## Desirable Design considerations for the Internet
1. <font color="#00b0f0">Scalability</font>
	- to be able to have world-wide coverage
2. <font color="#00b0f0">Performance</font>
	- to be of low **overhead** so as not to cause unnecessary delay
3. <font color="#00b0f0">Robustness</font>
	- to be able to continue functioning despite **isolated faults scattered** throughout the networks
4. <font color="#00b0f0">Cost</font>
	- to be as **resource efficient** as possible
	- to be low-cost and affordable for anyone using the network

## Datagram Network (IP Networks)
- Example: IP Networks
- evaluated to be the most suitable for the Internet (World-Wide Web)
- Protocol used: Internet Protocol (IP)

## Routers (Packet-Switches)
- used to interconnect together different physical networks worldwide
- ![{6959F72A-BFF7-4573-AFC9-7615F38D8427}](attachments/{6959F72A-BFF7-4573-AFC9-7615F38D8427}.png)
	- Routers are interconnected so that Host A can reach Host X through **different links**
		- even if any of the routers or links are down
- Only few ethernet ports in contrast to a switch
- A router has **Pluggable interface Module (PIM)** and **Network Interface Module (NIM)** expansion slots
	- Can be purchased and inserted to have extra ports
	- Able to interconnect different networks with different layer-2 technologies together
- Example for de-encapsulation, re-encapsulation, <font color="#00b0f0">addressing, routing, fragmentation & reassembly</font>:
	- ![{0BBCFAA4-8340-4FB3-95B3-9DB4E1D53D89}](attachments/{0BBCFAA4-8340-4FB3-95B3-9DB4E1D53D89}.png)
		- Data-link layer of router
			- <font color="#00b0f0">De-encapsulation</font>:
				- De-encapsulate the data link frame in order to process the IP packet
					- To determine the next link to forward to
			- <font color="#00b0f0">Re-encapsulation</font>
				- Re-encapsulate the IP packet with new data link frame
		- Network layer of router
			- <font color="#00b0f0">Addressing</font>: 
				- appending IP addresses as part of the network header
					- For identifying source and destination
			- <font color="#00b0f0">Routing</font>: 
				- determine next link to forward the IP packet
			- <font color="#00b0f0">Fragmentation and reassembly</font>:
				- If packet size > Maximum Transmission Unit (MTU) of the **data link layer of the next link to forward to**
					1. Fragment the original packet into smaller fragments to fit within the MTU
					2. **Network layer at destination** is to reassemble the fragments back to its original packet.

## Packets (IP Datagrams / IP Packets)
- data that are sent in small chunks
- Upon arrival at the router, each packet is **processed independently**, and may be forwarded onto different link depending on load and status of the links when the packet arrives **(load balancing)**
- can be sent independently without the need to establish a connection
	- packets may **arrive out-of-sequence, be lost or be discarded due to error**
	- Therefore, **IP networks** are said to be providing <font color="#00b0f0">connectionless best effort delivery of data.</font>
		- **Connectionless**: a communication model where data is sent as independent packets without establishing or maintaining a dedicated end-to-end session
		- **Best-effort delivery**: network makes no guarantee about delivery, ordering or duplication
		- Not a concern as
			- Network Design Criteria > Reliable delivery (can be provided by the transport layer)


## IPv4 & IPv6
2 IP versions in the network layer
- IPv6 is incompatible with IPv4, viewed as 2 separate logical networks
- Most OS implement dual networking stacks

## IPv4 Network Header Format
![{3A1A0092-E66E-47A4-8203-F23DD36088B5}](attachments/{3A1A0092-E66E-47A4-8203-F23DD36088B5}.png)
- Version (VER):
	- 4-bit
	- Indicate IP version
	- IPv4 binary: `0100`
- Header Length (HLEN):
	- 4-bit
	- Length of header (usually 20 bytes if no option field)
	- It is calculated by **multiplying 4**, interpreted to be this way
		- Binary value `0101` equivalent to decimal 5, multiply 4 to be interpreted as 20-byte header
- Service:
	- Updated to support differentiated service
- Total Length:
	- 16-bit
	- Total length of IP packet including header and data
	- Max size is $2^{16}$ = 65536 bytes
- Identification, flags and fragmentation offset:
	- <font color="#ff0000">discussed in lab</font>
- Time to live:
	- 8-bit
	- Countdown counter to prevent an IP packet from being circulated forever
	- Mechanism:
		- At each router, value will decrement by 1
		- IP packet will be discarded when it reaches 0
- Protocol:
	- 8-bit
	- Indicate type of data being carried
	- `0x01` for ICMP
	- `0x06` for TCP
	- `0x11` for UDP
- Header checksum:
	- 16-bit
	- Error detection using a different error detection algorithm from Ethernet FCS
- Source IP:
	- <font color="#ff0000">discussed later</font>
- Destination IP:
	- <font color="#ff0000">discussed later</font>
- Option:
	- Rarely used and many options have been deprecated (RFC 6814)

## IANA & ICANN
IP addresses are managed by a department IANA in ICANN, which distributes pools of IP addresses to 5 Regional Internet Registries (RIR)
1. ARIN
2. LACNC
3. AfriNIC
4. RipeNCC
5. APNIC - Asia Pacific
Organisations can join their RIRs as members to obtain IP Addresses directly. Alternatively, small organisations subscribe to ISPs to obtain IP addresses. 
- Currently IPv6 is available

## IP address
- 32-bit length, written in dotted decimal notation
- Can lookup via WHOIS service
- `whois -h [RIR whois server] SIT`

## Classful Addressing
During early days of internet, IP addresses were split into 5 different classes.
- ![](attachments/image_20240121082709229.png)
	- Classes A, B and C for unicast
	- Class D for multicast
	- Class E for experimental
Network ID
- Identify organisation allocated by RIR
Host ID
- For organisations to manage internally and allocate addresses to hosts
Classful addressing may be wasteful as organisations may not use up all their allocated addresses
- Class A: $2^{24}$ hosts
- Class B: $2^{16}$ hosts
- Class C: $2^{8}$ hosts
Additionally, it may not be enough for some organisations

## Network Mask
Network Mask defines which part of the IP address is network part or host part.
- Network Part
	- aka Prefix, shared, Network ID, subnet ID (in bits)
- Host part
	- aka Host ID, device

## Classless Inter-Domain Routing (CIDR) Addressing
- RFC 4632
- Allows RIRs to allocate IPv4 address blocks with different bit length for the network ID to different organizations with different needs.
- ![](attachments/image_20240121084036283.png)
	- Network part of 22 bits (represented by /22)
	- Host ID: 10 bits
		- 32 bits - 22 bits

## Public & Private Addresses
Not enough IPv4 addresses
- Class addresses are now public addresses
RFC 1918:
- 3 blocks are reserved to be private IPv4
- ![](attachments/image_20240121143601769.png)
	- Meant for internal private networks
	- Can be translated to public addresses via NAT

## Special IP addresses
- 0.0.0.0/8 : reserve for indicating this network or host, e.g. use as source address in DHCP discover message when a host has no IP address but is required to send out an IP packet
- 127.0.0.0/8 : reserve for use as loopback addresses within a host, e.g. 127.0.0.1 is commonly used for a host to communicate with itself;
- 169.254.0.0/16 : reserve for use as link-local addresses for OS to assign to a host when it fails to obtain an IP address from a DHCP server;
- 192.0.2.0/16 : reserve for use in documentation and textbook when illustrating networking examples;
- 255.255.255.255/32 : reserve for use as limited broadcast address within the subnet where the IP packet is sent.

## Fixed Length Subnet Mask (FLSM)
Organisations split network into subnets for network performance and security
- They will need to split original Host ID into
	- Subnet ID
		- bits here indicate number of subnets 
	- remaining Host ID
		- bits here indicate number of hosts per subnet
	- ![](attachments/image_20240121093216778.png)
		- 20 subnets required
			- $2^5$ = 32 required for subnet ID
				- 5 bits
		- Left with 11 bits for Host ID
			- Can support $2^{11}$ = 2048 hosts per subnet
		- 5 subnets example: ![](attachments/image_20240121101138825.png)

## Special Use Subnet Address
The first and last host IDs of each subnet is reserved
1. Network address
	- host IDs with all bits 0
	- for identifying this subnet
2. Broadcast address
	- host IDs with all bits 1
	- used as broadcast address for this subnet
	- Used for frame forwarding

## Limited broadcast vs Directed broadcast address
Limited broadcast example:
```
Network: 192.168.1.0/24
Local hosts: 192.168.1.1, 192.168.1.2, 192.168.1.3
Limited Broadcast: 255.255.255.255
```
- only within subnet
Direct broadcast example:
```
Network Address: 192.168.1.0
Directed Broadcast: 192.168.1.255
```
- target external subnet
- ICT2217 Network Security, routers now by default, disable support for directed broadcast due to security risk

## Variable Length Subnet Mask (VLSM)
Problem: point to point subnet, connecting 2 routers together, uses up a /21 IP address block is wasteful, since only 2 IP addresses are used
- **VLSM** is introduced which allows bit-length of subnet ID to be different for different subnets depending on the number of host IP needed for the subnet
Example:
```
Consider the same allocated IP address block 166.113.0.0/16 for an organization. Suppose that a larger subnet has 3000 hosts
Another subnet has 1500 hosts 

3000 hosts < 4096, 4096 = 2^12 = 12 bits Host ID, 4 bits for Subnet ID
1500 hosts < 2048, 2048 = 2^11 = 11 bits Host ID, 5 bits for Subnet ID
```
- VLSM chart: ![](attachments/image_20240121112709511.png)
Multi-subnet allocation:
- General guide: Start allocating subnet IP address block to the <font color="#00b0f0">biggest subnet</font> then down until the smallest subnet
1. **Host Requirement**
    - Calculate next power of 2 above host count
    - Determine host bits needed
    - Determine subnet bits
2. **Subnet Mask Calculation**
    - Count network bits
    - Convert to binary
    - Convert back to decimal
    - Calculate CIDR notation**
3. **Subnet Calculation**
	- Get starting IPv4
	- Subnet Bits[0] + 1bit & Hosts Bits - 1bit is ending IPv4
	- Get range, network address, broadcast address, usable hosts
- Continue:
```
Organisation IP address block: 166.113.0.0/16
166.113.0.0 s/m: 11111111 11111111 00000000 00000000

3000 hosts = 4 bits Subnet ID/12 bits Host ID
Subnet Mask: 11111111 11111111 11110000 00000000 = 255.255.240.0 (256 - 4 bits[16] = 240) = /20 [20 1's of network bits]
Calculation:
166.113 sssshhhh hhhhhhhh -> First subnet -> Range: 166.113.0.0 to 166.113. 00010000 00000000 -1 -> Range: 166.113.0.0 to 166.113.15.255

1500 hosts = 5 bits Subnet ID/11 bits Host ID
Subnet Mask: 255.255. 11111000 . 00000000 = 255.255.[256-8=248].0 = 255.255.248.0
= /21
Calculation:
Start from 166.113.16.0
116.113.0001shhh hhhhhhhh -> Range: 166.113.16.0 to 166.113.00011000 00000000 -1   -> Range: 166.113.16.0 to 166.113.23.255


Usable Addresses:
Range 166.113.0.0 to 166.113.15.255 with subnetmask 255.255.240.0/20
Network Address: 166.113.0.0
Broadcast Address: 166.113.15.255
Usable Hosts: 166.113.0.1 to 166.113.15.254, 4094 valid hosts

Range 166.113.16.0 to 166.113.23.255 with subnetmask 255.255.248.0/21
Network Address: 166.113.16.0
Broadcast Address: 166.113.23.255
Usable Hosts: 166.113.16.1 to 166.113.23.254, 2046 valid hosts
```

## Class B Subnetting chart
| Subnet mask (In slash notation) | Subnet mask (In decimal notation) | Network bits | Host bits | Subnets | Block Size or Total Hosts addresses | Valid hosts addresses |
| ------------------------------- | --------------------------------- | ------------ | --------- | ------- | ----------------------------------- | --------------------- |
| /16                             | 255.255.0.0                       | 0            | 16        | 1       | 65536                               | 65534                 |
| /17                             | 255.255.128.0                     | 1            | 15        | 2       | 32768                               | 32766                 |
| /18                             | 255.255.192.0                     | 2            | 14        | 4       | 16384                               | 16382                 |
| /19                             | 255.255.224.0                     | 3            | 13        | 8       | 8192                                | 8190                  |
| /20                             | 255.255.240.0                     | 4            | 12        | 16      | 4096                                | 4094                  |
| /21                             | 255.255.248.0                     | 5            | 11        | 32      | 2048                                | 2046                  |
| /22                             | 255.255.252.0                     | 6            | 10        | 64      | 1024                                | 1022                  |
| /23                             | 255.255.254.0                     | 7            | 9         | 128     | 512                                 | 510                   |
| /24                             | 255.255.255.0                     | 8            | 8         | 256     | 256                                 | 254                   |
| /25                             | 255.255.255.128                   | 9            | 7         | 512     | 128                                 | 126                   |
| /26                             | 255.255.255.192                   | 10           | 6         | 1024    | 64                                  | 62                    |
| /27                             | 255.255.255.224                   | 11           | 5         | 2048    | 32                                  | 30                    |
| /28                             | 255.255.255.240                   | 12           | 4         | 4096    | 16                                  | 14                    |
| /29                             | 255.255.255.248                   | 13           | 3         | 8192    | 8                                   | 6                     |
| /30                             | 255.255.255.252                   | 14           | 2         | 16384   | 4                                   | 2                     |

## Class C Subnetting chart
| Subnet mask (In slash notation) | Subnet mask (In decimal notation) | Network bits | Host bits | Subnets | Block Size or Total Hosts addresses | Valid hosts addresses |
| ------------------------------- | --------------------------------- | ------------ | --------- | ------- | ----------------------------------- | --------------------- |
| /24                             | 255.255.255.0                     | 0            | 8         | 1       | 256                                 | 254                   |
| /25                             | 255.255.255.128                   | 1            | 7         | 2       | 128                                 | 126                   |
| /26                             | 255.255.255.192                   | 2            | 6         | 4       | 64                                  | 62                    |
| /27                             | 255.255.255.224                   | 3            | 5         | 8       | 32                                  | 30                    |
| /28                             | 255.255.255.240                   | 4            | 4         | 16      | 16                                  | 14                    |
| /29                             | 255.255.255.248                   | 5            | 3         | 32      | 8                                   | 6                     |
| /30                             | 255.255.255.252                   | 6            | 2         | 64      | 4                                   | 2                     |
