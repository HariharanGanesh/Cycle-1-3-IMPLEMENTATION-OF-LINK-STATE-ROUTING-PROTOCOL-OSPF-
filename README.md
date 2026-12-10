# Cycle-1-3-IMPLEMENTATION-OF-LINK-STATE-ROUTING-PROTOCOL-OSPF-
# 🧪 IMPLEMENTATION OF LINK STATE ROUTING PROTOCOL (OSPF)
📅 DATE: 10/12/2026

## 🎯 AIM
To connect computers in multiple networks using Open Shortest Path First (OSPF) Routing Protocol and to verify the connectivity between computers.

---

## 🛠️ EQUIPMENTS REQUIRED

| S.No | Name              | Quantity |
|------|-------------------|----------|
| 1    | Desktop Computer  | 4        |
| 2    | Cisco 1800 Router | 2        |
| 3    | DCE-DTE Cable     | 1        |
| 4    | Cisco 2900 Switch | 2        |
| 5    | CAT 6 Patch Cable | 6        |
| 6    | Console Cable     | 2        |

---

## 🌐 IP ASSIGNMENT

| Name                    | IP Address    | Subnet Mask   | Network     | Class | Gateway       |
|-------------------------|---------------|---------------|-------------|-------|---------------|
| PC0                     | 192.168.0.1   | 255.255.255.0 | 192.168.0.0 | C     | 192.168.0.200 |
| PC1                     | 192.168.0.2   | 255.255.255.0 | 192.168.0.0 | C     | 192.168.0.200 |
| PC2                     | 192.168.2.1   | 255.255.255.0 | 192.168.2.0 | C     | 192.168.2.200 |
| PC3                     | 192.168.2.2   | 255.255.255.0 | 192.168.2.0 | C     | 192.168.2.200 |
| Delhi FastEthernet0/0   | 192.168.0.200 | 255.255.255.0 | 192.168.0.0 | C     | —             |
| Delhi Serial0/0/0       | 192.168.1.1   | 255.255.255.0 | 192.168.1.0 | C     | —             |
| Chennai FastEthernet0/0 | 192.168.2.200 | 255.255.255.0 | 192.168.2.0 | C     | —             |
| Chennai Serial0/0/0     | 192.168.1.2   | 255.255.255.0 | 192.168.1.0 | C     | —             |

> Packet Tracer Simulation File: [`expt3_ospf.pkt`](./expt3_ospf.pkt)

---

## 🗺️ NETWORK DIAGRAM

---
<img width="919" height="378" alt="image" src="https://github.com/user-attachments/assets/ca993ef1-ac39-413a-a79b-bd26f9cc0615" />

## 🧭 PROCEDURE

1. Open Cisco Packet Tracer software.  
2. Drag two 2950 switches, two Cisco 1841 routers (with HWIC-2T serial cards), and four PC terminals into the workspace.  
3. Connect all devices using Straight-Through and Serial DCE-DTE cables as per the network diagram.  
4. Configure IP addresses and gateways for all PCs.  
5. Configure Delhi router IP addresses (`FastEthernet0/0` and `Serial0/0/0`), save configuration, and restart.  
6. Configure Chennai router IP addresses (`FastEthernet0/0` and `Serial0/0/0`), save configuration, and restart.  
7. Check connectivity between computers in the same network.  
8. Configure OSPF (`router ospf 1`) on Delhi router and save configuration.  
9. Configure OSPF (`router ospf 1`) on Chennai router and save configuration.  
10. Verify connectivity between PCs in different networks using the `ping` command.  
11. Check routing tables using `show ip route` on both routers.

---

## 🔧 ROUTER CONFIGURATION

### Router0 (Delhi)

```bash
Router> enable
Router# configure terminal
Router(config)# hostname Delhi
Delhi(config)# interface FastEthernet0/0
Delhi(config-if)# ip address 192.168.0.200 255.255.255.0
Delhi(config-if)# no shutdown
Delhi(config-if)# exit
Delhi(config)# interface Serial0/0/0
Delhi(config-if)# ip address 192.168.1.1 255.255.255.0
Delhi(config-if)# clock rate 64000
Delhi(config-if)# no shutdown
Delhi(config-if)# exit
Delhi(config)# router ospf 1
Delhi(config-router)# router-id 1.1.1.1
Delhi(config-router)# network 192.168.0.0 0.0.0.255 area 0
Delhi(config-router)# network 192.168.1.0 0.0.0.255 area 0
Delhi(config-router)# end
Delhi# write memory
```

### Router1 (Chennai)

```bash
Router> enable
Router# configure terminal
Router(config)# hostname Chennai
Chennai(config)# interface FastEthernet0/0
Chennai(config-if)# ip address 192.168.2.200 255.255.255.0
Chennai(config-if)# no shutdown
Chennai(config-if)# exit
Chennai(config)# interface Serial0/0/0
Chennai(config-if)# ip address 192.168.1.2 255.255.255.0
Chennai(config-if)# no shutdown
Chennai(config-if)# exit
Chennai(config)# router ospf 1
Chennai(config-router)# router-id 2.2.2.2
Chennai(config-router)# network 192.168.1.0 0.0.0.255 area 0
Chennai(config-router)# network 192.168.2.0 0.0.0.255 area 0
Chennai(config-router)# end
Chennai# write memory
```

---

## 🔍 VERIFICATION

Check OSPF Neighbors:
```bash
Delhi# show ip ospf neighbor
Chennai# show ip ospf neighbor
```

Check Routing Table:
```bash
Delhi# show ip route
Chennai# show ip route
```

## 📤 OUTPUT
---
<img width="841" height="1013" alt="image" src="https://github.com/user-attachments/assets/54e37780-24ab-404b-bcdf-566a194afcb9" />

## 📝 RESULT
Thus, the computers in multiple networks using Open Shortest Path First (OSPF) Routing Protocol are successfully connected and the connectivity between them is verified.
