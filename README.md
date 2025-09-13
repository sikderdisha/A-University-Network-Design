University Network Design (CSE350 Mini Project)
📌 Overview

This project presents the design and implementation of a complete university network model using Cisco Packet Tracer. The network interconnects four campuses with routers, switches, servers, and hosts. The goal is to build a scalable, efficient, and secure network that supports web hosting, DHCP, DNS, and dynamic routing (EIGRP).

The network ensures:

End-to-end connectivity across campuses

Automated IP allocation via DHCP

Domain resolution using DNS servers at each campus

A central web server accessible to all users

Logical subnetting using a private Class A address scheme

🚀 Features

Four Campus LANs interconnected via serial links

Dynamic Routing with EIGRP

Subnetting of Class A address space for logical addressing

Central Web Server hosting the university website (www.sub.edu.bd)

Distributed DNS Servers in each campus

Campus-level DHCP Servers for automated IP allocation

Successful Ping Tests between different campus devices

🖥️ Tools & Technologies

Cisco Packet Tracer

Subnetting (Class A)

EIGRP (Enhanced Interior Gateway Routing Protocol)

DHCP, DNS, and Web Server configurations

⚙️ Network Design

Routers: 4 (one for each campus)

Switches: Cisco 2960-24TT

Servers: Web, DNS, DHCP

Connections: Serial links between routers + FastEthernet for LANs

Each router was configured with IP addresses, serial connections, and routing protocols to ensure proper communication.

Experimental Results

Website (www.sub.edu.bd) successfully accessible from all campuses

Ping tests between hosts on different LANs verified end-to-end connectivity
