# Topic10 - Layer7, DHCP, DNS, HTTP

## Application Layer
- actual network applications and associated protocols are designed for users to communicate over the networks or Internet

## Socket and Socket Programming
- **Socket**: a pair of IP address and port number identified as a **communication endpoint**
- **Socket API**: Socket programming uses socket APIs to simplify programming network applications. 
	- only need to focus on the design of network application to meet user needs
	- can call socket API to send & receive messages over the Internet 
	- ![image](attachments/image%2012.png)

## Client-Server Model
- A server application is developed and run as a server process 
	- opens a **server socket** listening passively & waits for communication
- A client application is ran as a client process
	- opens a client socket to initiate communication with server socket
- Both sockets, a type of transport service will together uniquely identify a communication channel
	- ![image-1](attachments/image-1%209.png)

## Peer-to-peer Model
- An extension of client-server model
	- both hosts are able to run as a server and client concurrently

## Universal Resource Locator (URL)
- standard naming mechanism 
	- to specify destination process
	- ![image-2](attachments/image-2%206.png)
- Requires **IP address/domain name** (resolved into an IP by DNS)
- Consists of a **port number** too, to reach the destination process
- Most servers are running in well-known ports assigned by IANA
	- applications will <font color="#00b0f0">assume the use of well-known ports</font> associated with **their respective protocols** to reach destination process

## Dynamic Host Configuration Protocol (DHCP)
- application layer protocol ran over **UDP**
- to lease
	1. IP address
	2. Subnet mask
	3. Default Gateway
	4. (Optional) DNS IP address
- runs on **port 67**
- <font color="#00b0f0">DHCP Client: runs on port 68</font>
- Historically, BOOTP server broadcasted replies and could confuse other hosts listening on the same port
### DHCP Overall Operation
![image-3](attachments/image-3%206.png)
### DHCP Message Format
![image-4](attachments/image-4%205.png)
- 1-bit broadcast flag: able to receive unicast or broadcast
### DHCP Discover (Code 1)
 Host will <font color="#00b0f0">broadcast</font> DHCP Discover messages looking for available DHCP servers
- ![image-5](attachments/image-5%205.png)
- Client Source IP: 0.0.0.0
- Client Port: 68 (DHCP Client)
- Destination IP: Broadcast (255.255.255.255)
- Destination Port: 67 (DHCP Server)
- DHCP
	- `ciaddr` (client IP): 0.0.0.0
	- `chaddr` (client hardware address): 00:a0:24:71:e4:44
		- to allow DHCP servers to differentiate DHCP Discover messages from different hosts
	- Broadcast flag is set
		- indicating that the client is able to receive **only broadcast** DHCP Offer messages
### DHCP Offer (Code 2)
A DHCP Server receives a DHCP Discover -> respond with a DHCP Offer
- DHCP Offer format:
	- ![image-6](attachments/image-6%205.png)
		- Source IP: IP of DHCP Server
		- Destination IP: Broadcast or unicast
			- Broadcast if broadcast flag was set
			- Unicast if broadcast flag was not set
				- It can be unicast IP because the client may provide a previously assigned IP in `ciaddr` 
				- ARP/LL address resolution: Server can ARP for the client's MAC and send an Ethernet frame addressed to that MAC
					- client NIC and kernel will accept frames for the client's hardware address
		- `yiaddr`: <font color="#00b0f0">Offered IP Address</font>
			- 172.16.1.10
		- Options: DHCP server: 172.16.1.5
			- DHCP Server IP
				- to identify this server in cases where there are multiple DHCP servers, also to be used later
				- Used by clients in DHCPREQUEST to indicate which server’s offer they accept (when multiple offers received) or which server they are renewing with.
				- Used by servers in DHCPOFFER and DHCPACK to identify themselves.
		- Options: Type 2
### DHCP Request
Purpose: To accept 1 DHCP Offer
- A host may receive multiple DHCP Offer messages (if more than 1 DHCP server)
- Select 1 DHCP Offer to reply and decline the rest by sending a **DHCP Request**
- DHCP Request format:
	- ![image-7](attachments/image-7%203.png)
		- Source IP: 0.0.0.0 
			- offered IP not confirmed
		- Destination IP: 255.255.255.255
			- broadcast so that **other** DHCP servers will receive and know that **their DHCP offer messages are declined**
		- `yiaddr`: now 0.0.0.0
		- Requested IP: 172.16.1.10
			- Offered IP now contained inside the Requested IP
		- DHCP Server: 172.16.1.5
			- DHCP Server IP to specify this server

### DHCP Acknowledge
- Server replies with DHCP Acknowledge to confirm the lease of offered IP
- ![image-8](attachments/image-8%205.png)
	- Source IP: DHCP IP:67
	- Destination IP: Broadcast or Unicast
		- depends on broadcast flag
	- `yiaddr`: offered IP
	- Options: Type 5: ACK
	- DHCP Server: Server IP

### DHCP Release (from host)
![image-9](attachments/image-9%205.png)
- Source IP: Client's IP
- Destination IP: DHCP Server IP
- Code 1 (request)
- `ciaddr` contains the <font color="#00b0f0">leased IP address to return</font>
- Options Type 7 (**Release**)

### DHCP Relay Agent
- **Tackle**: DHCP messages sent using broadcast IP (255.255.255.255) is only broadcasted within that subnet
	- A need to have DHCP relay agent to relay broadcast DHCP Discover and DHCP Request messages
- Commonly, default gateway (router) is **configured as the DHCP relay agent** using the `ip helper-address [DHCP IP]` command
- ![image-10](attachments/image-10%205.png)
	- The **broadcast** DHCP Discover is changed to <font color="#00b0f0">unicast DHCP Discover</font> (and the Source is from the R1)
	- `giaddr` field in the DHCP Discover will be inserted
		- IP address of the DHCP relay agent
- ![image-11](attachments/image-11%205.png)
	- DHCP server will reply with OFFER to the DHCP **relay agent**
		- relay agent will convert it back to unicast/broadcast DHCP Offer to send back to the host

## Domain Name System (DNS)
- resolve domain name to an IP address

### DNS Hierarchy
![image-12](attachments/image-12%204.png)
- Starts from Root Domain
- Top-Level Domains (TLD)
- Second-Level Domains
- followed by subdomains
Destinations (Host or server) is uniquely identified by its **fully-qualified domain name (FQDN)** by combining its hostname together with all the domain names
- commonly written in dot-separated notation
- `Server1.fabrikan.co.jp`

### DNS Zones
Domain name spaces are divided into zones 
- delegated zones for respective organisations to manage
- Example of .ca
	- ![image-13](attachments/image-13%204.png)
		- `bc` and `sk` are not delegated and therefore, `.ca` authoritative servers are serving the record for names under `bc.ca or sk.ca`
			- just like `asdasdasd.google.com`, the name server will still be handled by `google.com`
		- `ab` is shown as a delegated child zone

### DNS Authoritative Name Servers
Each organisation sets up **servers** known as <font color="#00b0f0">Authoritative Name Servers</font> for the zone that is responsible
- forming a hierarchy
- ![image-14](attachments/image-14%204.png)
#### Root Name Servers
13 Root Name Servers synchronised and operated by different organisations
- ![image-15](attachments/image-15%204.png)
- ![image-16](attachments/image-16%203.png)
- More than 1800 instances of the server are distributed all across the world
	- accessible via anycast using the <font color="#00b0f0">IP address of the 13 root name servers</font>
		- Anycast enables an **IP** to be **shared by different servers in different locations** where routers will route to the nearest server

### DNS Flow
![image-17](attachments/image-17%203.png)
- A DNS query from a client can result in multiple DNS queries

### Types of Name Servers
- Non-authoritative DNS 
- Authoritative DNS
2 common implementation types:
1. Recursive
	- mostly implemented by non-authoritative DNS servers
	- meant to receive queries from DNS client
	- no answer -> query on behalf of DNS client to find the authoritative server for the answer
2. Iterative
	- mostly implemented by authoritative DNS servers
		- Example: Root & TLD servers
	- If no answer in its records
		- <font color="#00b0f0">refer to next</font> appropriate DNS server
2 types of non-authoritative DNS servers
3. caching
	- cache the past DNS replies
	- able to directly reply back to DNS client if the same DNS query is received
4. forwarding
	- forward queries to another DNS server for assistance

### DNS Resource Records
- Data stored in DNS server known as Resource Records (RR)
- Common types of RRs:![image-18](attachments/image-18%203.png)
	- **NS records are the delegation of child zones**, it will show the authoritative servers for that zone
		- If an NS hostname is inside the child zone, **the parent should include A/AAAA records to allow resolvers** to reach those name servers

### DNS Ports & Message Format
- DNS server runs on UDP port 53
- DNS client may be assigned any private port dynamically by OS
- Message Structure:
	- ![image-19](attachments/image-19%202.png)
		- Reply Message contains the original DNS Query message

### DNS Examples
1. DNS reply received when querying a **root server**
	- ![image-20](attachments/image-20%202.png)
		- root server replied with 0 answer and a list of `.com` TLD servers in NS records
		- A records to correspond IP addresses to query
2. DNS reply received when querying one of `.com` TLD servers
	- ![image-21](attachments/image-21%202.png)
		- TLD server replies with 0 answer and a list of example.com authoritative servers with their corresponding A records
3. DNS reply received when querying one of the example.com authoritative servers
	- ![image-22](attachments/image-22%202.png)
		- example.com authoritative server replies with 1 answer resolving the domain name `www.example.com` to its A record in the ANSWER section
			- since the authoritative server for `example.com` hosts the `example.com` zone (child zone) (responsible the name space of `example.com`)

## Hyper-Text Transfer Protocol (HTTP)
- standard application-layer protocol for carrying **Web traffic**
3 versions of HTTP:
- HTTP/1.1, HTTP/2, HTTP/3
- ![image-23](attachments/image-23%202.png)
- Traditional Protocol running over TCP port 80: HTTP/1.1
- Secure websites running Transport Layer Security and TCP at port 443: HTTP/2
- QUIC (Quick UDP Internet Connection) at port 443: HTTP/3

### HTTP Operation
A client (web browser) will initiate a HTTP Request for an object (can be HTML, javascript, image files) to a web server
- Web server will reply with a HTTP response containing the requested object
- ![image-24](attachments/image-24%202.png)
A web page typically comprises of multiple objects distributed at different web servers
- ![image-25](attachments/image-25%202.png)
- Client will need to init multiple HTTP Requests

### HTTP Message Format
- designed to be text-based
Request:
- ![image-26](attachments/image-26%202.png)
Response:
- ![image-27](attachments/image-27%202.png)

