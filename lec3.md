# Lecture 3 – Computer Networks

## 📌 Topics Covered
- Protocol layers
- Network security
- Socket programming
- Device drivers

---

## 1. 🌐 Protocols
- **Definition:** A protocol is a set of rules that define how two or more entities communicate.  
- **Example:** Handshake protocol  
  - Client → Server: "hello"  
  - Server → Client: "hello"  
  - Client → Server: "I received your hello"  

---

## 2. 🏗️ Protocol Layers (Internet Protocol Stack)
The Internet follows a **layered architecture**:

1. **Application Layer**  
   - Provides services to users (apps).  
   - Protocols:  
     - **HTTP** → web browsing  
     - **SMTP** → email  
     - **FTP** → file transfer  
     - **DNS** → domain name → IP address  
   - Data unit: **Message**

2. **Transport Layer**  
   - Provides communication between processes.  
   - Protocols:  
     - **TCP (Transmission Control Protocol):**  
       - Reliable delivery (handles packet loss, corruption, reordering)  
       - Flow control (prevents fast sender from overwhelming slow receiver)  
       - Congestion control (avoids flooding the network)  
     - **UDP (User Datagram Protocol):**  
       - Connectionless, faster, less overhead  
       - Packets independent, may be lost/out of order  
   - Data unit: **Segment**

3. **Network Layer**  
   - Responsible for **logical addressing** and **routing**.  
   - Protocol: **IP (Internet Protocol)**  
   - Adds source & destination IP address.  
   - Data unit: **Datagram**

4. **Link Layer**  
   - Communication between directly connected nodes (1 hop).  
   - Depends on link type (Ethernet, Wi-Fi, etc.)  
   - Data unit: **Frame**

5. **Physical Layer**  
   - Transfers **bits (0/1)** over medium (copper, fiber, radio).

---

## 3. 📦 Encapsulation
- As data moves **down the layers**, each layer adds its **own header**.  
- At the receiver, headers are removed as data moves **up the layers**.  

**Data unit names at each layer:**  
- Application → **Message**  
- Transport → **Segment**  
- Network → **Datagram**  
- Link → **Frame**  
- Physical → **Bits**

👉 Analogy: Wrapping a gift box with multiple layers of wrapping paper.  

---

## 4. 🖥️ Network Devices

- **NIC (Network Interface Card):**  
  - Hardware that connects device to a network.  
  - Checks **MAC address** before accepting packets.  

- **MAC Address (Media Access Control):**  
  - Hardware ID (unique per NIC).  
  - Example: `3A:92:4F:56:1B:8C`.  
  - Used for **local delivery** (within a LAN).

- **IP Address:**  
  - Logical address (assigned by ISP).  
  - Example: `192.168.1.5` (private) or `142.250.183.238` (public).  
  - Used for **global delivery** across networks.  

- **Port Number:**  
  - Identifies the **application** on a host.  
  - Example:  
    - HTTP → 80  
    - HTTPS → 443  
    - SMTP → 25  
  - Analogy: IP = building address, Port = room number.

- **Switch:**  
  - Forwards packets based on **MAC address** (link layer).  
  - Used inside local networks (LANs).  

- **Router:**  
  - Forwards packets based on **IP address** (network layer).  
  - Connects different networks together.  
  - Works like a **traffic cop** at intersections.

- **ISP (Internet Service Provider):**  
  - Connects you to the Internet backbone.  
  - Works like the **post office system**, forwarding your packets globally.

---

## 5. 🔒 Network Security

### Early Internet
- Assumed **trust** between users.  
- No authentication by default.  

### Modern Internet
- Users, hardware, software, and channels may be untrusted.  
- Security issues:  
  - **Malware:** viruses, worms, spyware → steal data, delete files, create botnets.  
  - **DoS Attack:** flooding a server with fake requests.  
  - **DDoS Attack:** multiple attackers flood a server simultaneously.  
  - **Packet Sniffing:** capturing passing traffic on a shared medium.  
  - **Masquerading:** pretending to be someone else (fake IP address).  

---

## 6. 📱 Application Layer in Detail
- Applications = processes running on hosts.  
- Each host identified by **IP address**.  
- Each app identified by **(IP address + Port number)**.  
- Application layer protocols define **how apps talk to each other** (e.g., web browser ↔ web server).

---

## 7. ⚙️ Socket Programming

### Socket
- A **socket** is an endpoint for communication.  
- Created using system call:  
  ```c
  int socket(int domain, int type, int protocol);
  ```

- Arguments:
  - **Domain:** PF_INET (IPv4), PF_UNIX, PF_PACKET
  - **Type:**
    - SOCK_STREAM (TCP)
    - SOCK_DGRAM (UDP)
    - SOCK_RAW (raw Ethernet)
  - **Protocol:** IPPROTO_TCP, IPPROTO_UDP, IPPROTO_ICMP

---

### TCP (Connection-Oriented)

**Server Side:**
```c
bind(socket, address, addr_len);    // Attach IP + Port
listen(socket, backlog);            // Wait for clients
accept(socket, address, addr_len);  // Accept client connection
```

**Client Side:**
```c
connect(socket, address, addr_len); // Request connection
```

**Data Transfer:**
```c
send(socket, message, len, flags);
recv(socket, buffer, len, flags);
```

- Reliable, ordered, no loss.
- Applications: web, email, file transfer.

---

### UDP (Connectionless)

- No handshake, faster but unreliable.
- Data sent directly with `sendto()` and `recvfrom()`.
- Applications: video calls, gaming, live streaming.

```c
sendto(sock, buf, len, flags, dest_addr, addrlen);
recvfrom(sock, buf, len, flags, src_addr, addrlen);
```

---

## 8. ⚖️ TCP vs UDP

| Feature     | TCP (SOCK_STREAM)         | UDP (SOCK_DGRAM)          |
|-------------|---------------------------|---------------------------|
| Connection  | Connection-oriented       | Connectionless            |
| Reliability | Reliable (ack, retransmit)| Unreliable (loss possible)|
| Order       | In-order delivery         | Out-of-order possible     |
| Overhead    | High                      | Low                       |
| Use Cases   | Web, Email, File transfer | Games, Streaming, VoIP    |

👉 **Analogy:**
- **TCP = WhatsApp message** (you know if delivered, in correct order).
- **UDP = Shouting across street** (quick, but may be missed/jumbled).

---

## 9. 📊 ASCII Diagram – Data Flow

```
Application   --->   Transport   --->   Network   --->   Link   --->   Physical
  (Message)          (Segment)         (Datagram)       (Frame)       (Bits)
```

**Encapsulation at sender:** Add headers  
**Decapsulation at receiver:** Remove headers

---

## 10. 🖼️ Mermaid Diagram – Packet Journey

```mermaid
flowchart LR
    A[Alice's Laptop] -- Frames --> R[Home Router]
    R -- Packets --> I[ISP]
    I -- Datagrams --> B[Backbone Routers]
    B -- Packets --> S[Netflix/YouTube Server Router]
    S -- Frames --> N[Server NIC]
    N -- Passes Data --> APP[Application Process]

    subgraph Alice Device
      A
    end
    subgraph Internet
      R --> I --> B --> S
    end
    subgraph Server
      N --> APP
    end
```

---

## ✅ Summary

- Internet uses **layers** (Application → Transport → Network → Link → Physical).
- **Encapsulation** adds headers at each layer; receiver strips them.
- **NIC & MAC** handle local delivery, **IP** handles global delivery, **Port** identifies applications.
- **Routers & ISPs** forward packets globally, **Switches** handle local traffic.
- **Security** is vital: malware, DoS, sniffing, masquerading.
- **Sockets** are the programming interface for apps (TCP reliable vs UDP fast).

---

## 🧠 Quick Review Questions

<details>
<summary>What are the 5 layers of the Internet Protocol Stack?</summary>

1. **Application Layer** (Message)
2. **Transport Layer** (Segment) 
3. **Network Layer** (Datagram)
4. **Link Layer** (Frame)
5. **Physical Layer** (Bits)
</details>

<details>
<summary>What's the difference between TCP and UDP?</summary>

- **TCP:** Connection-oriented, reliable, ordered, higher overhead
- **UDP:** Connectionless, unreliable but faster, lower overhead
</details>

<details>
<summary>What do MAC address, IP address, and Port number identify?</summary>

- **MAC Address:** Hardware/NIC (local delivery)
- **IP Address:** Host/device (global delivery)  
- **Port Number:** Application/process on the host
</details
