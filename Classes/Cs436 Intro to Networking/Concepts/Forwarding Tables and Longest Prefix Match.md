---
class: CS 436
unit: 5
scope: class
tags: [cs, concept]
---
Class: [Cs 436 Intro to Networking](../Cs%20436%20Intro%20to%20Networking.md)

A forwarding table lets a router pick an output port by matching the destination address against its entries and taking the **longest (most specific) matching prefix**, no matter what order the entries are listed in.

## Search for
- longest prefix match
- routing table
- default route 0.0.0.0/0
- CIDR aggregation

## Easy to mix up
Some homework and firewall rules use the first match instead. Real IP forwarding uses the longest match.

## Related
[Data Plane vs Control Plane](Data%20Plane%20vs%20Control%20Plane.md), [Subnetting](Subnetting.md)
