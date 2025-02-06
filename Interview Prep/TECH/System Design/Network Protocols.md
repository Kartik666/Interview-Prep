1. Internet Protocol (IP)
2. Transmission Control Protocol (TCP)
3. User Datagram Protocol (UDP)
4. Hyper Text Transfer Protocol (HTTP)

**Internet Protocol (IP)**
The Internet Protocol (IP) is a protocol, or set of rules, for routing and addressing packets of data so that they can travel across networks and arrive at the correct destination. ****Data traversing the Internet is divided into smaller pieces, called **packets**. IP information is attached to each packet, and this information helps routers to send packets to the right place. Every device or domain that connects to the Internet is assigned an IP address, and as packets are directed to the IP address attached to them, data arrives where it is needed.

Once the packets arrive at their destination, they are handled differently depending on which transport protocol is used in combination with IP. The most common transport protocols are **TCP** and **UDP**.

**Transmission Control Protocol (TCP)**
The Transmission Control Protocol (TCP) is a transport protocol, meaning it dictates the way data is sent and received. A TCP header is included in the data portion of each packet that uses TCP/IP.

Before transmitting data, TCP opens a connection with the recipient. TCP ensures that all packets arrive in order once transmission begins. Via TCP, the recipient will acknowledge receiving each packet that arrives. Missing packets will be sent again if receipt is not acknowledged.

**TCP** is designed for reliability, not speed. Because TCP has to make sure all packets arrive in order, loading data via TCP/IP can take longer if some packets are missing.

**User Datagram Protocol (UDP)**
The User Datagram Protocol, or UDP, is another widely used transport protocol. It's faster than TCP, but it is also less reliable. UDP does not make sure all packets are delivered and in order, and it doesn't establish a connection before beginning or receiving transmissions.

**Hyper Text Transfer Protocol (HTTP)**
A Stateless Protocol (receiver must not retain session state from previous requests) for transmitting hypermedia documents, such as HTML. It was designed for communication between web browsers and web servers.