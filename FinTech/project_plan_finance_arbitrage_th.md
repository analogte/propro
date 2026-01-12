# แผนพัฒนาโปรเจกต์: Algorithmic Arbitrage Bot (The Gap Hunter)

**Theme:** High-Frequency Trading / Algorithms / Crypto
**Core Concept:** บอทอัจฉริยะที่คอยสแกนหา "ส่วนต่างราคา" ของสินทรัพย์เดียวกันในตลาดต่างๆ เพื่อทำกำไรโดยไร้ความเสี่ยง (Risk-free Profit)

---

## 1. System Architecture (สถาปัตยกรรมระบบ)

### The Watchtower (ระบบเฝ้าระวัง)
- **Multi-Exchange Connector:** เชื่อมต่อ WebSocket API ของ Exchange 5-10 แห่ง (Binance, OKX, Bitkub, Kraken, KuCoin) พร้อมกัน
- **Normalization:** แปลงรูปแบบข้อมูลราคา (Order Book) ของแต่ละที่ให้เป็น Format เดียวกัน เพื่อเปรียบเทียบได้ทันที
- **Latency Check:** วัดความเร็ว Ping ตลอดเวลา เพราะความช้าแค่ 100ms ก็ทำให้พลาดโอกาสได้

### The Brain (อัลกอริทึมคำนวณ)
- **Spread Opportunity:** คำนวณ `(Price_Exchange_A - Price_Exchange_B) - (Fees + TransferCost)`
- **Gas/Fee Estimator:** คำนวณค่าธรรมเนียมธุรกรรมแบบ Real-time (ถ้าค่าแก๊สแพง กำไรอาจหายหมด)
- **Triangular Arbitrage:** คำนวณแบบ 3 ขา (เช่น THB -> BTC -> USDT -> THB) ใน Exchange เดียวกัน

---

## 2. Key Features

- **Paper Trading Mode:** ทดสอบรันบอทด้วยเงินปลอมเพื่อดู Win Rate ก่อนลงเงินจริง
- **Telegram Alert:** แจ้งเตือนทันทีที่เจอ Gap ใหญ่ๆ เข้ามือถือ
- **Auto-Execution:** (Advanced) ตั้งค่าให้บอทเทรดเองทันทีถ้ากำไร > 0.5%

---

## 3. Tech Stack (Hardcore)

- **Language:** **Go (Golang)** หรือ **Rust** (จำเป็นมาก เพราะต้องการความเร็วระดับ Microsecond) -> ถ้าใช้ Flutter ทำแค่หน้า Dashboard
- **Database:** **Redis** (In-memory DB) เพื่อเก็บและดึงราคาล่าสุดให้เร็วที่สุด
- **Infrastructure:** วาง Server ไว้ที่ Singapore หรือ Tokyo ให้ใกล้ Server ของ Exchange ที่สุด (ลด Latency)

---

## 4. Development Phases

- **Phase 1 (Monitor):** ระบบดึงราคาจากหลายที่มาแสดงผล Real-time บนกราฟ
- **Phase 2 (Calculator):** อัลกอริทึมคำนวณ Spread และค่าธรรมเนียม
- **Phase 3 (Bot):** ระบบส่งคำสั่งซื้อขายอัตโนมัติ (Execution Engine)
