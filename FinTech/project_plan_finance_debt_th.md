# แผนพัฒนาโปรเจกต์: The Debt Snowball Game (Freedom Fighter)

**Theme:** Strategy / Motivation / Analytics
**Core Concept:** เปลี่ยนการ "ใช้หนี้" ให้เป็นเกมวางแผนกลยุทธ์ เพื่อพิชิตอิสรภาพทางการเงิน

---

## 1. Gameplay Mechanics (ระบบการเล่น)

### The Debt Mountain (ภูเขาหนี้สิน)
- **Visualization:** แสดงยอดหนี้ทั้งหมดเป็น Graphic ภูเขาน้ำแข็ง หรือ ศัตรูที่ต้องจัดการ
- **Stacking Method:** รองรับกลยุทธ์ 2 แบบ:
    1.  **Snowball:** จ่ายก้อนเล็กที่สุดก่อน (เน้นกำลังใจ)
    2.  **Avalanche:** จ่ายก้อนดอกเบี้ยสูงที่สุดก่อน (เน้นความคุ้มค่า)
- **What-If Calculator:** จำลองสถานการณ์ "ถ้าเราประหยัดค่ากาแฟเดือนละ 2,000 มาโปะหนี้บ้าน จะหมดเร็วขึ้นกี่ปี?" (เห็นผลลัพธ์แล้วมีกำลังใจทันที)

### The Journey to Freedom
- **Countdown Clock:** นาฬิกานับถอยหลังสู่วัน "Freedom Day" (วันที่หนี้เป็น 0)
- **Milestone Rewards:** เมื่อปิดหนี้ได้ 1 ก้อน จะมี Trophy หรือ Badge ให้สะสม

---

## 2. Key Features

- **Interest Tracker:** กราฟวงกลมแสดงให้เห็นว่าเงินที่เราผ่อนไป เป็น "เงินต้น" เท่าไหร่ และเป็น "ดอกเบี้ย" ฟรีๆ เท่าไหร่ (เห็นแล้วแค้น จะได้รีบโปะ)
- **Payment Reminder:** แจ้งเตือนดีลจ่ายบัตรเครดิต ป้องกันการโดนค่าปรับล่าช้า
- **Refinance Alert:** แจ้งเตือนเมื่อผ่อนบ้านครบ 3 ปี ว่าควรไป Refinance ได้แล้ว เพื่อลดดอกเบี้ย

---

## 3. Tech Stack

- **Frontend:** Flutter + **Syncfusion/Fl_chart** (Data Visualization สำคัญมาก)
- **Backend:** Supabase
- **Logic:** Financial Mathematics Algorithms (การคำนวณดอกเบี้ยลดต้นลดดอก / Flat rate)

---

## 4. Development Phases

- **Phase 1 (Visualizer):** หน้า Dashboard สรุปยอดหนี้และกราฟแยกประเภท
- **Phase 2 (Calculator):** ระบบคำนวณแผนการโปะหนี้ (Snowball Logic)
- **Phase 3 (Gamification):** ระบบ Badge, Milestone, และ Freedom Date
