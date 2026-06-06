# NexDrop-Decentralized-Peer-File-Transfer-with-Smart-Contract-Verification
•Built a browser-based peer-to-peer file transfer system using WebRTC DataChannels, eliminating central server dependency for file transmission
•Integrated Ethereum smart contracts to record tamper-proof transfer receipts storing file hash, sender, receiver, and timestamp on-chain
•Implemented AES-256 end-to-end encryption for all file transfers with decryption keys exchanged securely via smart contract events
•Developed a Node.js WebRTC signaling server to bootstrap peer discovery and establish direct browser-to-browser connections
•Enabled Metamask wallet-based authentication for room creation and access control, replacing traditional link-based identity
•Designed file integrity verification using SHA-256 hashing cross-validated against on-chain stored hash post-transfer
<div align="center">

# ⬡ NexDrop — Decentralized P2P File Transfer

> Browser-based peer-to-peer file transfer with AES-256 encryption, Ethereum smart contract receipts, and SHA-256 integrity verification. No central server. No trust required.

![WebRTC](https://img.shields.io/badge/WebRTC-P2P-378ADD?style=for-the-badge)
![AES-256](https://img.shields.io/badge/Encryption-AES--256--GCM-3C3489?style=for-the-badge)
![Ethereum](https://img.shields.io/badge/Blockchain-Ethereum-633806?style=for-the-badge&logo=ethereum&logoColor=white)
![Node.js](https://img.shields.io/badge/Signaling-Node.js-085041?style=for-the-badge&logo=nodedotjs&logoColor=white)

</div>

---

## ✨ Features

- **WebRTC DataChannels** — direct browser-to-browser transfer, no server relay
- **AES-256-GCM encryption** — every file encrypted before leaving your browser
- **Ethereum smart contracts** — tamper-proof receipts: file hash, sender, receiver, timestamp
- **SHA-256 integrity** — file hash verified on receiver side after decryption
- **Metamask authentication** — wallet-based identity, no passwords
- **Node.js signaling server** — bootstraps peer discovery only (no file data passes through)

---

## 🏗️ Architecture

```
Sender Browser                    Receiver Browser
      │                                  │
      │──── WebRTC Offer ──────────────▶│
      │◀─── WebRTC Answer ──────────────│
      │                                  │
      │  Direct P2P DataChannel (DTLS)  │
      │◀────────────────────────────────▶│
      │                                  │
[AES-256 Encrypt]             [AES-256 Decrypt]
[SHA-256 Hash]                [SHA-256 Verify]
      │                                  │
      └──── Ethereum Smart Contract ─────┘
              (receipt on-chain)

Node.js Signaling Server (offer/answer/ICE only)
```

---

## 🚀 How to Run

### 1. Clone the repo
```bash
git clone https://github.com/sanjay10code/NexDrop
cd NexDrop/nexdrop
```

### 2. Fix PowerShell execution policy (Windows only)
```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

### 3. Start the signaling server
```bash
cd signaling-server
npm install
node server.js
```
You should see:
```
NexDrop signaling server running on port 3001
```
Keep this terminal open.

### 4. Open the frontend
Go to the `frontend/` folder and double-click **`index.html`**

Or serve it:
```bash
cd frontend
npx serve .
```
Open `http://localhost:3000`

### 5. Test P2P transfer
1. Open `index.html` in **two browser tabs**
2. Click **Connect Wallet** (Metamask) or continue in demo mode
3. Tab 1 → **Send File** → **Create Room** → copy the Room ID
4. Tab 2 → **Receive File** → paste Room ID → **Join Room**
5. Tab 1 → select a file → **Encrypt & Send**
6. File transfers encrypted directly between tabs ✓

---

## 📁 Project Structure

```
nexdrop/
├── frontend/
│   └── index.html          # Full frontend — WebRTC, AES-256, Metamask UI
├── signaling-server/
│   ├── server.js           # Socket.IO signaling server
│   └── package.json
├── contracts/
│   └── NexDrop.sol         # Solidity smart contract
└── README.md
```

---

## 🔐 Security Model

| Layer | Implementation |
|-------|----------------|
| Transport | WebRTC DTLS (built-in) |
| File encryption | AES-256-GCM (Web Crypto API) |
| Key exchange | Smart contract events |
| Identity | Metamask wallet signature |
| Integrity | SHA-256 cross-validated on-chain |
| Receipt | Ethereum immutable ledger |

---

## 🛠️ Tech Stack

![JavaScript](https://img.shields.io/badge/JavaScript-0C447C?style=for-the-badge&logo=javascript&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-378ADD?style=for-the-badge)
![Node.js](https://img.shields.io/badge/Node.js-085041?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-085041?style=for-the-badge&logo=socketdotio&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-633806?style=for-the-badge&logo=solidity&logoColor=white)
![Ethereum](https://img.shields.io/badge/Ethereum-633806?style=for-the-badge&logo=ethereum&logoColor=white)
![Web Crypto](https://img.shields.io/badge/Web_Crypto_API-3C3489?style=for-the-badge)
