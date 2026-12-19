---
class: CS 436
unit: 4
scope: class
tags: [cs, concept]
---
Class: [Cs 436 Intro to Networking](../Cs%20436%20Intro%20to%20Networking.md)

IP fragmentation splits a datagram that's larger than a link's MTU into smaller fragments, each carrying its own offset and a flag marking whether more fragments follow.

## Search for
- IP fragmentation offset
- MTU
- don't fragment flag
- path MTU discovery

## Easy to mix up
Offsets are counted in units of 8 bytes. IPv6 routers do not fragment packets.

## Related
[IP Header Fields](IP%20Header%20Fields.md), [ICMP](ICMP.md)
