# แผนพัฒนาโปรเจกต์: Freelance Tax Saver (The Gig CFO)

**Theme:** Utility / Accounting / Productivity
**Core Concept:** CFO ส่วนตัวสำหรับฟรีแลนซ์ ช่วยจัดการรายรับ แยกภาษี และทำเอกสารให้อัตโนมัติ

---

## 1. Gameplay Mechanics (ระบบการเล่น)

### Project-Based Accounting (บัญชีรายโปรเจกต์)
- **Job Tracking:** สร้าง "Job" แยกกัน (เช่น "งานถ่ายรูปงานแต่งคุณ A")
- **P&L per Project:** บันทึกรายรับและ *ต้นทุนแฝง* ของงานนั้น (ค่ารถ, ค่าโมเดล, ค่ากาแฟ) เพื่อดูว่างานนี้กำไรจริงเท่าไหร่
- **Payment Status:** ติดตามสถานะการเก็บเงิน (วางมัดจำ, รอเบิกงวดสุดท้าย, ลูกค้ายังไม่โอน)

### The Tax Jar (ไหดองภาษี)
- **Auto-Deduction:** ทุกครั้งที่บันทึกรายรับ แอปจะคำนวณและแนะนำให้แยกเงิน X% (ตามฐานภาษีของคุณ) ไปไว้อีกบัญชี
- **Year-End Projection:** คาดการณ์ว่าสิ้นปีจะต้องเสียภาษีเท่าไหร่ จะได้เตรียมตัวทัน

---

## 2. Key Features

- **Invoice Generator:** กรอกข้อมูลงาน -> กดปุ่ม -> ได้ไฟล์ PDF ใบเสนอราคา/ใบแจ้งหนี้ พร้อมลายเซ็นดิจิทัล ส่งลูกค้าทาง LINE ได้เลย
- **Withholding Tax Scanner:** ถ่ายรูปใบหัก ณ ที่จ่าย (50 ทวิ) แล้วเก็บเป็น Digital Copy ไว้ลดหย่อนภาษี
- **Goal Saving:** ตั้งเป้าหมาย "โบนัสให้ตัวเอง" จากกำไรที่เหลือ

---

## 3. Tech Stack

- **Frontend:** Flutter
- **Backend:** Supabase (Database เก็บข้อมูลลูกค้าและ Invoice)
- **PDF Engine:** `pdf` package ใน Flutter สำหรับสร้างเอกสาร
- **Storage:** Supabase Storage สำหรับเก็บรูปใบ 50 ทวิ

---

## 4. Development Phases

- **Phase 1 (Invoicing):** ระบบสร้างและจัดการใบเสนอราคา/ใบแจ้งหนี้
- **Phase 2 (Tracking):** ระบบบันทึกรายรับรายจ่ายแยกตามโปรเจกต์
- **Phase 3 (Tax):** ระบบคำนวณภาษีเบื้องต้นและสรุปยอดปลายปี
