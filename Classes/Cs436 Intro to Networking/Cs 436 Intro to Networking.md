---
class: CS 436
title: Intro to Networking
status: completed
tags: [class, cs]
---

# Cs 436 Intro to Networking

## My take
The hardest part is how much information there is. My goal is a career in cyber and network security, so I'd already done a lot of TryHackMe and Hack The Box, and most of it wasn't new to me. If you're starting fresh, expect a lot more work.

I'd definitely recommend starting the YouTube videos early. Do as much as you can, take notes, and learn what [Wireshark](Concepts/Packet%20Capture%20with%20Wireshark.md) is. I had a lot of fun with those labs, but again, this is my focus.

## Who I watched
- [Jim Kurose](https://youtu.be/74sEFYBBRAY): he co-wrote the textbook. This is the first video, so start here. I watched these doing cardio at the gym, which is a great way to at least get familiar.

## Where I practiced
- [TryHackMe](https://tryhackme.com): start with this one for sure.
- [Hack The Box](https://www.hackthebox.com): go here next.

## Description
Covers networking fundamentals: data communication, the OSI and TCP/IP models, the Internet, local to wide area networks, network security and basic web applications.

## How to use this guide
This is a map, not a textbook. Each note says what a topic is, **what to search for**, and what people often mix up.

1. Work through the units in order.
2. Read the short note, then search the listed terms.
3. Move on when you can explain the topic in your own words.

Each topic is marked:
- **Class:** from one student's own class notes
- **CSUSM:** named in the CSUSM course description or syllabus, or closely tied to it or to public material from past CSUSM classes
- **Extra:** commonly taught in this subject, but your class may skip it

> [!NOTE]
> **Not official course material**
>
> Professors cover different things, so follow your own syllabus.

## Topics
### 1. Big picture
*How networks are organized.*

- [OSI and TCP-IP Models](Concepts/OSI%20and%20TCP-IP%20Models.md) (CSUSM)
- [LAN, MAN and WAN](Concepts/LAN%2C%20MAN%20and%20WAN.md) (CSUSM)
- [Packet and Circuit Switching](Concepts/Packet%20and%20Circuit%20Switching.md) (Extra)
- [Network Performance](Concepts/Network%20Performance.md) (CSUSM)
- [Packet Capture with Wireshark](Concepts/Packet%20Capture%20with%20Wireshark.md) (Class)

### 2. Application layer
*What programs use.*

- [Client-Server and Peer-to-Peer](Concepts/Client-Server%20and%20Peer-to-Peer.md) (Extra)
- [HTTP](Concepts/HTTP.md) (CSUSM)
- [DNS](Concepts/DNS.md) (CSUSM)
- [Email Protocols](Concepts/Email%20Protocols.md) (Extra)
- [Web Applications and CGI](Concepts/Web%20Applications%20and%20CGI.md) (CSUSM)
- [Custom Binary Protocol Design (Socket Programming)](Concepts/Custom%20Binary%20Protocol%20Design%20%28Socket%20Programming%29.md) (Class)

### 3. Transport layer
*Getting data between programs.*

- [Multiplexing and Ports](Concepts/Multiplexing%20and%20Ports.md) (Extra)
- [TCP](Concepts/TCP.md) (Class)
- [UDP](Concepts/UDP.md) (Class)
- [TCP Three-Way Handshake](Concepts/TCP%20Three-Way%20Handshake.md) (Class)
- [TCP and UDP Headers](Concepts/TCP%20and%20UDP%20Headers.md) (CSUSM)
- [Reliable Data Transfer](Concepts/Reliable%20Data%20Transfer.md) (CSUSM)
- [TCP Flow Control](Concepts/TCP%20Flow%20Control.md) (CSUSM)
- [TCP Congestion Control](Concepts/TCP%20Congestion%20Control.md) (CSUSM)

### 4. Network layer
*Getting packets across networks.*

- [IP Header Fields](Concepts/IP%20Header%20Fields.md) (Class)
- [Subnetting](Concepts/Subnetting.md) (Class)
- [IP Fragmentation](Concepts/IP%20Fragmentation.md) (Class)
- [ICMP](Concepts/ICMP.md) (Class)
- [DHCP](Concepts/DHCP.md) (Class)
- [NAT](Concepts/NAT.md) (Class)
- [IPv6](Concepts/IPv6.md) (Extra)
- [IPv6 over IPv4 Tunneling](Concepts/IPv6%20over%20IPv4%20Tunneling.md) (Class)

### 5. Routing
*Choosing the path.*

- [Data Plane vs Control Plane](Concepts/Data%20Plane%20vs%20Control%20Plane.md) (Class)
- [Forwarding Tables and Longest Prefix Match](Concepts/Forwarding%20Tables%20and%20Longest%20Prefix%20Match.md) (Class)
- [Dijkstra Least-Cost Path](Concepts/Dijkstra%20Least-Cost%20Path.md) (Class)
- [Distance Vector Routing](Concepts/Distance%20Vector%20Routing.md) (Extra)
- [OSPF and BGP](Concepts/OSPF%20and%20BGP.md) (Extra)
- [Software-Defined Networking](../Cs446%20Cloud%20Computing/Concepts/Software-Defined%20Networking.md) (in CS 446)

### 6. Link layer
*Crossing one hop.*

- [Ethernet Frame](Concepts/Ethernet%20Frame.md) (Class)
- [ARP](Concepts/ARP.md) (Class)
- [Ethernet Switch Self-Learning](Concepts/Ethernet%20Switch%20Self-Learning.md) (Class)
- [Multiple Access Protocols](Concepts/Multiple%20Access%20Protocols.md) (CSUSM)
- [Error Detection](Concepts/Error%20Detection.md) (Extra)
- [VLANs](Concepts/VLANs.md) (Extra)
- [Wireless Networks](Concepts/Wireless%20Networks.md) (Extra)

### 7. Security
*Protecting the network.*

- [Network Security Definitions](Concepts/Network%20Security%20Definitions.md) (Class)
- [TLS and Encryption](Concepts/TLS%20and%20Encryption.md) (Extra)
- [Firewalls and VPNs](Concepts/Firewalls%20and%20VPNs.md) (Extra)

## Key takeaways
- Watch for EtherType vs MAC address confusion when reading Wireshark frame details.
- Real IP forwarding picks the longest matching prefix, whatever the order. Some assignments list entries so the first match wins, so read the instructions.
- Watch out for Python variable-shadowing-function bugs in socket programming assignments.
- Scapy and raw-socket code needs sudo to run.
- The OS kernel can send an RST and kill a manually-built TCP connection if you're not careful.
- Missing colons and bad indentation are the most common SyntaxErrors in socket code.

## Sources for the topic list
- [CSUSM catalog: CS 436](https://catalog.csusm.edu/preview_course_nopop.php?catoid=1&coid=468)
