# 💳 UPI MeshPay - Offline UPI Payment Simulation

A Spring Boot-based proof-of-concept that demonstrates how UPI-style payments can be securely transmitted **without internet connectivity** using a simulated mesh network.

Instead of requiring an active internet connection, encrypted payment packets are forwarded between nearby virtual devices until a bridge device regains connectivity and uploads them to the backend for secure settlement.

This project demonstrates concepts such as **mesh networking, hybrid encryption, deferred settlement, idempotent transaction processing, and secure backend architecture**.

---

## 📌 Problem Statement

Traditional UPI payments require an active internet connection to communicate with banking servers. In situations like:

- Underground metro stations
- Basements
- Rural areas with poor connectivity
- Disaster recovery zones

digital payments fail because the sender cannot reach the bank server.

This project proposes an alternative approach where payment requests are securely carried through nearby devices until any device reconnects to the internet.

---

## 🚀 Solution

Instead of immediately contacting the banking server:

1. The sender creates a payment request.
2. The payment is encrypted using Hybrid Cryptography.
3. The encrypted packet is shared with nearby devices through a simulated mesh network.
4. Multiple devices relay the packet without knowing its contents.
5. When a bridge device regains internet connectivity, it uploads the packet to the backend.
6. The backend validates, decrypts, verifies duplicates, and settles the transaction.

This demonstrates a secure **Store → Forward → Settle** workflow.

---

# 🏗️ System Architecture

```
Sender Phone
      │
      ▼
Create Payment
      │
      ▼
Encrypt Payment
      │
      ▼
Mesh Network
(Virtual Devices)
      │
      ▼
Bridge Node
(Internet Available)
      │
      ▼
Spring Boot Backend
      │
      ▼
Validation
      │
      ▼
Settlement
      │
      ▼
Transaction Ledger
```

---

# ✨ Features

- Secure Offline Payment Simulation
- Mesh Network Packet Routing
- Deferred Transaction Settlement
- Hybrid RSA + AES Encryption
- SHA-256 Packet Hashing
- Duplicate Transaction Prevention (Idempotency)
- Replay Attack Protection
- Interactive Dashboard
- H2 In-Memory Database
- REST APIs
- Concurrency Handling
- Spring Boot Backend

---

# 🛠️ Technologies Used

### Backend

- Java 17
- Spring Boot
- Spring Data JPA
- Maven

### Database

- H2 In-Memory Database

### Security

- RSA-2048
- AES-256 GCM
- SHA-256 Hashing

### Build Tool

- Maven Wrapper

### Testing

- JUnit

---

# 📂 Project Structure

```
src
 ├── controller
 │      REST APIs
 │
 ├── service
 │      Business Logic
 │
 ├── crypto
 │      Encryption & Decryption
 │
 ├── model
 │      Entities & DTOs
 │
 ├── config
 │      Spring Configuration
 │
 └── resources
        Dashboard
        Properties
```

---

# 🔄 Project Workflow

### Step 1

User creates a payment.

↓

### Step 2

Backend creates a Payment Instruction.

↓

### Step 3

Payment data is encrypted using Hybrid Cryptography.

↓

### Step 4

Encrypted data is wrapped into a Mesh Packet.

↓

### Step 5

The packet is forwarded between virtual devices.

↓

### Step 6

A Bridge Node reconnects to the internet.

↓

### Step 7

The packet is uploaded to the backend.

↓

### Step 8

Backend performs:

- Hash Generation
- Duplicate Detection
- Decryption
- Freshness Verification
- Settlement

↓

### Step 9

Balances are updated.

↓

### Step 10

Transaction is stored in the ledger.

---

# 🔐 Security Features

## Hybrid Encryption

The payment payload is encrypted using:

- RSA-2048
- AES-256 GCM

Only the backend possesses the private key required to decrypt the payment.

---

## Packet Integrity

AES-GCM ensures that any modification to the packet is detected immediately.

Tampered packets are rejected before processing.

---

## Duplicate Prevention

Each encrypted packet is hashed using SHA-256.

Before processing:

- If the hash is new → Process transaction.
- If the hash already exists → Ignore duplicate.

This guarantees **exactly-once transaction settlement**.

---

## Replay Protection

Every payment contains:

- Timestamp
- Unique Nonce (UUID)

Old or replayed packets are automatically rejected.

---

# 🌐 REST API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | / | Dashboard |
| GET | /api/accounts | View Accounts |
| GET | /api/transactions | Transaction History |
| POST | /api/demo/send | Create Payment |
| POST | /api/mesh/gossip | Run Gossip Round |
| POST | /api/mesh/flush | Upload Bridge Packets |
| POST | /api/mesh/reset | Reset Mesh |
| POST | /api/bridge/ingest | Backend Settlement |

---

# ▶️ Getting Started

## Clone Repository

```bash
git clone https://github.com/yourusername/UPI-MeshPay.git
```

## Navigate to Project

```bash
cd UPI-MeshPay
```

## Run Application

Windows

```bash
.\mvnw.cmd spring-boot:run
```

Linux / macOS

```bash
./mvnw spring-boot:run
```

---

# 📊 Dashboard

Open:

```
http://localhost:8080
```

Use the dashboard to:

- Create payment
- Inject payment into mesh
- Run gossip rounds
- Upload through bridge node
- Observe balances
- View transaction history

---

# 💡 Key Concepts Demonstrated

- Offline Digital Payments
- Mesh Networking
- Deferred Settlement
- Hybrid Cryptography
- Secure Packet Transmission
- Spring Boot REST APIs
- Concurrency Handling
- Idempotent Transactions
- Transaction Integrity
- Distributed System Design

---

# 🚧 Current Limitations

This project is a proof-of-concept and does not replace real UPI infrastructure.

Current limitations include:

- Simulated mesh network instead of real Bluetooth communication
- In-memory H2 database
- No real bank integration
- No real user authentication
- No production-grade key management
- No NPCI connectivity

---

# 📈 Future Enhancements

- Real Bluetooth Low Energy (BLE) communication
- Android mobile application
- PostgreSQL integration
- Redis-based idempotency cache
- JWT authentication
- Docker deployment
- Cloud deployment (AWS/Azure)
- Real payment gateway integration

---
