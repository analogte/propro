# แผนพัฒนาโปรเจกต์: The Healthy Budget Planner

**Theme:** Health / Finance / Productivity
**Core Concept:** แพลนอาหารที่ "ผอมได้" และ "รวยด้วย" (คุมแคลอรี่ + คุมงบประมาณพร้อมกัน)

---

## 1. Gameplay Mechanics (ระบบการเล่น)

### Setup & Constraints (ตั้งค่าข้อจำกัด)
- **Financial Goal:** "อาทิตย์นี้งบกินข้าว 1,000 บาท"
- **Health Goal:** "ต้องการโปรตีน 120g/วัน, แคลไม่เกิน 1,800"
- **Preferences:** "ไม่กินเนื้อวัว, แพ้ถั่ว"

### The Generator (ระบบคำนวณ)
- **Plan Generation:** AI จะคำนวณ Combination ของเมนู 21 มื้อ (เช้า/กลางวัน/เย็น x 7 วัน) ที่:
    1. ราคารวมวัตถุดิบ <= 1,000 บาท
    2. Nutrition Fact รวม เป็นไปตามเป้าหมาย
    3. ใช้วัตถุดิบซ้ำได้ (Economy of Scale) เช่น ซื้อไก่ 1 กก. ทำได้ 3 เมนู (ไม่เหลือทิ้ง)

---

## 2. Key Features

- **Smart Shopping List:** แยกรายการซื้อของตามหมวดหมู่ (ผัก/เนื้อ/เครื่องปรุง) พร้อมราคาประเมินตลาด
- **Price Comparison:** (Advanced) ดึงราคาจาก BigC/Lotus ออนไลน์มาเทียบกัน
- **Meal Prep Mode:** แนะนำวิธี "เตรียมของล่วงหน้า" ทีเดียวในวันอาทิตย์ เพื่อประหยัดเวลาทำกับข้าววันธรรมดา

---

## 3. Tech Stack

- **Frontend:** Flutter (Data Visualization กราฟวงกลมโชว์สารอาหาร/งบ)
- **Backend:** Supabase (Database ราคากลางวัตถุดิบ)
- **AI:** Optimization Algorithm (อาจใช้ LLM ช่วยคิดเมนู แต่ต้องใช้ Logic คำนวณตัวเลข)

---

## 4. Development Phases

- **Phase 1 (Calculator):** ระบบคำนวณ BMR/TDEE และตั้งงบประมาณ
- **Phase 2 (Planner):** อัลกอริทึมจัดตารางอาหารรายสัปดาห์
- **Phase 3 (Shopping):** ระบบสร้างใบรายการซื้อของอัตโนมัติ
