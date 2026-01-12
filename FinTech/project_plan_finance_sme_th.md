# แผนพัฒนาโปรเจกต์: Predictive Cashflow for SMEs (The Cash Oracle)

**Theme:** Business / AI Analytics / Forecasting
**Core Concept:** "หมอดูการเงิน" ที่ใช้ AI ทำนายอนาคตกระแสเงินสด เพื่อป้องกันธุรกิจเจ๊ง

---

## 1. Gameplay Mechanics (ระบบการเล่น)

### The Oracle (ระบบทำนาย)
- **Data Ingestion:** (Manual Import หรือ CSV) นำเข้าประวัติการรับจ่ายเงินย้อนหลัง 6 เดือน
- **Pattern Learning:** AI เรียนรู้พฤติกรรมลูกค้า:
    - "ลูกค้าราย A มักจะจ่ายช้า 15 วันเสมอ"
    - "ค่าไฟเดือนเมษามักจะพุ่งสูง"
- **Forecast:** พล็อตกราฟเส้นเงินสดในอนาคต (Cash Runway)

### Scenario Sandbox (จำลองสถานการณ์)
- **What-If Mode:** ลองใส่เหตุการณ์สมมติ
    - *"ถ้าฉันซื้อเครื่องจักรใหม่ 500,000 บาท เดือนหน้า"* -> กราฟจะดิ่งลงโซนแดงไหม?
    - *"ถ้าลูกค้า B เลื่อนจ่ายไปอีก 2 เดือน"* -> ฉันจะมีเงินจ่ายเงินเดือนลูกน้องไหม?
- **Alert:** เตือนล่วงหน้า "อีก 20 วัน เงินสดจะหมดสต็อก! รีบวางบิลเดี๋ยวนี้"

---

## 2. Key Features

- **Credit Score:** ให้คะแนนเครดิตลูกค้าแต่ละราย (ใครจ่ายช้า ใครจ่ายเร็ว)
- **Calendar View:** ปฏิทินแสดงวันที่ "เงินเข้า" และ "เงินออก" ให้เห็นภาพรวมรายวัน

---

## 3. Tech Stack

- **Frontend:** Flutter (Interactive Line Chart)
- **Backend:** Supabase
- **AI/Math:** Time-Series Forecasting (ARIMA หรือ Prophet Model แบบง่ายๆ)

---

## 4. Development Phases

- **Phase 1 (History):** Dashboard แสดงกราฟกระแสเงินสดปัจจุบัน
- **Phase 2 (Projection):** ระบบทำนายพื้นฐาน (Linear Projection)
- **Phase 3 (AI Pattern):** ระบบเรียนรู้พฤติกรรมการจ่ายเงินของลูกหนี้
