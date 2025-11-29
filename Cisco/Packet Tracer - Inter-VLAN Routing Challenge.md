# Packet Tracer - Inter-VLAN Routing Challenge

**Platform:** Cisco Packet-Tracer

**Category:** Networking

**Date completed:** 11/27/2025

### Scenario:

In this activity, you will demonstrate and reinforce your ability to implement inter-VLAN routing, including IP addresses, VLANs, trunking, and subinterfaces.

### Exact Challenge Instructions:
- Assign IP addresses to R1 and S1 based on the Addressing Table.
- Configure the defaul gateway on S1.
- Create, name, and assign VLANs on S1 based on the VLAN and Post Assignments Table. Ports should be in access mode. Your VLAN names should match the names in the table exactly.
- Configure G0/1 of S1 as a static trunk and assign the native VLAN.
- **All** ports that are not assigned to a VLAN should be disabled.
- Configure inter-VLAN routing on R1 based on the Addressing Table.
- Verify connectivity. R1, S1, and all PCs should be able to ping each other and the server.

**Addressing Table:**

<img width="450" height="200" alt="Image" src="https://github.com/user-attachments/assets/569e7b3d-d927-47e8-9d0f-5a1ad59d783d" />

**VLAN and Port Assignments Table:**

<img width="450" height="120" alt="Image" src="https://github.com/user-attachments/assets/80ffdb45-1e98-4fd3-b657-3a4060a08724" />


**Exact scheme provided by Cisco:**

<img width="450" height="200" alt="Image" src="https://github.com/user-attachments/assets/960a027a-99de-453b-b2b7-43445ea834be" />

## Process:

In the first step, we need to assign IP addresses to R1 (router) and S1 (switch) basend on the provided addressing table. Before configuring anything else, we need to make sure that the interfaces are actually active, so we enable the physical ports with **no shutdown**. After that, we create the subinterfaces on R1 for each VLAN 10,20,30,88, and 99.

Every VLAN needs a gateway, and since the router is responsible for inter-VLAN routing, each subinterface represents one gateway address. To make that work, we need to tag each subinterface with **dot1q encapsulation**, using the correct VLAN ID so the router knows which VLAN belongs to what. Than we can assign the IP addresses from the table.

After that we move on to S1, where we create a interface VLAN 99, so the switch can be accessed remotely for management.


#### R1 - Router Configuration
```
enable
configure terminal

interface gigabitEthernet 0/0
 ip address 172.17.25.2 255.255.255.252
 no shutdown

interface gigabitEthernet 0/1
 no shutdown

interface gigabitEthernet 0/1.10
 encapsulation dot1q 10
 ip address 172.17.10.1 255.255.255.0

interface gigabitEthernet 0/1.20
 encapsulation dot1q 20
 ip address 172.17.20.1 255.255.255.0

interface gigabitEthernet 0/1.30
 encapsulation dot1q 30
 ip address 172.17.30.1 255.255.255.0

interface gigabitEthernet 0/1.88
 encapsulation dot1q 88 native
 ip address 172.17.88.1 255.255.255.0

interface gigabitEthernet 0/1.99
 encapsulation dot1q 99
 ip address 172.17.99.1 255.255.255.0
```
<img width="420" height="100" alt="Image" src="https://github.com/user-attachments/assets/a164b3fb-675f-4c78-b843-9626caa3cd75" />

*R1 subinterfaces configured with IP addresses for each VLAN.*

#### S1 - Switch Configuration
```
enable
configure terminal

interface vlan 99
 ip address 172.17.99.10 255.255.255.0
 no shutdown
```

<img width="284" height="31" alt="Image" src="https://github.com/user-attachments/assets/45fcf579-ae33-446c-a0a2-f5a5e6b71c74" />

*S1 VLAN 99 configured for remote management.*

---

For the next step, we need to set the default gateway on S1. This tells the switch where to send traffic if it need to reach devices outside its own network. Without this the switch can only communicate to devices in the same VLAN.

#### S1 - Switch Configuration
```
ip default-gateway 172.17.99.1
```

---

In the third step, we need to create, name, and assign VLANs based on the VLAN and Post Assignments Table. We name the VLANs so it is easier to keep track, and than we assign the correct ports to each VLAN. We also need to make sure that the ports are in **access mode** because they are connected to end devices, and not network devices. Access mode sets the port to only belong to one VLAN.

#### S1 - Switch Configuration
```
vlan 10
 name Faculty/Staff
vlan 20
 name Students
vlan 30
 name Guest(Default)
vlan 88
 name Native
vlan 99
 name Management

interface range fastEthernet 0/11 - 17
 switchport mode access
 switchport access vlan 10

interface range fastEthernet 0/18 - 24
 switchport mode access
 switchport access vlan 20

interface range fastEthernet 0/6 - 10
 switchport mode access
 switchport access vlan 30
```

<img width="450" height="160" alt="Image" src="https://github.com/user-attachments/assets/a4bdf23c-1a2c-474b-8a35-ae633e8cc351" />

*VLANs created and ports assigned according to the table.*

---

Next, we configure G0/1 of S1 as a **static trunk** and assign the native VLAN. This port connects two network devices (R1 and S1), so it needs to carry traffic for multiple VLANs, not just one like access mode. We assign the **native VLAN** to make sure that untagged traffic is handled correctly.

#### S1 - Switch Configuration
```
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk native vlan 88
 switchport trunk allowed vlan 10,20,30,88,99
```

<img width="380" height="100" alt="Image" src="https://github.com/user-attachments/assets/67fe2f4c-72fb-4be1-b7ce-54365d3945fe" />

*G0/1 configured as a trunk with native VLAN 88.*

---

Now, we need to make sure that all unused ports are administratively **down**. We do that to make the switch more secure and prevent unused ports from being misused.

#### S1 - Switch Configuration
```
interface range f0/1 - 5 , f0/7 - 10, f0/12 - 17, f0/19 - 24 , g0/2
 shutdown
```

<img width="250" height="300" alt="Image" src="https://github.com/user-attachments/assets/54d4f3f2-1c8b-4c8f-82f2-144e7338a97e" />

*Unused ports are administratively down while active ports remain up.*

---

Lastly, we verify the connectivity to make sure R1, S1, and all PCs are able to ping each other and the server. Normally we would have to also set the IP addresses, gateways, and masks on PCs, but that was already done by Cisco. To check connectivity we can either use the command `ping` or use a Packet Tracer feature, activated by pressing the key **P**, and  clicking from one device to another. 

<img width="445" height="80" alt="Image" src="https://github.com/user-attachments/assets/3983aadc-ac7e-4739-8889-f312a6175b3e" />
<img width="445" height="80" alt="Image" src="https://github.com/user-attachments/assets/7a347fe6-0115-4a11-b73f-4464537d8f54" />

<img width="445" height="80" alt="Image" src="https://github.com/user-attachments/assets/c69f6996-e12c-45fa-8b0e-d1962de1e16c" />
<img width="445" height="80" alt="Image" src="https://github.com/user-attachments/assets/53ab3be4-d77e-4336-b471-ff803380fe8d" />

*Connectivity verified: all devices can ping each other successfully.*