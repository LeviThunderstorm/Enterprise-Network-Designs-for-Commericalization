# McGill University Campus Network Design

[**Homepage](../../Levi%20Thunderstorm.md) | [Enterprise Network Designs for Commercialization](../Enterprise%20Network%20Designs%20for%20Commericalization.md) | [Meet with Levi Thunderstorm on LinkedIn](https://www.linkedin.com/in/levithunderstorm/)**

McGill University is a large university which has two campuses situated miles apart. The university’s students and staff are distributed in 4 faculties; these include the faculties of Health and Sciences; Business; Engineering/Computing and Art/Design. Each member of staff has a PC and students have access to PCs in the labs. Create a network topology with the main components to support the following:

**University location**

**Main Campus**

- **Building A**: Administrative staff in the departments of management, HR and finance. The admin staff PCs are distributed in the building offices and it is expected that they will share some networking equipment (Hint: use of VLANs is expected here). The Faculty of Business is also situated in this building
- **Building B**: Faculty of Engineering and Computing and Faculty of Art and Design.
- **Building C**: Students’ labs and IT department. The IT department hosts the University Web server and other servers - There is also an email server hosted externally on the cloud.

**Smaller campus:** 

Faculty of Health and Sciences (staff and students’ labs are situated on separate floors)

1. Each department/faculty is expected to be on its own separate IP network.
2. The switches should be configured with appropriate VLANs.
3. RIPv2 will be used to provide routing for the routers in the internal network and static routing for the external server.
4. The devices in building A will be expected to acquire dynamic IP addresses from a router-based DHCP server.

## **Network Topology Created**

![Screenshot 2026-03-20 191101.png](McGill%20University%20Campus%20Network%20Design/Screenshot_2026-03-20_191101.png)

![Screenshot 2026-03-20 191042.png](McGill%20University%20Campus%20Network%20Design/Screenshot_2026-03-20_191042.png)

![Screenshot 2026-03-20 191031.png](McGill%20University%20Campus%20Network%20Design/Screenshot_2026-03-20_191031.png)

## **Network Configurations**

**Campus Network Design & Implementation – Hierarchical Model**

I designed and rapidly deployed a multi-site campus network following the classic three-layer hierarchical architecture:

1. **Core Layer**
    - Routers (main campus router + small/remote campus router)
    - Handles high-speed backbone connectivity and inter-VLAN routing
2. **Distribution Layer**
    - Layer 3 core/distribution switch
    - Aggregates access-layer switches and provides inter-VLAN routing capability when needed
3. **Access Layer**
    - Departmental Layer 2 switches
    - Connects end-user devices and enforces VLAN membership

**Project Highlights & Implementation Steps**

- Created 10 VLANs (VLAN 10 – VLAN 100) to logically segment the network by department, significantly improving security through traffic isolation.
- Configured VLANs and access ports on each departmental (access-layer) switch according to the assigned department.
- On both the main campus router and small campus router, configured **subinterfaces** (router-on-a-stick style) for each VLAN to enable Layer 3 routing.
- Implemented **DHCP pools** on the routers to dynamically assign IP addresses to clients in every VLAN.
- Configured **RIP version 2** on the routers for dynamic advertisement and learning of VLAN subnets, enabling full inter-VLAN routing across the campus.

### **Router For Main Campus**

Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#int
Router(config)#interface se
Router(config)#interface serial 0/3/0
Router(config-if)#ip
Router(config-if)#ip ad
Router(config-if)#ip address 10.10.10.1 255.255.255.252
Router(config-if)#exit
Router(config)#int
Router(config)#interface se
Router(config)#interface serial 0/3/1
Router(config-if)#ip
Router(config-if)#ip ad
Router(config-if)#ip address 10.10.10.5 255.255.255.252
Router(config-if)#exit
Router(config)#do wr
Building configuration...
[OK]
Router(config)#
Router#
%SYS-5-CONFIG_I: Configured from console by console

Router(config)#int gigabitEthernet 0/0.10
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.10, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.10, changed state to up

Router(config-subif)#enc
Router(config-subif)#encapsulation d
Router(config-subif)#encapsulation dot1Q 10
Router(config-subif)#ip ad
Router(config-subif)#ip address 192.168.10.1 255.255.255.0
Router(config-subif)#exit
Router(config)#int gigabitEthernet 0/0.20
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.20, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.20, changed state to up

Router(config-subif)#encapsulation dot1Q 20
Router(config-subif)#ip address 192.168.20.1 255.255.255.0
Router(config-subif)#exit
Router(config)#int gigabitEthernet 0/0.30
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.30, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.30, changed state to up

Router(config-subif)#encapsulation dot1Q 30
Router(config-subif)#ip address 192.168.30.1 255.255.255.0
Router(config-subif)#exit
Router(config)#int gigabitEthernet 0/0.40
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.40, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.40, changed state to up

Router(config-subif)#encapsulation dot1Q 40
Router(config-subif)#ip address 192.168.40.1 255.255.255.0
Router(config-subif)#exit
Router(config)#int gigabitEthernet 0/0.50
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.50, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.50, changed state to up

Router(config-subif)#encapsulation dot1Q 50
Router(config-subif)#ip address 192.168.50.1 255.255.255.0
Router(config-subif)#exit
Router(config)#int gigabitEthernet 0/0.60
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.60, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.60, changed state to up

Router(config-subif)#encapsulation dot1Q 60
Router(config-subif)#ip address 192.168.60.1 255.255.255.0
Router(config-subif)#exit
Router(config)#int gigabitEthernet 0/0.70
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.70, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.70, changed state to up

Router(config-subif)#encapsulation dot1Q 70
Router(config-subif)#ip address 192.168.70.1 255.255.255.0
Router(config-subif)#exit
Router(config)#int gigabitEthernet 0/0.80
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.80, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.80, changed state to up

Router(config-subif)#encapsulation dot1Q 80
Router(config-subif)#ip address 192.168.80.1 255.255.255.0
Router(config-subif)#exit
Router(config)#do wr
Building configuration...
[OK]
Router(config)#

Router(config)#int gigabitEthernet 0/0.10
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.10, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.10, changed state to up

Router(config-subif)#enc
Router(config-subif)#encapsulation d
Router(config-subif)#encapsulation dot1Q 10
Router(config-subif)#ip ad
Router(config-subif)#ip address 192.168.10.1 255.255.255.0
Router(config-subif)#exit
Router(config)#int gigabitEthernet 0/0.20
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.20, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.20, changed state to up

Router(config-subif)#encapsulation dot1Q 20
Router(config-subif)#ip address 192.168.20.1 255.255.255.0
Router(config-subif)#exit
Router(config)#int gigabitEthernet 0/0.30
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.30, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.30, changed state to up

Router(config-subif)#encapsulation dot1Q 30
Router(config-subif)#ip address 192.168.30.1 255.255.255.0
Router(config-subif)#exit
Router(config)#int gigabitEthernet 0/0.40
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.40, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.40, changed state to up

Router(config-subif)#encapsulation dot1Q 40
Router(config-subif)#ip address 192.168.40.1 255.255.255.0
Router(config-subif)#exit
Router(config)#int gigabitEthernet 0/0.50
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.50, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.50, changed state to up

Router(config-subif)#encapsulation dot1Q 50
Router(config-subif)#ip address 192.168.50.1 255.255.255.0
Router(config-subif)#exit
Router(config)#int gigabitEthernet 0/0.60
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.60, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.60, changed state to up

Router(config-subif)#encapsulation dot1Q 60
Router(config-subif)#ip address 192.168.60.1 255.255.255.0
Router(config-subif)#exit
Router(config)#int gigabitEthernet 0/0.70
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.70, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.70, changed state to up

Router(config-subif)#encapsulation dot1Q 70
Router(config-subif)#ip address 192.168.70.1 255.255.255.0
Router(config-subif)#exit
Router(config)#int gigabitEthernet 0/0.80
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.80, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.80, changed state to up

Router(config-subif)#encapsulation dot1Q 80
Router(config-subif)#ip address 192.168.80.1 255.255.255.0
Router(config-subif)#exit
Router(config)#do wr
Building configuration...
[OK]
Router(config)#
Router(config)#service d
Router(config)#service dhcp
Router(config)#dhc
Router(config)#ip d
Router(config)#ip dh
Router(config)#ip dhcp pool admin-pool
Router(dhcp-config)#network 192.168.10.1 255.255.255.0
Router(dhcp-config)#def
Router(dhcp-config)#network 192.168.10.0 255.255.255.0
Router(dhcp-config)#network 192.168.10.0 255.255.255.0
Router(dhcp-config)#de
Router(dhcp-config)#default-router 192.168.10.1
Router(dhcp-config)#dns
Router(dhcp-config)#dns-server 192.168.10.1
Router(dhcp-config)#exit
Router(config)#
Router(config)#
Router(config)#ip
Router(config)#ip d
Router(config)#ip dh
Router(config)#ip dhcp po
Router(config)#ip dhcp pool hr-pool
Router(dhcp-config)#network 192.168.20.0 255.255.255.0
Router(dhcp-config)#de
Router(dhcp-config)#default-router 192.168.20.1
Router(dhcp-config)#dns-
Router(dhcp-config)#dns-server 192.168.20.1
Router(dhcp-config)#exit
Router(config)#ip dh
Router(config)#ip dhcp po
Router(config)#ip dhcp pool finance-pool
Router(dhcp-config)#network 192.168.30.0 255.255.255.0
Router(dhcp-config)#default-router 192.168.30.1
Router(dhcp-config)#dns-server 192.168.30.1
Router(dhcp-config)#exit
Router(config)#ip dh
Router(config)#ip dhcp po
Router(config)#ip dhcp pool business-pool
Router(dhcp-config)#network 192.168.40.0 255.255.255.0
Router(dhcp-config)#default-router 192.168.40.1
Router(dhcp-config)#dns-server 192.168.40.1
Router(dhcp-config)#exit
Router(config)#ip dh
Router(config)#ip dhcp po
Router(config)#ip dhcp pool e&c-pool
Router(dhcp-config)#network 192.168.50.0 255.255.255.0
Router(dhcp-config)#default-router 192.168.50.1
Router(dhcp-config)#dns-server 192.168.50.1
Router(dhcp-config)#exit
Router(config)#ip dh
Router(config)#ip dhcp poo
Router(config)#ip dhcp pool a&d-pool
Router(dhcp-config)#network 192.168.60.0 255.255.255.0
Router(dhcp-config)#default-router 192.168.60.1
Router(dhcp-config)#dns-server 192.168.60.1
Router(dhcp-config)#exit
Router(config)#ip dh
Router(config)#ip dhcp po
Router(config)#ip dhcp pool student-labc
Router(dhcp-config)#network 192.168.70.0 255.255.255.0
Router(dhcp-config)#default-router 192.168.70.1
Router(dhcp-config)#dns-server 192.168.70.1
Router(dhcp-config)#exit
Router(config)#ip dhcp pool it-dept-pool
Router(dhcp-config)#network 192.168.80.0 255.255.255.0
Router(dhcp-config)#default-router 192.168.80.1
Router(dhcp-config)#dns-server 192.168.80.1
Router(dhcp-config)#exit
Router(config)#

Router>
Router>
Router>en
Router#con ft
% Ambiguous command: "con ft"
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#
Router(config)#
Router(config)#rout
Router(config)#router
% Incomplete command.
Router(config)#rouo
Router(config)#rou
Router(config)#router rip
Router(config-router)#ver
Router(config-router)#version 2
Router(config-router)#net
Router(config-router)#network 10.10.10.0
Router(config-router)#network 10.10.10.4
Router(config-router)#network 192.168.10.0
Router(config-router)#network 192.168.20.0
Router(config-router)#network 192.168.30.0
Router(config-router)#network 192.168.40.0
Router(config-router)#network 192.168.50.0
Router(config-router)#network 192.168.60.0
Router(config-router)#network 192.168.70.0
Router(config-router)#network 192.168.80.0
Router(config-router)#
Router(config-router)#exit
Router(config)#do wr
Building configuration...
[OK]
Router(config)#

### **Router For Small Campus**

Router>
Router>
Router>EN
Router#CONF T
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#int se0/3/1
Router(config-if)#ip ad
Router(config-if)#ip address 10.10.10.2 255.255.255.252
Router(config-if)#exit
Router(config)#do wr
Building configuration...
[OK]
Router(config)#
Router#
%SYS-5-CONFIG_I: Configured from console by console

Router(config)#int gigabitEthernet 0/0.90
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.90, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.90, changed state to up

Router(config-subif)#enc
Router(config-subif)#encapsulation d
Router(config-subif)#encapsulation dot1Q 90
Router(config-subif)#ip ad
Router(config-subif)#ip address 192.168.90.1 255.255.255.0
Router(config-subif)#exit
Router(config)#int gigabitEthernet 0/0.100
Router(config-subif)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.100, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.100, changed state to up

Router(config-subif)#encapsulation dot1Q 100
Router(config-subif)#ip address 192.168.100.1 255.255.255.0
Router(config-subif)#exit
Router(config)#do wr
Building configuration...
[OK]
Router(config)#
Router(config)#
Router(config)#
Router(config)#dhcp se
Router(config)#dh
Router(config)#dhcp p
Router(config)#ser
Router(config)#service dh
Router(config)#service dhcp
Router(config)#dhc
Router(config)#dhcp p
Router(config)#ip
Router(config)#ip d
Router(config)#ip d
Router(config)#ip dhc
Router(config)#ip dhcp p
Router(config)#ip dhcp pool
% Incomplete command.
Router(config)#ip dhcp pool staff-pool
Router(dhcp-config)#network 192.168.90.0 255.255.255.0
Router(dhcp-config)#de
Router(dhcp-config)#default-router 192.168.90.1
Router(dhcp-config)#dns
Router(dhcp-config)#dns-server 192.168.90.1
Router(dhcp-config)#exit
Router(config)#
Router(config)#ipd
Router(config)#ip d
Router(config)#ip dh
Router(config)#ip dhcp p
Router(config)#ip dhcp pool student-lab-pool
Router(dhcp-config)#network 192.168.100.0 255.255.255.0
Router(dhcp-config)#def
Router(dhcp-config)#default-router 192.168.100.1
Router(dhcp-config)#dn
Router(dhcp-config)#dns-server 192.168.100.1
Router(dhcp-config)#exit
Router(config)#do wr
Building configuration...
[OK]
Router(config)#

Router>en
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#router
% Incomplete command.
Router(config)#ro
Router(config)#router rip
Router(config)#router rip
Router(config-router)#ver
Router(config-router)#version 2
Router(config-router)#network 192.168.90.0
Router(config-router)#network 192.168.100.0
Router(config-router)#network 10.10.10.0
Router(config-router)#exit
Router(config)#do wr
Building configuration...
[OK]
Router(config)#

### **Router For Cloud**

Router>
Router>
Router>EN
Router#CONF T
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#IN
Router(config)#INterface SE
Router(config)#INterface SErial 0/3/0
Router(config-if)#ip ad
Router(config-if)#ip address 10.10.10.6 255.255.255.252
Router(config-if)#EXIT
Router(config)#do wr
Building configuration...
[OK]
Router(config)#INT
Router(config)#INT G
Router(config)#INT GigabitEthernet 0/0
Router(config-if)#ip ad
Router(config-if)#ip address 20.0.0.1 255.255.255.252
Router(config-if)#exit
Router(config)#do wr
Building configuration...
[OK]
Router(config)#

Router>
Router>en
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#
Router(config)#
Router(config)#
Router(config)#router
Router(config)#router rip
Router(config-router)#versi
Router(config-router)#version 2
Router(config-router)#net
Router(config-router)#network 20.0.0.0
Router(config-router)#network 10.10.10.4
Router(config-router)#
Router(config-router)#exit
Router(config)#do wr
Building configuration...
[OK]
Router(config)#

### **Access Switch**

![ADMIN SW.png](McGill%20University%20Campus%20Network%20Design/ADMIN_SW.png)

![Screenshot 2026-03-20 215800.png](McGill%20University%20Campus%20Network%20Design/Screenshot_2026-03-20_215800.png)

![Screenshot 2026-03-20 215940.png](McGill%20University%20Campus%20Network%20Design/Screenshot_2026-03-20_215940.png)

![Screenshot 2026-03-20 220101.png](McGill%20University%20Campus%20Network%20Design/Screenshot_2026-03-20_220101.png)

### **Layer 3 Switch**

![Screenshot 2026-03-20 230456.png](McGill%20University%20Campus%20Network%20Design/Screenshot_2026-03-20_230456.png)

## Proof of Connectivity & Successful Inter-VLAN Communication

To confirm the network operates correctly end-to-end, I performed thorough connectivity and service testing.

**Key Validation Results:**

- **Inter-VLAN & Inter-Site Connectivity**
Multiple ping tests were executed between devices in different VLANs and across both campus sites (main campus <-> small campus).
The screenshots below demonstrate consistent successful replies with no packet loss, verifying that:
    - VLAN segmentation is correctly implemented
    - Trunk links are passing traffic properly
    - Subinterfaces and RIPv2 are providing full inter-VLAN and inter-site routing
- **DHCP Functionality**
    
    DHCP pools configured on the routers successfully assigned IP addresses, subnet masks, default gateways, and other parameters to endpoint devices across all VLANs.
    Endpoint devices received valid, department-appropriate IP configurations automatically, no manual addressing was required.
    
- **Cloud Email Server**
    
    The email server hosted in the cloud section was intentionally configured with a static IP address.
    This static assignment ensures reliable reachability for mail services and avoids potential conflicts or lease timeouts that could affect critical infrastructure.
    

![Screenshot 2026-03-21 111428.png](McGill%20University%20Campus%20Network%20Design/Screenshot_2026-03-21_111428.png)

![email server ip.png](McGill%20University%20Campus%20Network%20Design/email_server_ip.png)

![email server pings gateway.png](McGill%20University%20Campus%20Network%20Design/email_server_pings_gateway.png)

![Screenshot 2026-03-21 105531.png](McGill%20University%20Campus%20Network%20Design/Screenshot_2026-03-21_105531.png)

![Screenshot 2026-03-21 111623.png](McGill%20University%20Campus%20Network%20Design/Screenshot_2026-03-21_111623.png)

![Screenshot 2026-03-21 121605.png](McGill%20University%20Campus%20Network%20Design/Screenshot_2026-03-21_121605.png)

## **Outcome**

The result is a secure, scalable, and manageable multi-VLAN campus network with centralized IP address assignment and dynamic routing between sites. 

It is vital to know that port security can be implemented, ssh remote as well in this environment.

[**Homepage](../../Levi%20Thunderstorm.md) | [Enterprise Network Designs for Commercialization](../Enterprise%20Network%20Designs%20for%20Commericalization.md) | [Meet with Levi Thunderstorm on LinkedIn](https://www.linkedin.com/in/levithunderstorm/)**

Call me or WhatsApp me via +234 814 232 6562, Mail me through [levithunderstorm@gmail.com](mailto:levithunderstorm@gmail.com)