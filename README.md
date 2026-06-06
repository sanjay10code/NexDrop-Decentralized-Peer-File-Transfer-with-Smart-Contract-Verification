# NexDrop-Decentralized-Peer-File-Transfer-with-Smart-Contract-Verification
•Built a browser-based peer-to-peer file transfer system using WebRTC DataChannels, eliminating central server dependency for file transmission
•Integrated Ethereum smart contracts to record tamper-proof transfer receipts storing file hash, sender, receiver, and timestamp on-chain
•Implemented AES-256 end-to-end encryption for all file transfers with decryption keys exchanged securely via smart contract events
•Developed a Node.js WebRTC signaling server to bootstrap peer discovery and establish direct browser-to-browser connections
•Enabled Metamask wallet-based authentication for room creation and access control, replacing traditional link-based identity
•Designed file integrity verification using SHA-256 hashing cross-validated against on-chain stored hash post-transfer
