# Attribution

This project is based on the CCNA Mega Lab created by Jeremy from Jeremy’s IT Lab.

I do not claim ownership of the original lab design, topology, or objectives. Full credit goes to Jeremy’s IT Lab.

## About This Repository

This repository contains my personal implementation of the lab, including:

Step-by-step configurations
Notes and explanations
Troubleshooting observations

## Purpose

The purpose of this project is to document my learning and demonstrate hands-on CCNA-level networking skills.

---


# Lab Implementation

## Part 1 – Initial Setup

### Objective

Establish a secure baseline configuration on all routers and switches.

### Tasks

* Configured hostnames on all devices
* Set encrypted enable secret (`ccnalab`)
* Created local user (`cisco / ccna`)
* Configured console access:

  * Login using local user database
  * 30-minute inactivity timeout
  * Enabled synchronous logging

### Configuration File

* [part1.txt](./config/part1.txt)
[part1.pdf](./config/part1.txt)


---

## Part 2 – VLANs and Layer 2 Configuration

### Objective

Implement VLAN segmentation, trunking, and Layer 2 EtherChannel.

### Tasks

#### EtherChannel

* Office A: Configured using PAgP (desirable mode)
* Office B: Configured using LACP (active mode)

#### Trunking

* All Access–Distribution links configured as trunks
* Disabled DTP on all trunk ports
* Native VLAN set to 1000
* Allowed VLANs:

  * Office A: 10, 20, 40, 99
  * Office B: 10, 20, 30, 99

#### VTP

* Version 2 configured
* Domain: JeremysITLab
* Distribution switches set as servers
* Access switches set as clients

#### VLANs

* Office A:

  * VLAN 10 (PCs)
  * VLAN 20 (Phones)
  * VLAN 40 (Wi-Fi)
  * VLAN 99 (Management)

* Office B:

  * VLAN 10 (PCs)
  * VLAN 20 (Phones)
  * VLAN 30 (Servers)
  * VLAN 99 (Management)

#### Access Ports

* Configured in access mode
* DTP disabled
* Device assignments:

  * PCs → VLAN 10
  * Phones → VLAN 20
  * Server → VLAN 30

#### Additional

* Configured trunk to WLC (Wi-Fi + Management VLANs)
* Disabled all unused ports

### Configuration File

* 

---

## Part 3 – IP Addressing, Layer 3, and HSRP

### Objective

Enable Layer 3 routing, redundancy, and IP addressing.

### Tasks

#### IP Addressing

* Assigned IPs to routers and switches
* Configured loopback interfaces

#### Layer 3 EtherChannel

* Configured between CSW1 and CSW2 using PAgP
* Assigned /30 subnet

#### Routing

* Enabled `ip routing` on Layer 3 switches

#### Management Network

* Configured VLAN 99 SVI on access switches
* Set default gateway to HSRP virtual IP

#### HSRP

* Configured HSRPv2 for gateway redundancy
* Implemented across all VLANs in both offices
* Adjusted priorities for active/standby roles
* Enabled preemption

#### Server

* SRV1 configured with static IP:

  * IP: 10.5.0.4
  * Gateway: 10.5.0.1

### Configuration File

* 

---

## Verification Commands

```bash
show etherchannel summary
show vlan brief
show vtp status
show interfaces trunk
show standby brief
show ip route
```
