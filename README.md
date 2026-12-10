# Ex. No: 8   Packet Tracer: Connect a Router to a LAN

# Objective
Configure and verify router LAN/WAN interfaces in Cisco Packet Tracer and test end-to-end connectivity.<br>
•	Display key router information (interfaces, status, routing table).<br>
•	Configure IPv4 addresses and descriptions on R1 and R2 interfaces.<br>
•	Bring interfaces up and verify with show commands and pings. <br>

________________________________________<br>

# Apparatus / Tools Required
•	Cisco Packet Tracer<br>
•	2 Routers (R1, R2 — 2911 or equivalent)<br>
•	2 Switches (S1, S2)<br>
•	4 PCs (PC1–PC4) with NICs<br>
•	Copper straight-through cables for LAN links; Serial DCE/DTE cable for WAN link <br>

________________________________________<br>

# Network Topology Diagram

<img width="875" height="422" alt="735475231-4c0034e7-fd26-4d78-ad90-b7c33b682097" src="https://github.com/user-attachments/assets/30ba28e9-9f9b-420d-a921-95fa98127818" />

________________________________________<br>

# Addressing Table (from activity)<br>
Device	Interface	IP Address	Subnet Mask	Default Gateway<br>
R1	G0/0	192.168.10.1	255.255.255.0	—<br>
R1	G0/1	192.168.11.1	255.255.255.0	—<br>
R1	S0/0/0 (DCE)	209.165.200.225	255.255.255.252	—<br>
R2	G0/0	10.1.1.1	255.255.255.0	—<br>
R2	G0/1	10.1.2.1	255.255.255.0	—<br>
R2	S0/0/0	209.165.200.226	255.255.255.252	—<br>
PC1	NIC	192.168.10.10	255.255.255.0	192.168.10.1<br>
PC2	NIC	192.168.11.10	255.255.255.0	192.168.11.1<br>
PC3	NIC	10.1.1.10	255.255.255.0	10.1.1.1<br>
PC4	NIC	10.1.2.10	255.255.255.0	10.1.2.1<br>
Note (per activity): Console password = cisco; Privileged EXEC password = class. <br>

________________________________________<br>

# Procedure

## Part 1: Display Router Information (R1 shown; repeat on R2)

1.	Click R1 → CLI. If prompted, use console password cisco, then enable and password class. <br>
2.	View interface statistics (all):<br>
3.	R1# show interfaces<br>
4.	View a specific interface (example, Serial 0/0/0):<br>
5.	R1# show interfaces serial 0/0/0<br>
o	Note IP address and bandwidth from the output. <br>
6.	View G0/0 details:<br>
7.	R1# show interfaces gigabitEthernet 0/0<br>
o	Note IP, MAC address, and BW. <br>
8.	Get a brief summary of all interfaces:<br>
9.	R1# show ip interface brief<br>
o	Count Serial and Ethernet ports, and check their status (up/down). <br>
10.	Display routing table:<br>
11.	R1# show ip route<br>
o	Identify C (connected) and any dynamic routes; note how unknown networks are handled. <br>

________________________________________<br>

## Part 2: Configure Router Interfaces
R1 – LAN Interfaces<br>
1.	Enter global config: R1# configure terminal<br>
2.	G0/0 (LAN to S1 / VLAN with PC1)<br>
3.	R1(config)# interface g0/0<br>
4.	R1(config-if)# ip address 192.168.10.1 255.255.255.0<br>
5.	R1(config-if)# description LAN connection to S1<br>
6.	R1(config-if)# no shutdown<br>
7.	G0/1 (LAN to S1 / VLAN with PC2)<br>
8.	R1(config)# interface g0/1<br>
9.	R1(config-if)# ip address 192.168.11.1 255.255.255.0<br>
10.	R1(config-if)# description LAN connection to S1 (PC2 VLAN)<br>
11.	R1(config-if)# no shutdown<br>
R1 – WAN Serial (to R2)<br>
R1(config)# interface s0/0/0<br>
R1(config-if)# ip address 209.165.200.225 255.255.255.252<br>
R1(config-if)# clock rate 64000   ← (DCE end)<br>
R1(config-if)# description WAN link to R2<br>
R1(config-if)# no shutdown<br>
(Use show controllers serial 0/0/0 if you need to confirm DCE/DTE in PT.) <br>
R2 – LAN Interfaces<br>
R2# conf t<br>
R2(config)# interface g0/0<br>
R2(config-if)# ip address 10.1.1.1 255.255.255.0<br>
R2(config-if)# description LAN connection to S2 (PC3)<br>
R2(config-if)# no shutdown<br>
R2(config)# interface g0/1<br>
R2(config-if)# ip address 10.1.2.1 255.255.255.0<br>
R2(config-if)# description LAN connection to S2 (PC4)<br>
R2(config-if)# no shutdown<br>
R2 – WAN Serial (to R1)<br>
R2(config)# interface s0/0/0<br>
R2(config-if)# ip address 209.165.200.226 255.255.255.252<br>
R2(config-if)# description WAN link to R1<br>
R2(config-if)# no shutdown<br>
Save to NVRAM (both routers)<br>
R1# copy running-config startup-config<br>
R2# copy running-config startup-config<br>
(Short form allowed: wr.) <br>

________________________________________<br>

## Part 3: Verification & Testing<br>
1.	Quick interface check (both routers)<br>
2.	R1# show ip interface brief<br>
3.	R2# show ip interface brief<br>
o	Ensure all configured ports show correct IPs and Status/Protocol: up/up. <br>
4.	Routing table review<br>
5.	R1# show ip route<br>
6.	R2# show ip route<br>
o	Count C (connected) and any dynamic routes; total should align with the number of LANs/WANs in the topology. <br>
7.	End-to-end pings (examples from the activity):<br>
o	From PC1, ping PC4.<br>
o	From R2, ping PC2.<br>
o	You should also be able to ping all active router interfaces from the PCs. (Switches are not configured for management; you won’t ping them.) <br>

________________________________________<br>

## Commands Used (summary)
•	Mode/navigation: enable, configure terminal, end<br>
•	Interface config: interface g0/0 | g0/1 | s0/0/0, ip address A.B.C.D M.M.M.M, description ..., no shutdown<br>
•	DCE timing (if applicable): clock rate 64000<br>
•	Show/verify: show interfaces, show interfaces serial 0/0/0, show interfaces g0/0, show ip interface brief, show ip route<br>
•	Save: copy running-config startup-config / wr <br>

________________________________________<br>

# Output (Attach Screenshots)

•	show ip interface brief on R1 and R2 (after configuration)<br>

<img width="2167" height="725" alt="735481097-028dab75-7690-48f8-a3fd-fb5cbd530c41" src="https://github.com/user-attachments/assets/d2c3b1d3-6448-4519-a109-edcc8ce5b901" />

<img width="2304" height="444" alt="735483739-3d0cced4-d28a-4a52-a49d-404da7261a5d" src="https://github.com/user-attachments/assets/512c5584-217d-4d84-b28e-ec3c2361717a" />

•	show ip route on R1 and R2<br>

<img width="1626" height="736" alt="735487948-b4f46e32-3454-4fdd-9ad2-6382a8a652ba" src="https://github.com/user-attachments/assets/19441e25-8c17-4c2d-b413-46934050935f" />

<img width="1697" height="615" alt="735488344-aa4445f4-68c2-4d57-a2db-06b27897f715" src="https://github.com/user-attachments/assets/c4748180-b5d4-4fad-bb96-ee878ff9a0c4" />

•	Successful ping PC1 → PC4; R2 → PC2<br>

<img width="1716" height="411" alt="735488739-9442077d-ab71-4a1d-9624-f05f6fa8fd82" src="https://github.com/user-attachments/assets/af39ea55-c1d3-4bc2-901d-f42ea60828fb" />

<img width="1297" height="210" alt="735489006-b8fa2014-0a09-4a1e-83c5-f7cc12d94865" src="https://github.com/user-attachments/assets/5f07165b-2b5f-4b48-9c8a-241df42712f0" />

•	Interface up messages after no shutdown on each link <br>

<img width="1578" height="996" alt="735497698-7e48bf1c-b00b-46f3-ae1a-05db9fc34f07" src="https://github.com/user-attachments/assets/72b56e1c-c5cd-466f-ad3a-395ef871be5b" />

<img width="1552" height="657" alt="735494602-8aff0c5d-8927-4fcf-8b96-daa030197561" src="https://github.com/user-attachments/assets/7a3700fa-4892-4887-9fb5-98672d346230" />

________________________________________<br>

# Result
R1 and R2 were configured with correct IPv4 addresses and interface descriptions, links were brought up, routing tables showed connected networks, and end-to-end connectivity between PCs across the WAN link was verified using pings. The configurations were saved to NVRAM for persistence.<br>

