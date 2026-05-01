# OSI Model

## What is OSI Model?
The OSI (Open Systems Interconnection) Model is a 7-layer model used to understand how data travels in a network.

---

## OSI Layers (Top to Bottom)
1. Application
2. Presentation
3. Session
4. Transport
5. Network
6. Data Link
7. Physical

---

## Layer Functions

### 7. Application Layer
- Provides network access to applications
- Interface between user applications and network
- Example: Web browser, email client

---

### 6. Presentation Layer
- Translates data into standard format
- Handles:
  - Encryption / Decryption
  - Compression
- Ensures sender & receiver understand data

---

### 5. Session Layer
- Establishes, maintains, and ends sessions
- Allows multiple connections at same time
- Keeps communication synchronized

---

### 4. Transport Layer
- Responsible for data transfer
- Splits data into smaller parts

#### Protocols:
- TCP (Transmission Control Protocol)
  - Reliable
  - Connection-based
  - Used for: web pages, file transfer

- UDP (User Datagram Protocol)
  - Fast
  - No connection
  - Used for: streaming, video calls

---

### 3. Network Layer
- Responsible for routing
- Uses IP addresses (Logical addressing)
- Finds best path to destination

---

### 2. Data Link Layer
- Uses MAC address (Physical address)
- Ensures data is not corrupted
- Works with Network Interface Card (NIC)

---

### 1. Physical Layer
- Deals with hardware
- Transmits data as electrical signals
- Converts binary ↔ signals

---

## Mnemonic
Anxious Pale Shakespeare Treated Nervous Drunks Patiently

---

## Key Points
- OSI model has 7 layers
- Data flows from Application → Physical
- Used to understand networking structure

---

## Encapsulation

Encapsulation is the process of adding extra information (headers and trailers) to data as it moves down the OSI layers.

- Each layer adds its own information
- Helps in proper data transmission
- Ensures data reaches the correct destination

### Example:
- Transport Layer → adds protocol info (TCP/UDP)
- Network Layer → adds IP addresses
- Data Link Layer → adds MAC address + error checking

---

## Data Units at Each Layer

As data moves through layers, its name changes:

- Layers 7–5 → Data
- Layer 4 (Transport) → Segment (TCP) / Datagram (UDP)
- Layer 3 (Network) → Packet
- Layer 2 (Data Link) → Frame
- Layer 1 (Physical) → Bits

---

## De-encapsulation

- Reverse process of encapsulation
- Happens at receiver side
- Each layer removes its added information
- Data moves from Physical → Application layer

---

## Why Encapsulation is Important

- Standard method of communication
- Ensures compatibility between devices
- Enables reliable data transmission
- Improves security and error checking

---

## Key Points

- Encapsulation = adding data layer by layer
- De-encapsulation = removing data layer by layer
- Every network device follows this process
