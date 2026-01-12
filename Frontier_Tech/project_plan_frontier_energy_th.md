# แผนพัฒนาโปรเจกต์: Energy Optimizer Twin (Smart Home Physics)

**Theme:** CleanTech / IoT / 3D Simulation
**Core Concept:** สร้าง "ฝาแฝดดิจิทัล" (Digital Twin) ของบ้าน เพื่อคำนวณการใช้พลังงานให้คุ้มค่าที่สุดด้วยฟิสิกส์

---

## 1. System Architecture (สถาปัตยกรรมระบบ)

### 3D Scanning (สแกนบ้าน)
- **LiDAR Input:** (สำหรับ iOS) ใช้ ARKit สแกนโครงสร้างห้อง ผนัง หน้าต่าง
- **Photo-to-3D:** (สำหรับ Android) ถ่ายรูปรอบห้อง แล้วใช้ AI (Photogrammetry) สร้างโมเดล 3D แบบหยาบ
- **Material Info:** ให้ User ระบุวัสดุ (เช่น ผนังอิฐ, หน้าต่างกระจก) เพื่อคำนวณค่าฉนวนกันความร้อน

### The Simulator (เครื่องจำลอง)
- **Solar Path:** คำนวณทิศทางแดด ณ พิกัด GPS ของบ้าน ตลอด 365 วัน (แดดอ้อมใต้เดือนไหน ร้อนสุดกี่โมง)
- **Thermal Flow:** จำลองการไหลเวียนของลมและความร้อน (Heat Transfer)
- **Optimization:** คำนวณ:
    - *"ถ้าติด Solar Cell ทิศใต้ จะได้ไฟกี่หน่วย/ปี?"*
    - *"ถ้าปลูกต้นไม้บังแดดทิศตะวันตก จะลดค่าแอร์ได้กี่บาท?"*

---

## 2. Key Features

- **ROI Calculator:** คำนวณจุดคุ้มทุน (Return on Investment) ว่าติด Solar Cell กี่ปีคืนทุน
- **IoT Connect:** เชื่อมต่อกับ Smart Plug จริง เพื่อดึงค่าไฟปัจจุบันมาเทียบกับโมเดลจำลอง
- **AR View:** ยกมือถือส่องดูหลังคา จะเห็นภาพ Solar Cell วางทับอยู่จริง (Augmented Reality)

---

## 3. Tech Stack

- **Frontend:** Flutter + **Unity / Filament** (3D Rendering Engine)
- **Physics:** **Game Engine Physics** (คำนวณ Raycasting แสงแดด)
- **Data:** **NASA Power API** (ข้อมูลความเข้มแสงแดดและสภาพอากาศย้อนหลังทั่วโลก)

---

## 4. Development Phases

- **Phase 1 (Model):** ระบบสแกนและสร้างโมเดล 3D ของบ้าน
- **Phase 2 (Solar):** อัลกอริทึมคำนวณทิศทางแดดและปริมาณไฟฟ้าที่ผลิตได้
- **Phase 3 (Cost):** ระบบคำนวณความคุ้มค่าทางการเงิน (Financial Model)
