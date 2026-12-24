# Multi-Department-Software-Development-Company-Network
A secure multi-department enterprise network designed and implemented using Cisco Packet Tracer

# Enterprise Network Design for a Multi-Department Software Development Company

## Project Overview

This project presents the design and implementation of a secure,
structured, and scalable enterprise network for a multi-department
software development company using **Cisco Packet Tracer**.

The network connects different departments through dedicated VLANs while
implementing controlled communication, network segmentation, centralized
network services, and secure access to critical resources.

A key security requirement is implemented: **Development users can
access the Testing Server but are restricted from accessing the
Production Database network.**

## Project Objectives

-   Design a structured enterprise network for multiple departments.
-   Implement VLAN-based network segmentation.
-   Enable controlled inter-VLAN communication.
-   Configure centralized DHCP, DNS, and HTTP services.
-   Implement static and dynamic routing.
-   Configure route redistribution between routing methods.
-   Apply extended ACLs for traffic filtering and access control.
-   Implement NAT, PAT, and Static NAT.
-   Provide controlled access to testing and production resources.

## Network Departments and VLANs

  VLAN ID   Department / Network       Subnet
  --------- -------------------------- -----------------
  10        Development                192.168.10.0/24
  20        Testing                    192.168.20.0/24
  30        DevOps                     192.168.30.0/24
  40        HR                         192.168.40.0/24
  50        Management                 192.168.50.0/24
  60        Testing Servers            192.168.60.0/24
  70        Production                 192.168.70.0/24
  80        Public Application / DMZ   192.168.80.0/24

## Key Features

### 1. VLAN Implementation

Separate VLANs are configured for departments and dedicated server
networks to improve network organization and segmentation.

### 2. Inter-VLAN Routing

Router-on-a-Stick configuration enables communication between VLANs
through router subinterfaces.

### 3. DHCP Configuration

Centralized DHCP services automatically assign IP addresses and other
network settings to client devices.

### 4. DNS Configuration

DNS resolves the domain name `www.company.com` to the internal
application server address.

### 5. HTTP Web Server

An HTTP service hosts the company's application website, providing
access through the configured domain name.

### 6. Static and Dynamic Routing

-   Static routing is configured for the Production network.
-   OSPF is used for dynamic routing across the office network.
-   Route redistribution allows the dynamically routed network to learn
    the Production network route.

### 7. Extended Access Control Lists (ACLs)

Extended ACLs enforce network access policies, including: - Development
users can access the Testing Server. - Development users are blocked
from the Production network. - Testing and DevOps users are restricted
from Production resources. - HR access to Development and Production
networks is restricted.

### 8. NAT, PAT, and Static NAT

-   PAT allows multiple internal devices to share a public IP address.
-   Static NAT maps the application server's private IP to a public IP
    address.
-   An external client is used to simulate access from an outside
    network.

## Technologies and Tools

-   Cisco Packet Tracer
-   Cisco Routers and Switches
-   VLANs and Trunking
-   Router-on-a-Stick
-   DHCP, DNS, and HTTP
-   OSPF Dynamic Routing
-   Static Routing
-   Route Redistribution
-   Extended ACLs
-   NAT, PAT, and Static NAT
-   IPv4 Addressing and Subnetting

## Network Services

  Service                      Configuration
  ---------------------------- -----------------
  DHCP / DNS / HTTP Server     192.168.80.10
  Testing Server               192.168.60.10
  Production Database Server   192.168.70.10
  Application Domain           www.company.com
  Public NAT Address           203.0.113.2

## Project Validation and Testing

The following network functions were tested during implementation:

-   VLAN configuration and network segmentation.
-   DHCP address allocation.
-   DNS name resolution and HTTP access.
-   Inter-VLAN connectivity.
-   Development-to-Testing Server connectivity.
-   ACL-based traffic restrictions.
-   OSPF neighbor formation and route learning.
-   Static route redistribution.
-   NAT/PAT translation verification.
-   Static NAT address mapping.
-   External client connectivity testing.

## Project Files

-   `Enterprise_Network_Topology.pkt` --- Cisco Packet Tracer project
    file.
-   `Project_Report.pdf` --- Detailed project documentation.
-   `Screenshots/` --- Network topology and configuration evidence.

## How to Run

1.  Install Cisco Packet Tracer.
2.  Clone or download this repository.
3.  Open `Enterprise_Network_Topology.pkt` in Cisco Packet Tracer.
4.  Inspect the network topology and device configurations.
5.  Use the provided report and screenshots to understand the
    implementation.

## Learning Outcomes

This project provided practical experience in enterprise network design,
network segmentation, routing protocols, traffic filtering, IP
addressing, network services, and NAT implementation.

## Author

**Abdur Rehman**

Software Engineering Student

**Project:** Computer Networks --- Enterprise Network Design

**Institution:** SZABIST University, Islamabad Campus



*Developed as an academic Computer Networks project using Cisco Packet
Tracer.*
