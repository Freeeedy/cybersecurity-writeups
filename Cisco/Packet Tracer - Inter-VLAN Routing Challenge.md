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

## Configuration:

To complete the first step, we need to assign IP addresses on R1 and S1 to the subinterfaces from the Addressing Table. But first we need to actually create the subinterfaces to configure them.