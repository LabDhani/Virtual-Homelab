# Network Fundamentals

- **Badge Earned:** Network Cable
- **Completed Date:** November 28, 2026
- **Key Takeaways:**
  - Reviewed OSI and TCP/IP models, IP addressing, subnetting, and core network protocols (TCP, UDP, ICMP, DNS, HTTP/HTTPS, SSH).
  - Established baseline network behavior knowledge essential for spotting reconnaissance and C2 traffic in Wireshark.
    ![LetsDefend Network Fundamentals Badge](./network-fundamentals/network-fundamentals.png)

---

- **Module Syllabus & Key Technical Concepts:**

1. **Types of Networks:** Classified network architectures by geographical scale from largest to smallest (**WAN > MAN > LAN > PAN**) to understand network perimeter boundaries.
   ![LetsDefend Network Fundamentals](./network-fundamentals/intro.png)
   ![LetsDefend Network Fundamentals](./network-fundamentals/types-of-networks.png)

---

2. **Network Topologies:** Identified physical and logical layouts (**Bus, Star, Ring, Mesh, Tree, and Point-to-Point**) and analyzed single points of failure vs. redundancy.
   ![LetsDefend Network Fundamentals](./network-fundamentals/network-topologies.png)
   ![LetsDefend Network Fundamentals](<./network-fundamentals/network-topologies(1).png>)

---

3. **OSI Reference Model:** Mastered the 7-layer stack from Layer 1 to Layer 7 (**Physical → Data Link → Network → Transport → Session → Presentation → Application**), including Layer 2 error checking/MAC addressing and Layer 7 protocols (`HTTP`, `FTP`, `SMTP`).
   ![LetsDefend Network Fundamentals](./network-fundamentals/osi-model.png)
   ![LetsDefend Network Fundamentals](<./network-fundamentals/osi-model(1).png>)

---

4. **Network Devices:** Differentiated traffic forwarding behaviors between Layer 2 **Switches** (unicast delivery to specific destination ports via MAC tables) and Layer 1 **Hubs** (broadcasting packets to all connected ports—a key security risk for packet sniffing).
   ![LetsDefend Network Fundamentals](./network-fundamentals/network-devices.png)

---

5. **TCP/IP Model:** Mapped the practical 4-layer internet architecture (**Network Access → Internet → Transport → Application**) used in real-world packet inspection.
   ![LetsDefend Network Fundamentals](./network-fundamentals/tcp-ip-model.png)

---

6. **IP Addressing Mechanism & Subnetting:** Practiced binary-to-decimal IP conversion (`10101100.00010000.00001100.00000001` = `172.16.12.1`, Class B) and determined same-subnet host membership using `/24` (`255.255.255.0`) subnet masks (e.g., grouping `192.168.4.3` and `192.168.4.7` within `192.168.4.0/24`).
   ![LetsDefend Network Fundamentals](./network-fundamentals/ip-address.png)

---

7. **Network Address Translation (NAT):** Understood private-to-public IP translation mechanisms critical for tracing internal vs. external traffic in SOC logs.

- **SOC Relevance:**
  - Directly supports packet capture inspection in **Wireshark**, firewall rule verification (**UFW**), and identifying lateral movement or sniffing anomalies across network segments.
