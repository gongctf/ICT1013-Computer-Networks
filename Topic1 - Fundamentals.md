## Internet
interconnection of computer networks OR a network of networks interconnected by routers
## End devices (Hosts)
Computers, laptops, printers, IP phones

## Intermediary devices
Wireless routers, LAN switch, multilayer switch, router, firewall appliance

## OSI Model
7 layers

## TCP/IP model
4 layers
- ![image_20240101064410740](attachments/image_20240101064410740.png)

## Transport layer
Providing the service of process-to-process communication for the application layer

## Network layer
Providing the service of host-to-host communication

## Data link layer
Providing the service of node-to-node communication

## Protocol
Communication rules, must be established beforehand  
Standards like:
- IEEE for data link layer
- Request for Comments (RFC) for network, transport and application layers

## Protocol suite (Protocol stack)
A collection of inter-related protocols for communication at different layers of the network model

## Data encapsulation
Process of wrapping data with protocol information at each layer of the network stack.
- Data from application layer is encapsulated with the Transport Protocol header containing **sender port number and a destination port number**, forming a transport PDU
- A transport PDU is encapsulated by network protocol header containing **sender IP address and destination IP address** forming a network PDU
- A network PDU is encapsulated by data link protocol header and trailer, forming a data link PDU.
- Data link PDU is converted into signals for transmission at physical layer.

## PDU
Protocol data unit

## De-encapsulation (decapsulation)
The reverse process of data encapsulation