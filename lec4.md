# Lecture 4 – Computer Networks

## 📌 Topics Covered
- Socket programming (advanced)
- Asynchronous data transfer
- Supporting multiple clients
- Device drivers
- Network Interface Card (NIC)

---

## 1. ⚙️ TCP Socket Programming (Review)

### Server Side
```c
bind(socket, address, addr_len);    // Attach IP + Port
listen(socket, backlog);            // Wait for clients
accept(socket, address, addr_len);  // Accept client connection
```

### Client Side
```c
connect(socket, address, addr_len); // Request connection
```

### Data Transfer
```c
send(socket, message, len, flags);  // Send data
recv(socket, buffer, len, flags);   // Receive data
```

✔ Reliable, ordered, no loss (TCP features).  
👉 Analogy: **Phone call** → both sides connect first, then talk reliably.

---

## 2. 🔄 Asynchronous Data Transfer

- **Blocking I/O:** `recv()` waits until data arrives.
- **Non-blocking I/O:** `recv()` returns immediately (may return nothing).
  - Disadvantage: **polling** (CPU keeps checking).

### select() System Call

```c
int select(int nfds, fd_set *readfds, fd_set *writefds, 
           fd_set *exceptfds, struct timeval *timeout);
```

- Monitors multiple sockets.
- Tells you which sockets are **ready** for read/write.
- Avoids wasteful polling.

👉 **Analogy:**
- Blocking = staring at the door until delivery.
- Non-blocking = keep opening the door every minute.
- `select()` = ask guard to notify you when delivery arrives.

---

## 3. 👥 Supporting Multiple Clients

Ways to handle multiple connections:

1. **Threads:** one thread per client (parallel, but resource-heavy).
2. **select()/poll()/epoll():** one thread can monitor many sockets.

✔ Modern servers prefer **epoll** (Linux) or **kqueue** (BSD).

---

## 4. 🖥️ Sockets in Software Stack

- **App Developer controls:** Application + Socket API.
- **OS controls:** Transport, Network, Link, Physical layers.
- **Socket = bridge** between application and the Internet.

---

## 5. 🖧 Device Drivers

- **Device driver:** Software that communicates with hardware.
- For networking: driver ↔ **NIC (Network Interface Card)**.
- Examples: Intel NIC drivers (`e1000`, `ixgbe`).
- Operates at the **Link Layer** (Ethernet frames).

👉 Analogy: Driver = **clerk/translator** between OS and NIC.

---

## 6. 💳 Network Interface Card (NIC)

### Responsibilities
- **Transmit:** Move packets from host memory → network cable/wireless.
- **Receive:** Move packets from network → host memory.

### Communication with Driver
- **Port I/O / MMIO:** NIC registers mapped into memory → driver writes commands.
- **DMA (Direct Memory Access):** NIC reads/writes directly to RAM (CPU not involved).
- **Interrupts:** NIC signals CPU → "new packet arrived."
- **Polling:** CPU keeps checking NIC (inefficient).

👉 **Analogy:**
- DMA = delivery truck goes directly to warehouse without asking manager (CPU).
- Interrupt = doorbell rings when guest arrives.
- Polling = you keep opening door every 2 minutes.

---

## 7. 📦 Descriptor Rings (NIC's Queues)

NIC uses two **circular queues**:

### 1. Receive Descriptor Ring (incoming packets)
- Driver allocates empty buffers in memory.
- NIC fills them with arriving packets (via DMA).
- NIC updates **RDH** (Receive Descriptor Head).
- Driver collects packets, refills buffers, updates **RDT** (Receive Descriptor Tail).

👉 Analogy: Circle of mailboxes. NIC = postman filling them. Driver = clerk emptying & refilling.

### 2. Transmit Descriptor Ring (outgoing packets)
- Driver fills a descriptor with packet location in memory.
- Updates **TDT** (Transmit Descriptor Tail).
- NIC picks packets, sends them, updates **TDH** (Transmit Descriptor Head).
- Driver frees memory afterwards.

👉 Analogy: Conveyor belt. Driver loads parcels → NIC delivers them.

---

## 8. 🛠️ Example NIC Driver Functions

- **Transmit:**  
  `e1000_xmit_frame` → fills TX descriptors, updates TDT.
- **Receive:**  
  `e1000_receive_skb` → wraps packet in Linux **socket buffer (skb)** and passes it up.
- **Interrupt Handling:**  
  `e1000_clean_tx_irq` → frees resources after TX complete.

---

## 9. 📂 What is an skb?

- In Linux, each packet is stored in a structure called **`sk_buff` (socket buffer)**.
- It contains:
  - Pointer to packet data.
  - Length of packet.
  - Metadata (protocol headers, checksums, etc.).
- Used by both **kernel** and **drivers**.

👉 Analogy: **skb = a folder that contains the letter (packet) + delivery instructions**.  
This keeps packets organized as they move from App → OS → Driver → NIC.

---

## 10. 📊 ASCII Diagram – Packet Journey

```
App (send "Hello")
   ↓ system call
OS (TCP/IP/Ethernet headers)
   ↓ stored in skb
Driver (e1000_xmit_frame)
   ↓ fills TX ring descriptor
NIC (DMA fetches packet)
   ↓ sends on wire
Remote Host
```

---

## 11. 🖼️ Mermaid Diagram – NIC Rings

```mermaid
flowchart LR
    subgraph Transmit Path
      D[Driver] -->|fill descriptor| TXR[TX Ring]
      TXR -->|DMA fetch| NIC[NIC Hardware]
      NIC --> Net[Network Cable]
    end

    subgraph Receive Path
      Net --> NIC2[NIC Hardware]
      NIC2 -->|DMA write| RXR[RX Ring]
      RXR -->|interrupt| D2[Driver]
      D2 --> OS[OS Stack - skb]
    end
```

---

## 12. 🎯 Q&A / Flashcards

<details>
<summary><strong>Q1:</strong> What does <code>select()</code> do?</summary>

Monitors multiple sockets to check which are ready for read/write, avoiding CPU waste.
</details>

<details>
<summary><strong>Q2:</strong> How does a driver communicate with the NIC?</summary>

Using MMIO/Port I/O registers, DMA, interrupts, and descriptor rings.
</details>

<details>
<summary><strong>Q3:</strong> What is the difference between interrupts and polling?</summary>

- **Interrupt:** NIC notifies CPU when event occurs (efficient)
- **Polling:** CPU keeps checking NIC (inefficient)
</details>

<details>
<summary><strong>Q4:</strong> What is DMA in networking?</summary>

Direct Memory Access: NIC reads/writes directly to RAM without CPU involvement.
</details>

<details>
<summary><strong>Q5:</strong> What are descriptor rings?</summary>

Circular queues of metadata (descriptors) in NIC used to track incoming and outgoing packet buffers.
</details>

<details>
<summary><strong>Q6:</strong> Difference between RDH/RDT and TDH/TDT?</summary>

- **RDH/RDT:** head/tail for receive ring
- **TDH/TDT:** head/tail for transmit ring
</details>

<details>
<summary><strong>Q7:</strong> What is <code>skb</code> in Linux?</summary>

`sk_buff` (socket buffer) is a structure wrapping a packet + metadata in the kernel.
</details>

<details>
<summary><strong>Q8:</strong> How does OS actually send a packet?</summary>

App calls `send()` → OS wraps data into skb → Driver fills TX descriptor → NIC DMA fetch → packet sent.
</details>

---

## ✅ Summary

- **Sockets:** endpoints for reliable (TCP) or fast (UDP) communication.
- **Asynchronous I/O:** `select()` helps avoid polling; supports multiple clients.
- **Device Driver:** talks to NIC, manages packet flow at Link Layer.
- **NIC:** moves packets using DMA, interrupts, descriptor rings.
- **Descriptor Rings:**
  - RX ring = incoming packets (mailboxes).
  - TX ring = outgoing packets (conveyor belt).
- **skb:** Linux structure wrapping packets with metadata for easy handling.

👉 **Complete Flow:** App → OS (skb) → Driver → NIC → Network → Remote host.
