
# Topic 9
## Transport Layer
- designed to provide process-to-process communications
- The need to identify which process to deliver the IP packet to when it reaches the destination host

## Port numbers
- Layer 4 address
- 16-bit integer
- Total of of 65536 port numbers available
Divided into 3 different ranges:
- ![image](attachments/image%2011.png)

## Well-known ports/System ports
- assigned by IANA for common internet services (port 80, port 443, port 53)

## Registered/User ports
- assigned by IANA but for vendor proprietary services such as Cisco P2P Distribution Protocol (port 4051)

## Dynamic/Private ports
- unassigned
- used by OS to temporarily allocate to client processes run by user

## Transport Layer Services
- Problem: Ethernet and IP do not provide reliable delivery of data
	- 2 use cases where reliability may or may not be used: banking and video streaming or VoIP
	- Transmission Control Protocol (TCP) & User Datagram Protocol (UDP) were developed
- ![image-1](attachments/image-1%208.png)

## Quick UDP Internet Connections (QUIC)
- growing concern for security
- a new transport layer protocol
- gaining popularity with the introduction of HTTP/3
- developed over UDP, still considered to be a transport layer protocol
- similar but more efficient services by combining both TCP and Transport-Layer Security (TLS)
	- Congestion Control & Loss Recovery
	- Multistream

## User Datagram Protocol (UDP)
- only required to provide fast delivery of data than reliability
	- provide <font color="#00b0f0">unreliable connectionless datagram-oriented service</font>
- Designed with 1 service:
	- <font color="#00b0f0">Addressing</font>: to identify application process using **ports**
- Header Format:
	- ![image-2](attachments/image-2%205.png)
		- Source port
			- port number for identifying the process <font color="#00b0f0">sending the datagram</font>
		- Destination port
			- port number for identifying the process to <font color="#00b0f0">receive the datagram</font>
		- Total length
			- length of UDP header + user data
		- Checksum
			- for error detection only

## UDP Operation: Qotd
- Quote-of-the-Day (Qotd) operation:
	- ![image-3](attachments/image-3%205.png)
		- server listens on port 17 based on RFC 865
		- A user starts a Qotd Client process and requests on port 52000
			- the port is dynamically allocated by the OS
		- However, any communication error will be ignored leading to loss in communication
			- provide unreliable connectionless datagram-oriented service

## Transmission Control Protocol (TCP)
- required to provide reliable delivery of data
	- reliable connection-oriented and stream-oriented service
- complex design services:
	- Addressing: to identify application process using **ports**
	- Connection management: 
		- for reliability
		- client and server are <font color="#00b0f0">required to establish a connection before transmission</font> of data
			- close connection when done
	- Flow control:
		- only after connection is established
		- prevent sender from <font color="#00b0f0">transmitting too fast and overflowing the receiver's buffer</font>
	- Error control:
		- only after connection is established
		- to <font color="#00b0f0">detect error</font> in transmission and to <font color="#00b0f0">retransmit when error occurs</font>
	- Congestion control:
		- not tested
		- to limit sender from sending too much when the network is already congested
- Header Format:
	- ![image-4](attachments/image-4%204.png)
	- Source Port Address
		- port number of the sending application (**sender**)
	- Destination Port Address
		- port number of the receiving application (**receiver**)
	- Sequence Number
		- indicates the position of the first byte of data in this segment
			- crucial for ensuring data segments are processed in the correct order
	- Acknowledgement Number
		- specifies the next byte the sender expects to receive
			- confirm receipt of previous bytes
			- counter to keep track of every byte received
	- HLEN
		- 4 bits
		- In multiples of 4 bytes
		- Usually decimal 5, (i.e. $5\times 4=20$ bytes long header)
	- Reserved
		- typically unused
	- Flags
		- 6 bits
		- Control bits that **manage the state of the connection**. 
			- ACK (acknowledge)
			- RST (reset)
			- SYN (synchronise)
				- used to <font color="#00b0f0">initiate a connection</font>
			- FIN (finish)
				- indicates closure
			- URG (urgent)
				- urgent data, unused
			- PSH (push)
				- urgent data, unused
	- Window Size
		- specifies how many bytes of data the sender can transmit without requiring acknowledgement, plays a role in flow control
	- Checksum
		- ensures integrity of the segment, if does not match, segment is discarded, prompting retransmission
	- Urgent Pointer
		- urgent data, unused
	- Options and Padding
		- allow additional optional parameters + padding to ensure header is a multiple of 32-bits

## TCP buffers & TCP Operation: Qotd
- Quote-of-the-Day (Qotd) operation:
	- ![image-5](attachments/image-5%204.png)
		- server listens on port 17
		- A user starting a Qotd client process over TCP
			- will first establish a connection with the Qotd server which will init 2 pairs of buffers (aka windows)
				- buffers are for receiving and sending data
			- After connection is established
				- user application data are temporary stored in buffers as a <font color="#00b0f0">continuous stream</font>
					- then divided into segments for transmission
			- If any communication error occurs, TCP will timeout and retransmit the required segment, ensuring all user data are fully sent and received correctly.
		- TCP provides reliable connection-oriented and stream-oriented service

## TCP Connection Establishment
- implemented using **3-way handshake**
	- commonly called `SYN, SYN+ACK, ACK`
	- ![image-6](attachments/image-6%204.png)
		1. SYN: client sends the first segment of 3-way handshake
			- SYN (S) flag = 1
				- indicates the **sequence number (SN)** field 
					- contains an initial sequence number ($ISN_{c}$) to synchronise the starting byte number for the first pair of buffers
						- client is the sender
						- server is the receiver
						- ISN is the 32-bit number in sequence field and it is random, within $2^{31}-1$
		2. SYN+ACK: server replies with second segment of 3-way handshake
			- SYN (S) flag = 1
				- indicates the sequence number containing <font color="#00b0f0">ANOTHER</font> ISN ($ISN_{S}$) to synchronise the second pair of buffers
					- server is the sender
					- client is the receiver
			- ACK (A) flag = 1
				- acknowledges receiving the $ISN_{C}$ and the acknowledgement number contains $ISN_{C}+1$, the next byte number expected for the 
				  client-to-server stream
		3. ACK: client replies with third segment of 3-way handshake
			- ACK flag = 1
				- acknowledges receiving $ISN_{S}$ and the acknowledgement number (AN) field contains $ISN_{S}+1$ which is the next byte number expected for 
				  server-to-client stream
		- RFC 793 recommends ISN to be incremented by 1 in every 4 μs (microseconds)
			- 2 processes starting at 1 second apart will have a difference of 250000 in their ISNs
			- With 32-bit ISN, it will take around 4.77 hours for the same ISN to be used again
				- the probability of a delayed segment from an old connection being accepted as a valid segment in the new connection will be negligible

## TCP Flow Control
TCP implements **sliding-window flow control** to prevent sender from overflowing receiver's buffer.
- The receiver tells the sender exactly how much data it can handle via the TCP header in every segment is sends back
An example **sender's sending** buffer (window):
- ![image-7](attachments/image-7%202.png)
	- already initialised to ISN and the last octet sent and acknowledged by receiver was AN-1
	- The blue rectangular box represents the window size
		- number of bytes that can be sent to receiver without waiting for acknowledgement
	- When bytes are sent
		- shrink window size from the left edge (**trailing edge**)
		- will stop sending when window size = 0
	- When ACK is received
		- expand window size to W bytes (indicated in TCP header window size field), starting from AN (sequence number in the TCP header acknowledgement number field)
			- the fields are from the ACK header received
An example **receiver's receiving** buffer (window):
- ![image-8](attachments/image-8%204.png)
	- maintain window size representing bytes to be received
	- when bytes are received
		- shrink window size from left edge (trailing edge)
	- If not **ready** to receive more bytes
		- send ACK with `W = remaining window size` in the TCP window size field
	- If **ready** to receive more bytes
		- send ACK with `W > remaning window size` and expand window size from the right edge
	- The ready signal is determined by:
		- the app calls `read()` and clearing the buffer
		- the OS will recognise the buffer is willing to take in more data and will send an ACK
The whole flow:
- ![image-9](attachments/image-9%204.png)
	- send window adjusted by ACK received to be able to send more
	- receive window adjusted by the OS & app
	- W field to specify available window size
	- A segment with **no Sequence Number** (SN) represents no data sent (only in diagram context, pure ACK in reality will still attach a SN, a mandatory field, pure ACK will also not attach any data (data length = 0))
	- In practice, both client and server are using both pairs of windows to send and receive data simultaneously (full-duplex)
	- ACK is typically **"piggy-backed"** on data segment to <font color="#00b0f0">save transmission bandwidth</font>. 
		- Example: ![image-10](attachments/image-10%204.png)
			- both client and server are sending data to each other
			- server piggy-backed an ACK on sequence segment `15001` to acknowledge sequence of bytes up till `10000` received
		- If no data segment available to piggy-back acknowledgement
			- RFC 1122 recommends implementing **delayed ACK**
				- wait up to 0.5 seconds before sending an ACK segment with no data
					- hopeful there is data segment to piggy-back
					- if wait finishes, ACK now
				- If another segment is received within 0.5 seconds
					- ACK now
				- ![image-11](attachments/image-11%204.png)

## TCP Error Control
TCP uses retransmission timeout (RTO) for error control
- Could be due to:
	- Lost data segment or ACK
		- sender wait for timeout and retransmit
	- Damaged segment
		- receiver will detect based on checksum and <font color="#00b0f0">discard</font>
		- sender wait for timeout and retransmit
	- Duplicate segment (due to timeout and retransmission)
		- receiver will detect based on same Sequence Number, to discard and send ACK again
	- Out-of-order segment
		- receiver will detect based on Sequence Number, to re-order in buffer and send the most appropriate ACK
Lost ACK segment scenario example:
- ![image-12](attachments/image-12%203.png)
	- When the server receives the **duplicate segment**, it will discard and re-send ACK.
	- Why the server replies with `ACK: 701` is because it already received both `501` & `601`, no need to waste bandwidth resending data
Lost data segment scenario example:
- ![image-13](attachments/image-13%203.png)
	- Out-of-order segment received: receiver will re-order in buffer and send duplicate ACK immediately
	- After awhile, the segment fills the gap in buffer: receiver will send immediate ACK for the new highest cumulative byte (next real byte to receive)
	- A RTO timer is associated with each data segment sent
		- Implementation of the RTO timer is just 1 logical timer for 1 TCP connection
		- The RTO only **cares and looks for an increase in the AN** in the ACK
			- If AN does not move forward, RTO will timeout and resend the packet
			- If AN moves forward, RTO stops and TCP connection continues as per normal.
3 duplicate ACKs Scenario:
- ![image-14](attachments/image-14%203.png)
	- RFC 5681 recommends implementation of **fast retransmit**:
		- without waiting for RTO timeout and when <font color="#00b0f0">**3 duplicate ACKs are received**</font>
		- means 3 duplicate ACKs are received within the RTO 0.5 seconds timeout rule

## TCP Connection Closing
- when finishing transmitting application data
	- either client or server may initiate TCP connection closing, again implemented using 3-way handshake
- ![image-15](attachments/image-15%203.png)
	- uses FIN (f) flag in header
