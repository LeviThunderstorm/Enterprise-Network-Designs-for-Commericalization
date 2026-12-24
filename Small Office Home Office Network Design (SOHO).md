# Small Office Home Office Network Design (SOHO)

[**Homepage](../../Levi%20Thunderstorm.md) | [Enterprise Network Designs for Commercialization](../Enterprise%20Network%20Designs%20for%20Commericalization.md) | [Meet with Levi Thunderstorm on LinkedIn](https://www.linkedin.com/in/levithunderstorm/)**

![Data-Cabling.jpg](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/Data-Cabling.jpg)

Swift Wind is a rapidly expanding company operating across North Africa, currently serving over 5 million customers worldwide. The core business focuses on the trading (buying and selling) of food items, with primary operations managed from the headquarters.
As part of its growth strategy, the company plans to establish a new branch office in Ibadan, Nigeria (West Africa). This branch will function as an independent site with its own dedicated network infrastructure, separate from the headquarters network.

# **Project Scope: Network Design and Implementation for Ibadan Branch**

As the consulted network engineer, I have been tasked with designing and implementing a small, efficient, and scalable local area network (LAN) for the Ibadan branch that meets the following specified requirements:

**Hardware Constraints**

- Use only one Cisco router and one Cisco switch for the entire branch network.

**Organizational Structure**

- Three distinct departments:
    - Admin/IT
    - Finance/HR
    - Customer Service/Reception

**Key Technical Requirements**
a.) **VLAN Segmentation**
Each department must be placed in its own dedicated VLAN to ensure logical separation and improved security/management.

b.) **Wireless Access**
Each department requires wireless network connectivity (Wi-Fi) for mobile devices and users.

c.) **IP Address Assignment**
All host devices (PCs, laptops, wireless clients, etc.) must obtain IPv4 addresses automatically via DHCP.

d.) **Inter-Department Communication**
Full connectivity must be enabled between devices in all departments (i.e., inter-VLAN routing must be implemented).

**Base Addressing Information**
The Internet Service Provider (ISP) has allocated the network block **192.168.1.0/24** for the branch.

This design will deliver a cost-effective, standards-compliant Cisco-based solution using VLANs for segmentation, for inter-VLAN routing, DHCP services (configured on the router), and wireless integration via Cisco access points connected to the switch (with appropriate trunking and VLAN mapping for SSIDs).

The proposed architecture ensures broadcast domain isolation per department while maintaining seamless internal communication, automatic IP provisioning, and wireless mobility all within the constraints of a single router and single switch.

I quickly made a layout of the network topology, to materialize the abstract idea into a relatable form.

![Screenshot 2026-01-30 024635.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/Screenshot_2026-01-30_024635.png)

## **Subnetting & VLAN Assignments**

The base network provided by the ISP is **192.168.1.0/24** — a Class C address with default subnet mask **255.255.255.0** (binary: **11111111.11111111.11111111.00000000**).

To support three separate departments (each requiring its own VLAN and subnet for logical segmentation), I needed to create three subnets from this /24 block.

### Subnet Calculation Process

The formula for the number of subnets is **2^n**, where **n** is the number of bits borrowed from the host portion.

- We need at least 3 subnets.
- 2^1 = 2 subnets (not enough).
- 2^2 = 4 subnets (sufficient, with one extra for potential future use).
- 2^3 = 8 subnets (excessive and wasteful for this small branch).

Just as you wouldn't order a bike to pick up three friends (it can't carry them all), but you'd order a taxi that can accommodate three with extra space  here, borrowing **n=2 bits** provides 4 subnets, which is efficient and adequate.

By borrowing 2 bits, the new subnet mask becomes:
**11111111.11111111.11111111.11000000 → 255.255.255.192 (/26)**

Using the block size table (increment based on the last octet):

| Subnet Mask Last Octet | Binary | Block Size (Increment) |
| --- | --- | --- |
| 128 | 10000000 | 128 |
| 192 | 11000000 | 64 |
| 224 | 11100000 | 32 |
| 240 | 11110000 | 16 |
| 248 | 11111000 | 8 |
| 252 | 11111100 | 4 |
| 254 | 11111110 | 2 |
| 255 | 11111111 | 1 |

For 192 (11000000), the block size is **64**. This means each subnet increments by a measure of 64 in the fourth octet.

**Resulting Subnets (using only the first three):**

- **VLAN 10 – Admin/IT**
    - Subnet: **192.168.1.0/26**
    - Network ID: 192.168.1.0
    - Broadcast ID: 192.168.1.63
    - Usable Host Range: 192.168.1.1 – 192.168.1.62
    - Default Gateway: 192.168.1.1 (Router Gi0/0.10)
- **VLAN 20 – Finance/HR**
    - Subnet: **192.168.1.64/26**
    - Network ID: 192.168.1.64
    - Broadcast ID: 192.168.1.127
    - Usable Host Range: 192.168.1.65 – 192.168.1.126
    - Default Gateway: 192.168.1.65 (Router Gi0/0.20)
- **VLAN 30 – Customer Service/Reception**
    - Subnet: **192.168.1.128/26**
    - Network ID: 192.168.1.128
    - Broadcast ID: 192.168.1.191
    - Usable Host Range: 192.168.1.129 – 192.168.1.190
    - Default Gateway: 192.168.1.129 (Router Gi0/0.30)

The fourth subnet (192.168.1.192/26) remains unused, preserving flexibility. This subnetting ensures efficient address usage while supporting up to ~180 hosts total across departments.

![subnett solved.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/subnett_solved.png)

## **Topology Overview** The design features:

- Cisco Router → trunk link (802.1Q) to Cisco Switch on Fa0/1 / Gi0/0.
- Switch access ports assigned to VLANs for wired endpoints and wireless APs.
- Router subinterfaces perform inter-VLAN routing.
- DHCP pools on the router provide automatic IP configuration.

## 1.) Implementation – Cisco Switch 2960 IOS15 Configuration with <u>SECURITY IN VIEW</u>

![Cisco-Catalyst-2960-S-Series-PoE-WS-C2960S-48LPS-L-48x-port-network-switch-2960.jpg](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/Cisco-Catalyst-2960-S-Series-PoE-WS-C2960S-48LPS-L-48x-port-network-switch-2960.jpg)

![sw1.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/sw1.png)

![sw2.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/sw2.png)

![sw3.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/sw3.png)

![sw4.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/sw4.png)

![sw5.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/sw5.png)

![security 1.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/security_1.png)

Switch>en
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#int range fa0/2-4
Switch(config-if-range)#switchport mode access
Switch(config-if-range)#exit
Switch(config)#vlan 10
Switch(config-vlan)#name IT
Switch(config-vlan)#exit
Switch(config)#vlan 20
Switch(config-vlan)#name HR/FINANCE
Switch(config-vlan)#exit
Switch(config)#vlan 30
Switch(config-vlan)#name CUSTOMER CARE SERVICE
^
% Invalid input detected at '^' marker.

Switch(config-vlan)#name RECEPTION
Switch(config-vlan)#exit
Switch(config)#do sh vlan

VLAN Name                             Status    Ports

---

1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
Fa0/5, Fa0/6, Fa0/7, Fa0/8
Fa0/9, Fa0/10, Fa0/11, Fa0/12
Fa0/13, Fa0/14, Fa0/15, Fa0/16
Fa0/17, Fa0/18, Fa0/19, Fa0/20
Fa0/21, Fa0/22, Fa0/23, Fa0/24
Gig0/1, Gig0/2
10   IT                               active

20   HR/FINANCE                       active

30   RECEPTION                        active

1002 fddi-default                     active

1003 token-ring-default               active

1004 fddinet-default                  active

1005 trnet-default                    active

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2

---

1    enet  100001     1500  -      -      -        -    -        0      0
10   enet  100010     1500  -      -      -        -    -        0      0

Switch(config)#int range fa0/5-7
Switch(config-if-range)#switchport mode access
Switch(config-if-range)#switchport access vlan 20
Switch(config-if-range)#exit
Switch(config)#int range fa0/8-10
Switch(config-if-range)#switchport mode access
Switch(config-if-range)#switchport access vlan 30
Switch(config-if-range)#exit
Switch(config)#int range fa0/2-4
Switch(config-if-range)#switchport access vlan 10
Switch(config-if-range)#exit
Switch(config)#do sh vlan

VLAN Name                             Status    Ports

---

1    default                          active    Fa0/1, Fa0/11, Fa0/12, Fa0/13
Fa0/14, Fa0/15, Fa0/16, Fa0/17
Fa0/18, Fa0/19, Fa0/20, Fa0/21
Fa0/22, Fa0/23, Fa0/24, Gig0/1
Gig0/2
10   IT                               active    Fa0/2, Fa0/3, Fa0/4
20   HR/FINANCE                       active    Fa0/5, Fa0/6, Fa0/7
30   RECEPTION                        active    Fa0/8, Fa0/9, Fa0/10
1002 fddi-default                     active

1003 token-ring-default               active

1004 fddinet-default                  active

1005 trnet-default                    active

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2

---

1    enet  100001     1500  -      -      -        -    -        0      0
10   enet  100010     1500  -      -      -        -    -        0      0
20   enet  100020     1500  -      -      -        -    -        0      0
30   enet  100030     1500  -      -      -        -    -        0      0

Switch(config)#do wr
Building configuration...
[OK]
Switch(config)#
Switch>
Switch>en
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#int fa0/1
Switch(config-if)#switchport mode trunk
Switch(config-if)#do wr
Building configuration...
[OK]
Switch(config-if)#

Switch>
Switch>en
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#int fa0/1
Switch(config-if)#switchport mode trunk
Switch(config-if)#switchport trunk allowed vlan 10,20,30
Switch(config-if)#switchport trunk native vlan 999
Switch(config-if)#exit
Switch(config)#int range fa0/11-24
Switch(config-if-range)#shutdown

%LINK-5-CHANGED: Interface FastEthernet0/11, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/12, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/13, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/14, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/15, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/16, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/17, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/18, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/19, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/20, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/21, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/22, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/23, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/24, changed state to administratively down
Switch(config-if-range)#exit
Switch(config)#do wr
Building configuration...
[OK]
Switch(config)#
Switch#
%SYS-5-CONFIG_I: Configured from console by console

## 2.) Implementation – Cisco Router 2911 Configuration with <u>SECURITY IN VIEW</u>

![Cisco-2911-3-Port-Gigabit-Wired-Router-SPIAD2911-24FXS-K9-voice__21999.jpg](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/Cisco-2911-3-Port-Gigabit-Wired-Router-SPIAD2911-24FXS-K9-voice__21999.jpg)

![R1.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/R1.png)

![R2.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/R2.png)

![R3.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/R3.png)

Router>en
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#int gig0/0
Router(config-if)#no sh

Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up

Router(config-if)#do wr
Building configuration...
[OK]
Router(config-if)#

Router>en
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#int gig0/0.10
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.10, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.10, changed state to up

Router(config-subif)#encapsulation dot1Q 10
Router(config-subif)#ip address 192.168.1.1
% Incomplete command.
Router(config-subif)#ip address 192.168.1.1 255.255.255.192
Router(config-subif)#exit
Router(config)#int gig0/0.20
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.20, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.20, changed state to up

Router(config-subif)#encapsulation dot1Q 20
Router(config-subif)#ip address 192.168.1.65 255.255.255.192
Router(config-subif)#exit
Router(config)#int gig0/0.30
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.30, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.30, changed state to up

Router(config-subif)#encapsulation dot1Q 30
Router(config-subif)#ip address 192.168.1.129 255.255.255.192
Router(config-subif)#exit
Router(config)#do wr
Building configuration...
[OK]
Router(config)#

## 3.) Cont’d. Implementation – Cisco Router DHCP Configuration

![R4.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/R4.png)

Router(config)#service dhcp
Router(config)#do wr
Building configuration...
[OK]
Router(config)#ip dhcp pool Admin
Router(dhcp-config)#network 192.168.1.0 255.255.255.192
Router(dhcp-config)#default-router 192.168.1.1
Router(dhcp-config)#
Router(dhcp-config)#dns-server 192.168.1.1
Router(dhcp-config)#
Router(dhcp-config)#domain-name [admin.com](http://admin.com/)
Router(dhcp-config)#exit
Router(config)#
Router(config)#
Router(config)#
Router(config)#ip dhcp pool Finance
Router(dhcp-config)#network 192.168.1.64 255.255.255.192
Router(dhcp-config)#default-router 192.168.1.65
Router(dhcp-config)#
Router(dhcp-config)#domain-name [finance.com](http://finance.com/)
Router(dhcp-config)#exit
Router(config)#
Router(config)#
Router(config)#ip dhcp pool reception
Router(dhcp-config)#network 192.168.1.128 255.255.255.192
Router(dhcp-config)#default-router 192.168.1.129
Router(dhcp-config)#
Router(dhcp-config)#dns-server 192.168.1.129
Router(dhcp-config)#
Router(dhcp-config)#domain-name [reception.com](http://reception.com/)
Router(dhcp-config)#exit
Router(config)#do wr
Building configuration...
[OK]
Router(config)#

![dhcp1.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/dhcp1.png)

![dhcp2.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/dhcp2.png)

![dhcp3.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/dhcp3.png)

![dhcp4.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/dhcp4.png)

## 4.) Wireless Integration

Wireless access is enabled by connecting Cisco Access Points to department specific access ports . Each AP broadcasts a unique SSID (e.g., "Admin WiFi") mapped to its VLAN. Users receive IPs via the router's DHCP.

![DIS_2650AP_A1_Side.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/DIS_2650AP_A1_Side.png)

![fianal.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/fianal.png)

[](https://app.notion.com)

![AP1.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/AP1.png)

![AP2.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/AP2.png)

![AP3.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/AP3.png)

![LP connect.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/LP_connect.png)

![LP connect 2.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/LP_connect_2.png)

![SP1.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/SP1.png)

![SP2.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/SP2.png)

## 5.) Test and Ping

![ping 1.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/ping_1.png)

![ping 2.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/ping_2.png)

![ping 3.png](Small%20Office%20Home%20Office%20Network%20Design%20%28SOHO%29/ping_3.png)

I was able to successfully ping devices from across the departments, demonstrating that the end user devices are well setup for communication.

## Outcome

This cost effective, standards compliant design delivers secure VLAN segmentation, seamless internal communication, automatic IP provisioning, and wireless mobility all within the strict hardware limits. It is fully deployable in a small branch environment and scalable for future additions.

[**Homepage](../../Levi%20Thunderstorm.md) | [Enterprise Network Designs for Commercialization](../Enterprise%20Network%20Designs%20for%20Commericalization.md) | [Meet with Levi Thunderstorm on LinkedIn](https://www.linkedin.com/in/levithunderstorm/)**

Call me or WhatsApp me via +234 814 232 6562, Mail me through [levithunderstorm@gmail.com](mailto:levithunderstorm@gmail.com)