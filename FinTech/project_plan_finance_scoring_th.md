# แผนพัฒนาโปรเจกต์: Credit Scoring (Alternative Data AI)

**Theme:** Big Data / Machine Learning / Financial Inclusion
**Core Concept:** สร้างโมเดลประเมินเครดิตรูปแบบใหม่ที่ "ไม่ใช้สลิปเงินเดือน" แต่ใช้ "พฤติกรรมดิจิทัล" แทน

---

## 1. System Architecture (สถาปัตยกรรมระบบ)

### Data Ingestion (การนำเข้าข้อมูล)
- **SMS Parser:** (Android) อ่าน SMS แจ้งเตือนเงินเข้า/ออก เพื่อสร้าง Statement จำลอง
- **E-Commerce Scraper:** (Browser Extension) ดึงประวัติการขายของใน Shopee Seller Center เพื่อดูรายได้จริง
- **Utility API:** ดึงประวัติการจ่ายค่าน้ำค่าไฟ (คนจ่ายตรงเวลามีแนวโน้มเป็นลูกหนี้ที่ดี)

### The AI Model (สมองกล)
- **Feature Engineering:** แปลงข้อมูลดิบเป็นตัวแปรที่มีความหมาย
    - *Stability:* รายได้เข้ามาสม่ำเสมอแค่ไหน? (Standard Deviation ของรายได้)
    - *Lifestyle:* ซื้อของฟุ่มเฟือยบ่อยแค่ไหน? (Luxury Spending Ratio)
- **Scoring Algorithm:** ใช้ **XGBoost** หรือ **Random Forest** เพื่อทำนายโอกาสผิดนัดชำระหนี้ (Probability of Default)
- **Explainable AI (XAI):** ต้องอธิบายได้ว่า "ทำไมได้คะแนนน้อย" (เช่น เพราะคุณยอดเงินคงเหลือน้อยเกินไป)

---

## 2. Key Features

- **Credit Health Check:** หน้า Dashboard บอกสุขภาพทางการเงินและวิธีเพิ่มคะแนน (เช่น "ลองจ่ายค่าเน็ตให้ตรงเวลาอีก 3 เดือนสิ คะแนนขึ้นแน่")
- **Loan Matching:** แนะนำสินเชื่อ (Nano Finance / Pico Finance) ที่เหมาะกับคะแนนของเรา

---

## 3. Tech Stack

- **Frontend:** Flutter
- **AI/ML:** **Python (Scikit-learn, Pandas)** รันเป็น API Service (FastAPI)
- **Privacy:** เทคนิค **Federated Learning** (เทรนโมเดลบนเครื่องผู้ใช้ได้ โดยไม่ต้องส่งข้อมูลส่วนตัวขึ้น Cloud - ยากแต่เท่มาก)

---

## 4. Development Phases

- **Phase 1 (Data):** ระบบดึงข้อมูลจากแหล่งทางเลือก (SMS/Statement PDF)
- **Phase 2 (Analyst):** ระบบวิเคราะห์พฤติกรรมทางการเงินเบื้องต้น (Rule-based)
- **Phase 3 (AI):** สร้าง ML Model ทำนาย Credit Score
