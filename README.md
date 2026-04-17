# PES2UG24CS298_ARP_Handling_in_SDN_networks_Nakul_Jayan

# SDN ARP Handling using Ryu

## Overview
This project demonstrates ARP handling in Software Defined Networking (SDN) using the Ryu controller and Mininet.

## Objectives
- Understand ARP in networking
- Implement SDN-based packet handling
- Reduce broadcast traffic using controller logic
- Enforce traffic control policies

## Tools Used
- Ryu Controller
- Mininet
- Open vSwitch
- Python

## Working
- The controller intercepts ARP requests
- Maintains an IP-to-MAC mapping table
- Responds intelligently instead of broadcasting
- Blocks traffic between specific hosts (h1 → h3)

## Results
- Successful communication between h1 and h2
- Blocked communication between h1 and h3
- Reduced unnecessary ARP flooding

## How to Run
1. Start controller:
   ryu-manager arp_controller.py

2. Start Mininet:
   sudo mn --topo single,3 --mac --switch ovsk,protocols=OpenFlow13 --controller remote

3. Test:
   h1 ping h2   # Works
   h1 ping h3   # Blocked

## Author
Nakul Jayan
