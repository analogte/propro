# แผนพัฒนาโปรเจกต์: Micro-Investment Simulator (The Sandbox Trader)

**Theme:** Education / Simulation / History
**Core Concept:** สนามซ้อมมือสำหรับนักลงทุนมือใหม่ เทรดด้วยข้อมูลจริงแต่ไม่เจ็บตัว พร้อมฟีเจอร์ "ย้อนเวลาหาอดีต"

---

## 1. Gameplay Mechanics (ระบบการเล่น)

### Paper Trading (การเทรดจำลอง)
- **Virtual Portfolio:** เริ่มต้นด้วยเงินปลอม 1,000,000 บาท
- **Real-time Market Data:** เชื่อมต่อ API เพื่อดึงราคาหุ้น (SET, US Stocks) และ Crypto แบบ Real-time
- **Order Types:** ฝึกใช้คำสั่งซื้อขายจริง เช่น Limit Order, Market Order, Stop Loss

### The Time Machine (ฟีเจอร์ย้อนเวลา)
- **Scenario Mode:** เลือกช่วงเวลาน่าสนใจในอดีต (เช่น วิกฤตต้มยำกุ้ง 1997, Bitcoin Bull Run 2021)
- **What-If Analysis:** ลองกดซื้อขายในวันนั้น แล้วดูว่าถ้าถือมาถึงวันนี้จะได้กำไรเท่าไหร่
- **Lesson Learned:** สรุปบทเรียนว่าทำไมช่วงนั้นตลาดถึงขึ้นหรือลง (มี News Feed ย้อนหลังให้อ่านประกอบ)

---

## 2. Key Features

- **Risk Profile Assessment:** แบบทดสอบจิตวิทยาการลงทุน เพื่อบอกว่าคุณเป็นสายซิ่ง (Active Trader) หรือสายถือ (Value Investor)
- **Leaderboard:** จัดอันดับนักเทรดที่มี % กำไรสูงสุดประจำสัปดาห์
- **Battle Mode:** ท้าเพื่อนมาแข่งเทรดว่าใครจะปั้นพอร์ตโตกว่ากันใน 1 เดือน

---

## 3. Tech Stack

- **Frontend:** Flutter (Interactive Candlestick Charts)
- **Backend:** Supabase (เก็บ User Data และ Transaction History/Leaderboard)
- **API:**
    - **Alpha Vantage / Yahoo Finance:** สำหรับข้อมูลหุ้น
    - **Binance / CoinGecko API:** สำหรับข้อมูล Crypto

---

## 4. Development Phases

- **Phase 1 (Basic Trading):** ระบบซื้อขายหุ้นจำลองแบบ Real-time
- **Phase 2 (Time Travel):** ระบบดึงกราฟย้อนหลังและ Simulation ผลลัพธ์
- **Phase 3 (Battle):** ระบบจัดอันดับและแข่งขันกับเพื่อน
