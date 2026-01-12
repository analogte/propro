# แผนพัฒนาโปรเจกต์: Decentralized Escrow Service (Trust Wallet)

**Theme:** Blockchain / Smart Contract / Web3
**Core Concept:** "คนกลางดิจิทัล" ที่ใช้ Smart Contract เก็บเงินไว้ จนกว่างานจะเสร็จ เพื่อแก้ปัญหาการโกงออนไลน์

---

## 1. System Architecture (สถาปัตยกรรมระบบ)

### The Vault (Smart Contract)
- **Deposit Function:** ผู้ว่าจ้างฝากเงินเข้า Contract -> เงินถูกล็อก (Locked Funds)
- **Release Function:** ผู้ว่าจ้างกด Approve -> Contract โอนเงินให้ผู้รับจ้าง
- **Refund Function:** ถ้างานไม่เสร็จในเวลาที่กำหนด -> ผู้ว่าจ้างกดขอเงินคืนได้ (ตามเงื่อนไข)

### The Jury (ระบบระงับข้อพิพาท)
- **Dispute Mechanism:** ถ้าผู้ว่าจ้างไม่ยอมจ่าย หรือผู้รับจ้างส่งงานไม่ตรงปก -> เปิดเคส "พิพาท"
- **DAO Voting:** (Advanced) สุ่มเลือก "ลูกขุน" (User ที่มี Reputation สูง) มา 3 คนเพื่อดูหลักฐานและโหวตตัดสิน
- **Evidence Store:** เก็บแชทการคุยงานและไฟล์งานไว้บน IPFS (Decentralized Storage) เพื่อเป็นหลักฐาน

---

## 2. Key Features

- **Hybrid Payment:** รองรับทั้ง Crypto (USDT, ETH) และ Fiat (ตัดบัตรเครดิต -> แปลงเป็น Stablecoin หลังบ้าน)
- **Milestone Payment:** แบ่งจ่ายเป็นงวดๆ ได้ (งวด 1 จ่าย 30%, งานเสร็จจ่าย 70%)

---

## 3. Tech Stack

- **Frontend:** Flutter + **Web3dart** (เชื่อมต่อ Wallet เช่น MetaMask/WalletConnect)
- **Blockchain:** **Ethereum (L2 เช่น Arbitrum/Optimism)** หรือ **Polygon** (ค่าแก๊สถูก)
- **Smart Contract:** **Solidity**
- **Backend:** Supabase (สำหรับเก็บข้อมูล Off-chain เช่น โปรไฟล์ผู้ใช้)

---

## 4. Development Phases

- **Phase 1 (Contract):** เขียนและทดสอบ Smart Contract พื้นฐาน (Deposit/Release)
- **Phase 2 (App):** แอป Flutter ที่เชื่อมต่อ Wallet และสั่งงาน Contract ได้
- **Phase 3 (Fiat Ramp):** ระบบรับชำระเงินบาทแล้วแปลงเป็น Crypto (On-ramp)
