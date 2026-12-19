---
class: CS 436
unit: 2
scope: class
tags: [cs, concept]
---
Class: [Cs 436 Intro to Networking](../Cs%20436%20Intro%20to%20Networking.md)

Custom binary protocol design is defining your own application-layer message format and exchanging it directly over sockets instead of relying on an existing standard protocol.

## Search for
- Python socket programming
- network byte order
- struct pack unpack
- message framing

## Easy to mix up
TCP is a stream of bytes with no message boundaries, so your protocol has to mark where each message ends.

## Related
[TCP](TCP.md), [UDP](UDP.md), [Multiplexing and Ports](Multiplexing%20and%20Ports.md)
