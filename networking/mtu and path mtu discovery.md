Understanding MTU, MSS and Path MTU Discovery (PMTUD)

Networking Engineering Notes | Network Troubleshooting | Layer 3

A technical investigation into packet-size limitations, fragmentation, Path MTU Discovery failures, and why apparently functional networks can experience selective connectivity problems.

1. Introduction

One of the more confusing networking problems is a connection that appears to work but fails under specific conditions.

A device may successfully connect to a network, resolve domain names, establish TCP connections, and access certain services. However, other applications may experience connection timeouts, incomplete page loading, interrupted transfers, or unreliable VPN connectivity.

These symptoms can occur when packets exceed the maximum size supported by one of the links along the communication path.

Understanding this behavior requires examining three related concepts:

* Maximum Transmission Unit (MTU)
* Maximum Segment Size (MSS)
* Path MTU Discovery (PMTUD)

These concepts are closely related, but they describe different aspects of packet transmission.

2. What is MTU?

The Maximum Transmission Unit (MTU) is the maximum size of a network-layer packet that can be transmitted over a particular network link without requiring fragmentation at that layer.

For a standard Ethernet interface, the commonly used IP MTU is 1500 bytes.

This means an IP packet can contain up to 1500 bytes, including the IP header and its payload.

For example, with a standard IPv4 header of 20 bytes:

* Total IP packet size: 1500 bytes
* IPv4 header: 20 bytes
* Remaining IP payload: 1480 bytes

The MTU is a property of a link or interface, not necessarily the entire end-to-end network path.

Different network technologies may impose different limits.

Examples include:

* Ethernet
* PPPoE connections
* VPN tunnels
* Cellular networks
* Encapsulated network connections

The important distinction is that a packet acceptable on one network segment may be too large for another.

3. Understanding MSS

The Maximum Segment Size (MSS) is the maximum amount of TCP application data that a device is prepared to receive in a single TCP segment, excluding the TCP and IP headers.

MSS is negotiated during the TCP three-way handshake through the MSS option in SYN packets.

For a typical Ethernet connection using IPv4 without additional IP options:

MTU = 1500 bytes

IPv4 header = 20 bytes

TCP header = 20 bytes

Therefore:

MSS = 1500 - 20 - 20

MSS = 1460 bytes

For IPv6, assuming the basic 40-byte IPv6 header and a 20-byte TCP header:

MSS = 1500 - 40 - 20

MSS = 1440 bytes

These are common baseline values, not universal values. Additional headers and encapsulation can reduce the usable payload.

Why does MSS matter?

TCP uses MSS information to help determine how much application data to place in each segment.

A suitable MSS reduces the likelihood that TCP packets will exceed the underlying IP packet-size limits.

However, MSS negotiation does not independently discover the smallest MTU across the entire network path.

That is where Path MTU Discovery becomes important.

4. What is Path MTU Discovery?

Path MTU Discovery (PMTUD) is a mechanism used to determine the maximum packet size that can travel from a source to a destination without requiring fragmentation along the path.

A network connection may cross several routers and links, each with different MTU limits.

The Path MTU is effectively constrained by the smallest MTU along that route.

Consider this simplified example:

Network segment	MTU
Source network	1500 bytes
Intermediate network	1500 bytes
Tunnel interface	1400 bytes
Destination network	1500 bytes

The effective Path MTU cannot exceed 1400 bytes.

A source transmitting packets larger than that limit needs a mechanism to discover and accommodate the restriction.

How PMTUD works in IPv4

Traditional IPv4 PMTUD relies on the Don’t Fragment (DF) flag.

When a router receives a packet that is too large for its outgoing interface and the packet cannot be fragmented because DF is set, the router should discard the packet and send an ICMP Destination Unreachable message indicating that fragmentation is needed.

The source can then reduce its packet size and retry.

How PMTUD works in IPv6

IPv6 routers do not fragment packets in transit.

If a packet exceeds the outgoing link’s MTU, the router discards it and sends an ICMPv6 Packet Too Big message.

The source uses this information to reduce the packet size.

This distinction matters when troubleshooting IPv4 and IPv6 connectivity.

5. The MTU Black Hole Problem

An MTU black hole occurs when oversized packets are silently discarded because the mechanism intended to communicate the packet-size restriction is not functioning correctly.

Consider the following scenario:

1. A client establishes a TCP connection to a remote server.
2. The connection handshake succeeds.
3. Small packets travel successfully.
4. The server begins transmitting larger packets.
5. An intermediate router cannot forward a packet because it exceeds the outgoing interface MTU.
6. The router attempts to send an ICMP error message.
7. A firewall or network device blocks that ICMP message.
8. The sender never learns that it needs to reduce the packet size.

The result can be a connection that appears established but stops making progress.

This is particularly confusing because basic connectivity tests may still succeed.

Common symptoms

* Some websites load while others time out.
* Websites load partially, especially when larger responses are involved.
* VPN connections establish but applications behave unreliably.
* Large downloads fail while small downloads succeed.
* Certain secure connections stall during data transfer.
* Network performance varies depending on the destination or traffic path.

These symptoms are not proof of an MTU problem. DNS failures, routing issues, packet loss, firewall policies, and application problems can produce similar behavior.

6. Why VPNs and Tunnels Make MTU Problems More Likely

Tunneling technologies add extra headers to packets.

For example, a VPN may encapsulate an original IP packet inside another packet.

This increases the total packet size.

If the original packet already approaches the physical network’s MTU, adding tunnel overhead may cause it to exceed the available limit.

Conceptually:

Original packet: 1500 bytes

Tunnel overhead: 60 bytes

Encapsulated packet: 1560 bytes

If the underlying path supports only 1500 bytes, the encapsulated packet cannot be forwarded unchanged.

Actual tunnel overhead depends on the protocol, encryption mode, and configuration.

This is why VPN interfaces often use a smaller MTU or an adjusted TCP MSS.

7. Diagnosing MTU Problems

Network engineers should avoid changing MTU settings immediately.

First, collect evidence.

A. Inspect the interface MTU

On Windows PowerShell:

netsh interface ipv4 show subinterfaces

This displays the configured IPv4 MTU for available interfaces.

On Linux:

ip link show

Look for the mtu value associated with the relevant interface.

B. Test packet sizes on Windows

Windows provides the ping command with a Don’t Fragment option.

For IPv4:

ping -4 -f -l 1472 1.1.1.1

The -l argument specifies the ICMP data size.

With a basic IPv4 header of 20 bytes and an ICMP header of 8 bytes:

1472 + 20 + 8 = 1500 bytes.

If the packet cannot be delivered at this size, smaller values can be tested.

For example:

ping -4 -f -l 1400 1.1.1.1

Important: A failed ping does not automatically prove an MTU problem. The destination or an intermediate firewall may block ICMP echo requests.

C. Test using Linux

Linux provides additional control over packet-size testing:

ping -M do -s 1472 1.1.1.1

The -M do option requests that the packet not be fragmented.

Test progressively smaller sizes if necessary.

D. Inspect the actual traffic

For deeper investigation, Wireshark can help identify:

* TCP retransmissions
* ICMP fragmentation-needed messages
* ICMPv6 Packet Too Big messages
* Repeated retransmission patterns
* Differences between small and large packet transfers

A packet capture is especially valuable because it can help distinguish an actual packet-size problem from a general connectivity failure.

8. Corrective Actions

The correct solution depends on where the packet-size restriction occurs.

Potential approaches include:

1. Correct the interface MTU

Configure the interface with an MTU compatible with the network path and encapsulation being used.

Do not arbitrarily reduce the MTU without understanding the impact.

2. Adjust TCP MSS

MSS clamping can be used on appropriate routers or tunnel gateways to prevent TCP endpoints from negotiating a segment size that is too large for the tunnel path.

It is particularly useful in some VPN and PPPoE environments.

3. Allow necessary ICMP messages

Firewalls should permit the ICMP messages required for Path MTU Discovery.

For IPv4, this includes the relevant Destination Unreachable fragmentation-needed message.

For IPv6, ICMPv6 Packet Too Big messages are essential.

Blocking all ICMP traffic is not a sound general security strategy.

4. Investigate tunnel overhead

VPN and encapsulation configurations should account for the additional headers introduced by tunneling.

The MTU should be chosen based on the actual underlying path and protocol overhead.

9. Security and Operational Considerations

MTU troubleshooting also has security implications.

Incorrect firewall rules can interfere with network functions that depend on ICMP error reporting.

At the same time, network administrators should not assume every ICMP packet is trustworthy.

ICMP messages should be handled using appropriate filtering, validation, and network-security policies.

Operationally, a poorly configured MTU can cause intermittent failures that are difficult to reproduce and may be mistaken for application-layer problems.

This makes packet-size behavior an important part of network diagnostics.

10. Key Takeaways

* MTU defines the maximum network-layer packet size supported by a link.
* MSS defines the maximum TCP data size in a segment.
* Path MTU Discovery helps endpoints determine the maximum packet size supported across a network path.
* VPN encapsulation can reduce the usable packet size.
* Blocking essential ICMP error messages can cause MTU black holes.
* A successful connection handshake does not guarantee that larger data transfers will work.
* Packet captures and controlled packet-size tests provide stronger evidence than changing settings blindly.

References

* RFC 1191 — Path MTU Discovery: https://www.rfc-editor.org/rfc/rfc1191
* RFC 8201 — Path MTU Discovery for IPv6: https://www.rfc-editor.org/rfc/rfc8201
* RFC 9293 — Transmission Control Protocol (TCP): https://www.rfc-editor.org/rfc/rfc9293
* RFC 6691 — TCP Options and Maximum Segment Size: https://www.rfc-editor.org/rfc/rfc6691
* Wireshark Documentation: https://www.wireshark.org/docs/

⸻

Author: Yohannes N.
Category: Computer Networking
Level: Intermediate
Document type: Technical Research and Troubleshooting Notes

The purpose of these notes is to understand real networking behavior, investigate problems systematically, and document practical engineering knowledge.
