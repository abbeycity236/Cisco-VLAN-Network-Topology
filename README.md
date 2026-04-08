# VLAN Network Topology

This project demonstrates a basic VLAN setup in Cisco Packet Tracer using two PCs, two servers, two switches, and a router.

## Topology
- PC1 connected to Switch1
- Server1 also connected to Switch1
- Switch1 connected to Router R1
- Router R1 connected to Switch2
- Switch2 connected to PC2 and Server2

## VLAN Configuration
- VLAN 10 for PCs
- VLAN 20 for Servers
- Switch ports assigned to the correct VLANs
- Trunk links configured between switches and the router
- Router sub-interfaces created for each VLAN:
  - VLAN 10 → 192.168.10.1/24
  - VLAN 20 → 192.168.20.1/24

## IP Addressing
- PC1: 192.168.10.2/24, Gateway 192.168.10.1
- PC2: 192.168.10.3/24, Gateway 192.168.10.1
- Server1: 192.168.20.2/24, Gateway 192.168.20.1
- Server2: 192.168.20.3/24, Gateway 192.168.20.1

## Testing
- Ping from PCs to their gateway
- Ping from servers to their gateway
- Cross-VLAN ping between PCs and servers through the router

## Purpose
This setup shows how VLANs separate traffic and how a router-on-a-stick allows communication between different VLANs in a simple network.
