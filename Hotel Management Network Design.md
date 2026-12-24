# Hotel Management Network Design

[**Homepage](../../Levi%20Thunderstorm.md) | [Enterprise Network Designs for Commercialization](../Enterprise%20Network%20Designs%20for%20Commericalization.md) | [Meet with Levi Thunderstorm on LinkedIn](https://www.linkedin.com/in/levithunderstorm/)**

![F_NH_nhow_amsterdam_rai_288.webp](Hotel%20Management%20Network%20Design/F_NH_nhow_amsterdam_rai_288.webp)

**Clouds Hotel** is a brand new property that officially opened its doors in early 2026 on Victoria Island, Lagos Nigeria's bustling commercial epicenter. Conceived and developed by a forward thinking local hospitality group, the hotel was built from the ground up to meet the growing demand for smart, connected, and stylish accommodation in one of Africa's fastest evolving cities.

With only 72 thoughtfully designed rooms and suites across three modern floors, Clouds delivers an intimate, tech forward experience tailored for today's discerning travelers business professionals, digital nomads, and leisure guests alike who prioritize seamless connectivity alongside comfort.

The hotel's three floor layout reflects its efficient, contemporary ethos:

- **Ground Floor:** The welcoming arrival zone, featuring a 24/7 Reception desk, a modern Store for quick essentials, and dedicated Logistics support to handle guest requests with speed and precision.
- **Second Floor:** The operational backbone, home to Finance, Human Resources, and Sales & Marketing teams who ensure smooth day to day management and personalized guest services.
- **Third Floor:** The technology and strategy hub, occupied by the IT department (responsible for maintaining the hotel's robust enterprise network) and Admin offices overseeing all operations.

From day one, Clouds emphasized **state-of-the-art infrastructure**, including a fully designed enterprise grade network to support high-speed Wi-Fi across all rooms and public areas, smart room controls, secure guest portals, digital check-in kiosks, and reliable connectivity for conference calls, streaming, and remote work. The network setup spanning VLAN-segmented departments, dynamic IP allocation, OSPF routing, SSH-secured management, and port-level security was a critical foundational project to enable everything from guest satisfaction to internal efficiency.

# Clouds Hotel Multi-Floor Enterprise LAN Design & Implementation

Designed, configured, and verified a full three-floor corporate network for Clouds Hotel. The solution delivers secure VLAN segmentation for 8 departments across floors, dynamic IP assignment via DHCP, OSPF dynamic routing for full connectivity, wireless access per floor, printer support, SSH-based remote management, and port security on critical endpoints.

**Client Context**
Mid-sized boutique hotel in Lagos with departments spread over three floors:

- Floor 1: Reception (VLAN 80), Store (VLAN 70), Logistics (VLAN 60)
- Floor 2: Finance (VLAN 50), HR (VLAN 40), Sales/Marketing (VLAN 30)
- Floor 3: IT (VLAN 10), Admin (VLAN 20)

**Core Requirements Met**

- Three routers (core in server room/IT) interconnected via serial links (10.10.10.0/30, .4/30, .8/30)

![Cisco-2911-3-Port-Gigabit-Wired-Router-SPIAD2911-24FXS-K9-voice__21999.jpg](Hotel%20Management%20Network%20Design/Cisco-2911-3-Port-Gigabit-Wired-Router-SPIAD2911-24FXS-K9-voice__21999.jpg)

- One switch per floor with trunk to floor router

![Cisco-Catalyst-2960-S-Series-PoE-WS-C2960S-48LPS-L-48x-port-network-switch-2960.jpg](Hotel%20Management%20Network%20Design/Cisco-Catalyst-2960-S-Series-PoE-WS-C2960S-48LPS-L-48x-port-network-switch-2960.jpg)

- Inter-VLAN routing via Router
- OSPF Area 0 for route advertisement
- DHCP on each floor router for local VLANs
- Full end-to-end communication
- SSH remote access to routers
- Wi-Fi

![DIS_2650AP_A1_Side.png](Hotel%20Management%20Network%20Design/DIS_2650AP_A1_Side.png)

- Port security (sticky MAC + shutdown violation) on IT switch port for IT Computer

## **Topology Summary**

- Routers: RW-F1 (Floor 1), RW-F2 (Floor 2), RW-F3 (Floor 3/IT server room)
- Serial links form a triangle for redundancy
- Each router uses subinterfaces on Gi0/0 for VLANs
- Switches trunk VLANs to routers; access ports assigned per department

![Network Topology F.png](Hotel%20Management%20Network%20Design/Network_Topology_F.png)

## **Key Implementation Highlights**

## **1. Router Interfaces & Point-to-Point Links**

Configured serial WAN links between the three floor routers using /30 subnets. Clock rate was set on the DCE side of each connection to bring the links up.

**RW-F1 (Floor 1)**

interface Serial0/3/0
ip address 10.10.10.1 255.255.255.252
clock rate 64000
no shutdown
interface Serial0/3/1
ip address 10.10.10.9 255.255.255.252

clock rate 64000
no shutdown

![RW F1 IP.png](Hotel%20Management%20Network%20Design/RW_F1_IP.png)

![1ST R1.png](Hotel%20Management%20Network%20Design/1ST_R1.png)

**Router RW-F2 (Floor 2 router)**

interface Serial0/3/0
ip address 10.10.10.2 255.255.255.252
clock rate 64000          
no shutdown
interface Serial0/3/1
ip address 10.10.10.5 255.255.255.252
no shutdown

![RW F2 IP.png](Hotel%20Management%20Network%20Design/RW_F2_IP.png)

![2ND R1.png](Hotel%20Management%20Network%20Design/2ND_R1.png)

**Router RW-F3 (Floor 3 / central / IT server room router)**

interface Serial0/3/0
ip address 10.10.10.6 255.255.255.252
no shutdown
interface Serial0/3/1
ip address 10.10.10.10 255.255.255.252
no shutdown

![RW F3 IP.png](Hotel%20Management%20Network%20Design/RW_F3_IP.png)

![3RD R1.png](Hotel%20Management%20Network%20Design/3RD_R1.png)

## **2. Inter-VLAN Routing**

**RW-F1 (Floor 1 – Reception, Store, Logistics)**

interface GigabitEthernet0/0.60
encapsulation dot1Q 60
ip address 192.168.6.1 255.255.255.0
no shutdown
interface GigabitEthernet0/0.70
encapsulation dot1Q 70
ip address 192.168.7.1 255.255.255.0
no shutdown
interface GigabitEthernet0/0.80
encapsulation dot1Q 80
ip address 192.168.8.1 255.255.255.0
no shutdown

![RW F1 SUB INTERFACE.png](Hotel%20Management%20Network%20Design/RW_F1_SUB_INTERFACE.png)

**RW-F2 (Floor 2 – Finance, HR, Sales/Marketing)**

interface GigabitEthernet0/0.30
encapsulation dot1Q 30
ip address 192.168.3.1 255.255.255.0
no shutdown
interface GigabitEthernet0/0.40
encapsulation dot1Q 40
ip address 192.168.4.1 255.255.255.0
no shutdown
interface GigabitEthernet0/0.50
encapsulation dot1Q 50
ip address 192.168.5.1 255.255.255.0
no shutdown

![RW F2 SUB INTERFACE.png](Hotel%20Management%20Network%20Design/RW_F2_SUB_INTERFACE.png)

**RW-F3 (Floor 3 – IT & Admin)**

interface GigabitEthernet0/0.10
encapsulation dot1Q 10
ip address 192.168.1.1 255.255.255.0
no shutdown
interface GigabitEthernet0/0.20
encapsulation dot1Q 20
ip address 192.168.2.1 255.255.255.0
no shutdown

![RW F3 SUB INTERFACE.png](Hotel%20Management%20Network%20Design/RW_F3_SUB_INTERFACE.png)

| Floor | Router | VLAN | Department | Subnet | Gateway IP |
| --- | --- | --- | --- | --- | --- |
| 1 | RW-F1 | 60 | Logistics | 192.168.6.0/24 | 192.168.6.1 |
| 1 | RW-F1 | 70 | Store | 192.168.7.0/24 | 192.168.7.1 |
| 1 | RW-F1 | 80 | Reception | 192.168.8.0/24 | 192.168.8.1 |
| 2 | RW-F2 | 30 | Sales/Marketing | 192.168.3.0/24 | 192.168.3.1 |
| 2 | RW-F2 | 40 | HR | 192.168.4.0/24 | 192.168.4.1 |
| 2 | RW-F2 | 50 | Finance | 192.168.5.0/24 | 192.168.5.1 |
| 3 | RW-F3 | 10 | IT | 192.168.1.0/24 | 192.168.1.1 |
| 3 | RW-F3 | 20 | Admin | 192.168.2.0/24 | 192.168.2.1 |

## 3. DHCP Server Configuration

**RW-F1 (Floor 1 – Reception, Store, Logistics)**

service dhcp

ip dhcp pool Reception
network 192.168.8.0 255.255.255.0
default-router 192.168.8.1
dns-server 192.168.8.1
ip dhcp pool Store
network 192.168.7.0 255.255.255.0
default-router 192.168.7.1
dns-server 192.168.7.1
ip dhcp pool Logistics
network 192.168.6.0 255.255.255.0
default-router 192.168.6.1
dns-server 192.168.6.1

![RW F1 DHCP.png](Hotel%20Management%20Network%20Design/RW_F1_DHCP.png)

**RW-F2 (Floor 2 – Finance, HR, Sales/Marketing)**

service dhcp

ip dhcp pool Finance
network 192.168.5.0 255.255.255.0
default-router 192.168.5.1
dns-server 192.168.5.1
ip dhcp pool HR
network 192.168.4.0 255.255.255.0
default-router 192.168.4.1
dns-server 192.168.4.1
ip dhcp pool Sales
network 192.168.3.0 255.255.255.0
default-router 192.168.3.1
dns-server 192.168.3.1

![RW F2 DHCP.png](Hotel%20Management%20Network%20Design/RW_F2_DHCP.png)

**RW-F3 (Floor 3 – IT & Admin)**

service dhcp

ip dhcp pool IT
network 192.168.1.0 255.255.255.0
default-router 192.168.1.1
dns-server 192.168.1.1
ip dhcp pool Admin
network 192.168.2.0 255.255.255.0
default-router 192.168.2.1
dns-server 192.168.2.1

![RW F3 DHCP.png](Hotel%20Management%20Network%20Design/RW_F3_DHCP.png)

## **4. Switch VLAN & Trunk Configuration**

VLANs created and named; trunks restricted to relevant VLANs; unused ports shut down.

**SW-F1 (Floor 1 – Reception, Store, Logistics)**
vlan 60
name Logistics
vlan 70
name Store
vlan 80
name Reception
interface FastEthernet0/1
switchport mode trunk
switchport trunk allowed vlan 60,70,80
switchport trunk native vlan 999
interface range FastEthernet0/2 - 3
switchport mode access
switchport access vlan 80  
interface range FastEthernet0/4 - 5
switchport mode access
switchport access vlan 70   
interface range FastEthernet0/6 - 8
switchport mode access
switchport access vlan 60 
interface range FastEthernet0/9 - 24
shutdown

![SW F1.png](Hotel%20Management%20Network%20Design/SW_F1.png)

**SW-F2 (Floor 2 – Finance, HR, Sales/Marketing)**

vlan 30
name Sales
vlan 40
name HR
vlan 50
name Finance
interface FastEthernet0/1
switchport mode trunk
switchport trunk allowed vlan 30,40,50
switchport trunk native vlan 999
interface range FastEthernet0/2 - 3
switchport mode access
switchport access vlan 50 
interface range FastEthernet0/4 - 5
switchport mode access
switchport access vlan 40 
interface range FastEthernet0/6 - 8
switchport mode access
switchport access vlan 30 
interface range FastEthernet0/9 - 24
shutdown

![SW F2.png](Hotel%20Management%20Network%20Design/SW_F2.png)

**SW-F3 (Floor 3 – IT & Admin)**

vlan 10
name IT
vlan 20
name Admin
interface FastEthernet0/1
switchport mode trunk
switchport trunk allowed vlan 10,20
switchport trunk native vlan 999
interface range FastEthernet0/2 - 3
switchport mode access
switchport access vlan 10  
interface range FastEthernet0/4 - 6
switchport mode access
switchport access vlan 20  
interface FastEthernet0/3
switchport mode access
switchport access vlan 10
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
interface range FastEthernet0/7 - 24
shutdown

![SW F3.png](Hotel%20Management%20Network%20Design/SW_F3.png)

![SW F3v port security.png](Hotel%20Management%20Network%20Design/SW_F3v_port_security.png)

## 5. OSPF Routing Protocol

**Single-area OSPF** was implemented using process ID 10 and Area 0. All connected networks (point-to-point serial links and local VLAN subnets) are advertised into OSPF, enabling full dynamic routing across the three floors. Each router advertises its directly connected networks, resulting in complete route tables on all routers and full neighbor adjacencies.

**RW-F1 (Floor 1)**

router ospf 10
network 10.10.10.0  255.255.255.252 area 0  
network 10.10.10.8  255.255.255.252 area 0  
network 192.168.6.0  255.255.255.0   area 0   
network 192.168.7.0  255.255.255.0   area 0   
network 192.168.8.0  255.255.255.0   area 0  

![RW F1 OSPF.png](Hotel%20Management%20Network%20Design/RW_F1_OSPF.png)

**RW-F2 (Floor 2)**

router ospf 10
network 10.10.10.0  255.255.255.252 area 0    
network 10.10.10.4  255.255.255.252 area 0    
network 192.168.3.0  255.255.255.0   area 0   
network 192.168.4.0  255.255.255.0   area 0   
network 192.168.5.0  255.255.255.0   area 0    

![RW F2 OSPF.png](Hotel%20Management%20Network%20Design/RW_F2_OSPF.png)

**RW-F3 (Floor 3 – Central / IT)**

router ospf 10
network 10.10.10.4  255.255.255.252 area 0   
network 10.10.10.8  255.255.255.252 area 0    
network 192.168.1.0  255.255.255.0   area 0    
network 192.168.2.0  255.255.255.0   area 0   

![RW F3 OSPF.png](Hotel%20Management%20Network%20Design/RW_F3_OSPF.png)

**6. SSH Remote Access**

Secure remote management was enabled on all routers using **SSH version 2** (implicitly enabled after key generation). Configuration includes:

- Unique hostname per router
- Domain name for key generation
- Local user account
- RSA key pair (1024-bit modulus)
- VTY lines restricted to SSH only (transport input ssh)
- Local authentication (login local)

This allows secure remote login from the Test-PC in the IT department (VLAN 10) while blocking insecure Telnet.

**RW-F1 (Floor 1)**

hostname RW-F1

ip domain-name levi

username levi password levi

crypto key generate rsa modulus 1024

line vty 0 15
login local
transport input ssh

![RW F1 SSH FOR REMOTE LOGIN.png](Hotel%20Management%20Network%20Design/RW_F1_SSH_FOR_REMOTE_LOGIN.png)

**RW-F2 (Floor 2)**

hostname RW-F1

ip domain-name levi

username levi password levi

crypto key generate rsa modulus 1024

line vty 0 15
login local
transport input ssh

**RW-F3 (Floor 3)**

hostname RW-F1

ip domain-name levi

username levi password levi

crypto key generate rsa modulus 1024

line vty 0 15
login local
transport input ssh

## **Test**

**1.) SSH REMOTE ACCESS**

![SSH SUCCESS.png](Hotel%20Management%20Network%20Design/SSH_SUCCESS.png)

**2.) DHCP AUTOMATIC ASSIGNMENT**

![DHCP PC6.png](Hotel%20Management%20Network%20Design/DHCP_PC6.png)

![DHCP PC7.png](Hotel%20Management%20Network%20Design/DHCP_PC7.png)

**3.) PING TEST**

![ping across department.png](Hotel%20Management%20Network%20Design/ping_across_department.png)

## **Summary**

This capstone project showcases practical CCNA level competencies and real-world application of enterprise networking principles skills directly transferable to junior network engineer, IT support, or systems administration roles in hospitality, corporate, or SME environments.

[**Homepage](../../Levi%20Thunderstorm.md) | [Enterprise Network Designs for Commercialization](../Enterprise%20Network%20Designs%20for%20Commericalization.md) | [Meet with Levi Thunderstorm on LinkedIn](https://www.linkedin.com/in/levithunderstorm/)**

Call me or WhatsApp me via +234 814 232 6562, Mail me through [levithunderstorm@gmail.com](mailto:levithunderstorm@gmail.com)