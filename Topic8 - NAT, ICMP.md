# Topic8 - NAT, ICMP
## Network Address Translation (NAT)
- ![image](attachments/image%2010.png)
	- ISP may give enterprises a public address block for NAT while a single IP for residential
- Flow:
	- ![image-1](attachments/image-1%207.png)
		1. When the client sends a packet, IP header contains private IP
		2. The router will translate the private IP to public IP `200.1.1.1`
		3. Server replies using public address of the router as destination IP
		4. Router will translate the public address back to private address

## NAT table
- ![image-2](attachments/image-2%204.png)
- Terminologies are from the perspective of the local router & Internet respectively
	- Inside Local
		- **private** address of the client as seen on the internal network
	- Inside global
		- **public** address of the local private network, public IP to represent the internal host on the Internet
	- Outside local & outside global
		- Outside Local: the public IP of the server as seen by the local router
		- Outside Global: the public of the server as seen by the Internet
		- Typically the same

## Static NAT
- mainly used for a local private server with a private address to be translated to a public address accessible from the Internet
	- any user from the Internet can connect using its public address and it will be translated by NAT-enabled router
- ![image-3](attachments/image-3%204.png)
	- If no connections are made, outside local & global are empty
	- Inside global and inside local are addresses representing the local network
- When connection is made
	- ![image-4](attachments/image-4%203.png)
		- for a brief duration

## Dynamic NAT
- configured with a <font color="#00b0f0">pool of public addresses</font>
- temporarily allocate 1 public address to the host
	- once finishes, will be returned to the pool 
- ![image-5](attachments/image-5%203.png)
	- need to configure public address pool
	- also need to configure access list for private addresses
- When a user pings a remote server: 170.1.1.1
	- ![image-6](attachments/image-6%203.png)
		- Entry inserted for brief duration
- Not scalable because users will wait if all public addresses in the pool are used

## Port Address Translation (PAT)
- Ability to translate the port number field in the transport header at layer 4
	- also translates `query ID` field from ICMP packets
- default for home router
	- a single IPv4 allocated to support many users in the home network
- 16 bits for port number, can support 65536 private addresses with <font color="#00b0f0">just 1 public address</font>
- ![image-7](attachments/image-7%201.png)
	- PAT will use the same port number if available, if not it uses the next higher port number
- When 2 hosts, with 1 host running 2 processes are accessing the internet concurrently:
	- ![image-8](attachments/image-8%203.png)
		- `10.1.1.2` shows a host having 2 processes

## NAT/PAT Pool Overload
a combination of dynamic NAT and PAT where a pool of public addresses are configured for PAT
- PAT pool overload typically configured for enterprise network using 1 or few public addresses 

## Internet Control Message Protocol (ICMP)
- to troubleshoot network connectivity issues
- is part of IP data (designed to be carried over IP)
Types of messages:
1. ICMP error message
2. ICMP request
3. ICMP reply
- ![image-9](attachments/image-9%203.png)
Format:
- ![image-10](attachments/image-10%203.png)
- Type field:
	- for indicating the type of ICMP messages
- Code field:
	- for indicating the sub-type of ICMP messages if applicable
		- e.g. destination unreachable message
- Checksum field:
	- error detection
- ![image-11](attachments/image-11%203.png)
	- ICMP echo request:
		- type 8
		- no subtype
	- ICMP type 0 echo reply
		- type 0
		- no subtype
- ID field used for PAT
	- identifies specific sessions but not involved in the translation process
- ![image-17](attachments/image-17%202.png)
	- ICMP time exceeded error

## Echo Request & extended
![image-12](attachments/image-12%202.png)
- Echo request from a router using the router's outgoing interface IP address as the source IP
Extended echo request from a router:
- can specify source IP 
- ![image-13](attachments/image-13%202.png)
- ![image-14](attachments/image-14%202.png)
- or use this `ping <ip> source <intf/ip>`

## Traceroute
- Trace the path of a packet travelling through the network
- ![image-15](attachments/image-15%202.png)
	- Shows the destination IP of the incoming interface for each stage of traceroute
- traceroute uses <font color="#00b0f0">**incremental values in the IP header TTL**</font> field for each successive packet 
	- ![image-16](attachments/image-16%202.png)
	- Echo request: destination IP to destination host
	- 1st request: set TTL to 1
		- will be dropped by the first router
		- will send a ICMP type 11 (time-exceeded error) back to source
	- 2nd request: set TTL to 2
		- will be dropped by second router
		- will send a ICMP type 11 (time-exceeded error) back to source
	- 3rd request: set TTL to 3
		- destination host will reply with Echo reply

## ICMP Destination Unreachable Error
Message types using different codes:
- ![image-18](attachments/image-18%202.png)
- If `Destination host unreachable`, it could mean that there is no route in routing table
