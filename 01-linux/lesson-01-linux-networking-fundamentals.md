# Lesson 07: Linux Networking Fundamentals

## 1. Learning Objectives

After completing this lesson, I should understand:

1. Computer networking fundamentals.
2. IPv4 and IPv6 addressing.
3. Private and public IP addresses.
4. Subnet masks and CIDR notation.
5. DNS and DNS record types.
6. TCP and UDP protocols.
7. TCP three-way handshake.
8. Network ports and common services.
9. Default gateways and routing.
10. Linux networking commands.
11. OSI and TCP/IP models.
12. Firewall fundamentals.
13. How networking supports SSL/TLS communication.
14. How to troubleshoot basic network connectivity.

---

# PART 1: NETWORKING FUNDAMENTALS

## 2. What Is Computer Networking?

Computer networking means connecting two or more devices so they can communicate and exchange information.

Examples:

- Laptop connecting to the internet.
- Browser connecting to a web server.
- Application connecting to a database.
- Application server communicating with an HSM.
- Client connecting to a website using HTTPS.

### How Does Network Communication Work?

When we open:

`https://www.example.com`

The general communication process is:

1. The browser identifies the requested domain.
2. DNS resolves the domain into an IP address.
3. The computer identifies the destination network and port.
4. A transport connection is established.
5. TLS establishes secure communication when HTTPS uses TLS.
6. HTTP requests and responses travel through the connection.

HTTP/3 uses QUIC over UDP, rather than TCP.

---

# PART 2: IP ADDRESSING

## 3. What Is an IP Address?

IP stands for Internet Protocol.

An IP address is a logical address assigned to a network interface. It helps identify network endpoints and route packets between networks.

Think of it as a postal address that helps network traffic reach its destination.

There are two main versions:

- IPv4
- IPv6

## 4. IPv4 Addressing

IPv4 uses a 32-bit address.

It is represented using four decimal numbers separated by dots.

Example:

`192.168.1.10`

Each number is called an octet.

Each octet contains 8 bits and has a range from 0 to 255.

Example:

| Octet | Value |
|---|---:|
| First | 192 |
| Second | 168 |
| Third | 1 |
| Fourth | 10 |

IPv4 provides 2^32 possible address values.

### Important IPv4 Addresses

| Address | Purpose |
|---|---|
| 127.0.0.1 | IPv4 loopback |
| 0.0.0.0 | Unspecified address; also used for listening on all IPv4 interfaces |
| 192.168.1.10 | Example private address |
| 8.8.8.8 | Google's public DNS resolver |

## 5. Private and Public IP Addresses

Private IP addresses are used inside private networks.

They are not directly routed across the public internet.

### Private IPv4 ranges

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

Public IP addresses are globally routable addresses allocated through the internet addressing system.

Example network:

- Laptop: 192.168.1.10
- Application server: 192.168.1.20
- Database server: 192.168.1.30

These devices may communicate within their private network, subject to routing and firewall rules.

## 6. IPv6 Addressing

IPv6 uses a 128-bit address.

Example:

`2001:db8:abcd:0012::1`

IPv6 provides a much larger address space than IPv4.

Important IPv6 addresses:

| Address | Purpose |
|---|---|
| ::1 | IPv6 loopback |
| :: | Unspecified address |
| 2001:db8::1 | Documentation example address |
| fe80::/10 | Link-local address range |

### IPv4 vs IPv6

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | 128 bits |
| Representation | Decimal | Hexadecimal |
| Example | 192.168.1.10 | 2001:db8::1 |
| Loopback | 127.0.0.1 | ::1 |
| Address capacity | Smaller | Extremely large |

---

# PART 3: SUBNETTING

## 7. What Is a Subnet Mask?

A subnet mask identifies which bits of an IPv4 address represent the network portion and which represent the host portion.

Example:

IP address: 192.168.1.10

Subnet mask: 255.255.255.0

CIDR: /24

The /24 indicates that the first 24 bits represent the network portion.

For this example:

- Network address: 192.168.1.0
- Example host address: 192.168.1.10
- Broadcast address: 192.168.1.255
- Conventional usable host range: 192.168.1.1–192.168.1.254

## 8. What Is CIDR?

CIDR stands for Classless Inter-Domain Routing.

CIDR represents an IP network using an address followed by a slash and prefix length.

Example:

`192.168.1.0/24`

The /24 means 24 network bits.

Another example:

`10.0.0.0/8`

The /8 means 8 network bits.

CIDR helps with:

- IP address allocation.
- Network segmentation.
- Routing.
- Efficient address management.

## 9. Why Is Subnetting Required?

Subnetting divides a larger network into smaller networks.

Benefits:

1. Better network organisation.
2. Efficient address allocation.
3. Network segmentation.
4. Easier administration.
5. Improved traffic control.
6. Security boundary design.

---

# PART 4: DNS

## 10. What Is DNS?

DNS stands for Domain Name System.

DNS translates domain names into information such as IP addresses.

Example:

`www.example.com`

DNS can return an IP address associated with this domain.

Without DNS, users would need to remember server IP addresses instead of domain names.

## 11. How DNS Resolution Works

When a user enters a domain name:

1. Browser checks its available DNS cache.
2. Operating system may check its DNS cache.
3. A DNS resolver receives the query.
4. If necessary, the resolver follows the DNS hierarchy.
5. The authoritative DNS server provides the requested record.
6. The resolver returns the answer.
7. The client can connect to the destination.

### Main DNS Components

- DNS client: Requests DNS information.
- Recursive resolver: Finds answers on behalf of clients.
- Root server: Directs queries toward the appropriate TLD.
- TLD server: Provides information about the domain's authoritative DNS servers.
- Authoritative DNS server: Holds the authoritative DNS zone records.

## 12. Important DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps a name to an IPv4 address |
| AAAA | Maps a name to an IPv6 address |
| CNAME | Creates a DNS alias |
| MX | Specifies mail servers |
| TXT | Stores text information |
| NS | Identifies authoritative name servers |
| SOA | Contains DNS zone authority information |
| PTR | Supports reverse DNS lookup |

### Example

A record:

`example.com → 192.0.2.10`

AAAA record:

`example.com → 2001:db8::10`

CNAME record:

`www.example.com → example.com`

## 13. What Is TTL?

TTL stands for Time to Live.

For DNS records, TTL indicates how long a resolver may cache a DNS response.

Example:

If a record has a TTL of 3600 seconds, it can generally be cached for one hour.

When a DNS record changes, resolvers may continue using cached information until it expires.

This is commonly called DNS propagation.

---

# PART 5: TCP AND UDP

## 14. What Is TCP?

TCP stands for Transmission Control Protocol.

It is a transport-layer protocol that provides reliable and ordered delivery of a byte stream between applications.

Important features:

- Connection establishment.
- Sequence numbers.
- Acknowledgements.
- Retransmission.
- Flow control.
- Congestion control.
- Ordered delivery.

TCP is commonly used by:

- HTTP/1.1.
- HTTP/2.
- SSH.
- Many database connections.

## 15. TCP Three-Way Handshake

TCP establishes a connection through three main steps.

### Step 1: SYN

The client sends a SYN segment to request a connection.

### Step 2: SYN-ACK

The server responds with SYN-ACK.

### Step 3: ACK

The client sends an ACK.

The TCP connection is established.

The TLS handshake can then take place for HTTPS over TCP.

## 16. What Is UDP?

UDP stands for User Datagram Protocol.

UDP is a transport-layer protocol that sends datagrams without TCP-style connection establishment or guaranteed delivery.

Features:

- Connectionless communication.
- Low protocol overhead.
- No built-in retransmission.
- No built-in ordered delivery.
- No TCP-style flow control.

Common uses:

- DNS queries.
- Real-time communication.
- Online gaming.
- QUIC transport.

## 17. TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Communication | Connection-oriented | Connectionless |
| Connection handshake | Yes | No TCP-style handshake |
| Reliable delivery | Supported | Not guaranteed |
| Ordering | Supported | Not guaranteed |
| Retransmission | Supported | Not built in |
| Overhead | Generally higher | Generally lower |
| Example | HTTP/2 over TCP | DNS queries, QUIC |

Important: QUIC uses UDP and provides reliability and other transport features at the QUIC layer.

---

# PART 6: NETWORK PORTS

## 18. What Is a Network Port?

A network port identifies a communication endpoint for an application or service on a host.

An IP address identifies the destination network interface or host, while a port helps identify the application endpoint.

Example:

`192.168.1.20:443`

- IP address: 192.168.1.20
- Port: 443

Port numbers are 16-bit values, ranging from 0 to 65535.

### Port Categories

- Well-known ports: 0–1023.
- Registered ports: 1024–49151.
- Dynamic/private ports: 49152–65535.

## 19. Important Network Ports

| Port | Service | Purpose |
|---:|---|---|
| 20/21 | FTP | File transfer |
| 22 | SSH | Secure remote access |
| 25 | SMTP | Email transfer |
| 53 | DNS | Domain name resolution |
| 80 | HTTP | Web traffic |
| 110 | POP3 | Email retrieval |
| 143 | IMAP | Email retrieval |
| 443 | HTTPS | Secure web traffic |
| 445 | SMB | File sharing |
| 3306 | MySQL | Database |
| 3389 | RDP | Remote desktop |
| 5432 | PostgreSQL | Database |

## 20. Why Is Port 443 Important?

HTTPS commonly uses TCP port 443.

When a browser accesses:

`https://example.com`

It normally connects to the server's port 443 unless another port is explicitly specified.

If port 443 is blocked by a firewall or the server is not listening on it, HTTPS connectivity may fail.

A valid SSL certificate cannot solve a network connectivity problem.

---

# PART 7: GATEWAY AND ROUTING

## 21. What Is a Default Gateway?

A default gateway is the next-hop device used when a computer needs to send traffic to a destination outside its directly connected network.

Example:

Laptop: 192.168.1.10

Network: 192.168.1.0/24

Gateway: 192.168.1.1

If the laptop wants to communicate with an external IP address, it normally forwards the packet to its default gateway, assuming a suitable route exists.

## 22. What Is Routing?

Routing is the process of selecting a path for IP packets to reach their destinations.

Routers use routing tables to make forwarding decisions.

A routing table can contain:

- Destination network.
- Next-hop address.
- Output interface.
- Route metric.

Linux routing command:

`ip route`

Example:

`default via 192.168.1.1 dev eth0`

Meaning:

- default: Default route.
- via: Next-hop gateway.
- dev: Network interface.

---

# PART 8: NETWORKING MODELS

## 23. OSI Model

OSI stands for Open Systems Interconnection.

It is a conceptual networking model with seven layers.

| Layer | Name | Responsibility |
|---:|---|---|
| 7 | Application | Application network services |
| 6 | Presentation | Data representation and encryption concepts |
| 5 | Session | Session management |
| 4 | Transport | End-to-end transport |
| 3 | Network | IP addressing and routing |
| 2 | Data Link | Local network delivery |
| 1 | Physical | Transmission of bits |

Examples:

- Layer 1: Cables and radio.
- Layer 2: Ethernet and MAC addressing.
- Layer 3: IP.
- Layer 4: TCP and UDP.
- Layer 7: HTTP and DNS.

TLS is commonly mapped around the upper layers in simplified OSI teaching diagrams, but it does not fit neatly into one OSI layer.

## 24. TCP/IP Model

The TCP/IP model describes practical internet communication using four layers.

| Layer | Examples |
|---|---|
| Application | HTTP, HTTPS, DNS, SSH |
| Transport | TCP, UDP |
| Internet | IPv4, IPv6, ICMP |
| Network Access | Ethernet, Wi-Fi |

The OSI model is useful for conceptual learning and troubleshooting. TCP/IP describes the protocol architecture used in real networks.

---

# PART 9: FIREWALL

## 25. What Is a Firewall?

A firewall controls network traffic using security rules.

Rules can consider:

- Source IP.
- Destination IP.
- Protocol.
- Port number.
- Connection state.

Example:

A web server may allow:

- TCP 80 for HTTP.
- TCP 443 for HTTPS.
- TCP 22 from authorised administration networks.

## 26. UFW

UFW stands for Uncomplicated Firewall.

It is a firewall management tool available on Ubuntu.

Check firewall status:

`sudo ufw status`

Detailed status:

`sudo ufw status verbose`

Example rules:

`sudo ufw allow 443/tcp`

`sudo ufw allow 80/tcp`

Do not change firewall rules on production systems without authorisation.

---

# PART 10: LINUX NETWORKING COMMANDS

## 27. Important Commands

| Command | Purpose |
|---|---|
| hostname | Displays hostname |
| hostname -I | Displays assigned IP addresses |
| ip addr | Displays IP addresses |
| ip link | Displays interfaces |
| ip route | Displays routing table |
| ping | Tests ICMP reachability |
| curl | Makes HTTP/HTTPS requests |
| wget | Downloads resources |
| ss -tuln | Displays listening TCP/UDP sockets |
| dig | DNS lookup |
| nslookup | DNS lookup |
| traceroute | Traces network path |

### Check hostname

`hostname`

### Check IP addresses

`ip addr`

### Check network interfaces

`ip link`

### Check routing table

`ip route`

### Test connectivity

`ping -c 4 8.8.8.8`

The -c option specifies the number of packets.

Ping uses ICMP Echo Request and Echo Reply messages.

A failed ping does not always mean the destination is down. ICMP may be blocked.

### Test DNS

`getent hosts example.com`

### DNS lookup

`nslookup example.com`

### Test HTTPS

`curl -I https://example.com`

The -I option requests response headers.

### Display listening sockets

`ss -tuln`

Options:

- -t: TCP.
- -u: UDP.
- -l: Listening.
- -n: Numeric addresses and ports.

Display process information too:

`sudo ss -tulpn`

---

# PART 11: NETWORKING AND SSL/TLS

## 28. How HTTPS Communication Works

When a browser connects to an HTTPS website over TCP:

1. DNS resolves the domain.
2. Client identifies the destination IP.
3. Client connects to the server on TCP port 443.
4. TCP three-way handshake completes.
5. TLS handshake begins.
6. Server presents its certificate.
7. Client validates the certificate chain and server identity.
8. TLS establishes protected communication.
9. HTTP requests and responses are exchanged securely.

HTTP/3 uses QUIC over UDP instead of TCP.

## 29. Common HTTPS Problems

| Problem | Possible cause |
|---|---|
| Domain not resolving | DNS issue |
| Connection refused | No listener or active rejection |
| Connection timeout | Firewall or routing issue |
| HTTPS inaccessible | Port 443 blocked or service unavailable |
| Certificate name mismatch | Incorrect certificate identity |
| Certificate expired | Expired certificate |
| TLS handshake failure | TLS configuration or certificate compatibility problem |

Important: Not every HTTPS problem is an SSL certificate problem.

---

# PART 12: PRACTICAL LAB

## 30. Lab Environment

Operating system: Ubuntu 24.04 on WSL2.

Working directory:

`~/cybersecurity-training/networking`

## 31. Practical Commands

### Lab 1: Check hostname

`hostname`

Purpose: Displays the system hostname.

### Lab 2: Check IP addresses

`ip addr`

Purpose: Displays network interfaces and IP addresses.

### Lab 3: Check network interfaces

`ip link`

Purpose: Displays interface details and link state.

### Lab 4: Check routing

`ip route`

Purpose: Displays routing information and default gateway, if configured.

### Lab 5: Test connectivity

`ping -c 4 8.8.8.8`

Purpose: Tests ICMP reachability.

### Lab 6: Test DNS

`getent hosts example.com`

Purpose: Tests hostname resolution using the system's configured name-resolution mechanisms.

### Lab 7: DNS lookup

`nslookup example.com`

Purpose: Queries DNS.

If unavailable:

`sudo apt install dnsutils -y`

### Lab 8: Test HTTPS

`curl -I https://example.com`

Purpose: Tests HTTPS communication and displays response headers.

### Lab 9: Check listening ports

`ss -tuln`

Purpose: Displays listening TCP and UDP sockets.

---

# PART 13: KNOWLEDGE-CHECK QUESTIONS AND ANSWERS

## Q1. What is an IP address?

An IP address is a logical address assigned to a network interface. It helps identify network endpoints and allows packets to be routed between networks.

Example: 192.168.1.10.

## Q2. What is the difference between IPv4 and IPv6?

IPv4 uses 32-bit addresses, whereas IPv6 uses 128-bit addresses.

IPv4 example: 192.168.1.10.

IPv6 example: 2001:db8::1.

IPv6 provides a significantly larger address space.

## Q3. What is a private IP address?

A private IP address is used inside private networks and is not directly routable across the public internet.

Private IPv4 ranges:

- 10.0.0.0/8
- 172.16.0.0/12
- 192.168.0.0/16

## Q4. What is a subnet mask?

A subnet mask identifies the network portion and host portion of an IPv4 address.

Example:

IP: 192.168.1.10.

Mask: 255.255.255.0.

CIDR: /24.

The network address is 192.168.1.0.

## Q5. What is DNS?

DNS stands for Domain Name System.

It translates domain names into DNS records such as IPv4 and IPv6 addresses.

Example:

example.com can resolve to an IP address.

## Q6. What is the difference between A and AAAA records?

An A record maps a domain name to an IPv4 address.

An AAAA record maps a domain name to an IPv6 address.

## Q7. Explain the TCP three-way handshake.

TCP establishes a connection using three steps:

1. SYN: Client requests a connection.
2. SYN-ACK: Server acknowledges and responds.
3. ACK: Client acknowledges the response.

The TCP connection is then established.

## Q8. What is the difference between TCP and UDP?

TCP provides a reliable, ordered byte stream with connection establishment, acknowledgements and retransmission.

UDP sends datagrams without TCP-style connection establishment or guaranteed delivery.

TCP is commonly used for HTTP/2, while UDP is used for DNS queries and as the underlying transport for QUIC.

## Q9. Why is port 443 important?

Port 443 is the standard port commonly used for HTTPS.

It allows clients to connect to web servers using TLS-protected HTTP.

## Q10. What is a default gateway?

A default gateway is the next-hop device used to forward traffic when a destination is outside the directly connected network.

It is commonly a router.

## Q11. What is routing?

Routing is the process of selecting a path for network packets to reach their destinations.

Routers use routing tables to make forwarding decisions.

## Q12. What does ss -tuln show?

It displays listening TCP and UDP sockets using numeric addresses and port numbers.

Options:

- t: TCP.
- u: UDP.
- l: Listening.
- n: Numeric.

## Q13. What is the difference between OSI and TCP/IP models?

OSI is a conceptual seven-layer networking model.

TCP/IP is a four-layer model describing the practical protocol architecture used by the internet.

OSI helps explain networking concepts and troubleshoot by layer. TCP/IP describes the protocols used in real communication.

## Q14. Why can an HTTPS website fail even when its certificate is valid?

A valid certificate does not guarantee that the website is reachable.

Possible reasons:

- DNS resolution failure.
- Port 443 blocked.
- Firewall restrictions.
- Incorrect routing.
- Web server stopped.
- Incorrect server configuration.
- TLS version or cipher incompatibility.
- Application failure.

An engineer should investigate networking, service status, TLS configuration and application logs rather than assuming the certificate is responsible.

---

# PART 14: ADDITIONAL INTERVIEW QUESTIONS

## Q15. What is the difference between a public and private IP address?

Private IP addresses are used inside private networks. Public IP addresses are globally routable across the internet.

## Q16. What is a DNS TTL?

TTL specifies how long a DNS record can be cached by a resolver.

## Q17. What is the difference between a router and a switch?

A switch commonly forwards Ethernet frames within a local network using MAC addresses.

A router forwards IP packets between networks using routing information.

## Q18. What is localhost?

Localhost refers to the current computer.

IPv4 loopback: 127.0.0.1.

IPv6 loopback: ::1.

## Q19. What is NAT?

NAT stands for Network Address Translation.

It translates IP addresses, and sometimes ports, as traffic passes through a network device.

A common use is allowing multiple private IPv4 devices to access the internet through a public IPv4 address.

## Q20. What is the difference between connection refused and connection timeout?

Connection refused generally means a connection attempt was actively rejected, often because no service is listening or a device rejected it.

Connection timeout means the expected response did not arrive within the allowed time. A firewall, routing issue or unreachable host may be responsible.

---

# PART 15: LESSON SUMMARY

In this lesson, I learned:

- Computer networking fundamentals.
- IPv4 and IPv6.
- Private and public IP addresses.
- Subnet masks and CIDR.
- DNS and DNS record types.
- DNS TTL and caching.
- TCP and UDP.
- TCP three-way handshake.
- Network ports.
- Default gateway and routing.
- OSI and TCP/IP models.
- Firewall fundamentals.
- Linux networking commands.
- HTTPS communication.
- Network troubleshooting.

## Next Lesson

Lesson 08: Advanced Networking and DNS Troubleshooting.

Topics:

1. Subnetting calculations.
2. CIDR calculations.
3. ARP.
4. NAT.
5. DNS troubleshooting.
6. TCP connection testing.
7. Traceroute.
8. Packet analysis using Wireshark.
9. Troubleshooting network connectivity.
10. Practical SSL connectivity investigation.
