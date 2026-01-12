# แผนพัฒนาโปรเจกต์: The Budget Backpacker Survivor

**Theme:** Survival / Utility / Real-time Optimization
**Core Concept:** การเดินทางคือ Resource Management เกมบริหารเงินและเวลาให้รอดจนจบทริป

---

## 1. Gameplay Mechanics (ระบบการเล่น)

### Setup & Survival (เริ่มเกม)
- **Hard Cap:** ใส่ Budget ทั้งหมดที่มี (เช่น "10,000 บาท")
- **Count Down:** เงินจะถูกหารเฉลี่ยเป็นรายวัน (Daily Allowance) และนับถอยหลังทุกครั้งที่มีการใช้จ่าย
- **Dynamic Rerouting:**
    - ถ้าคุณกินมื้อเที่ยงแพงเกินงบ -> AI คำนวณทันทีว่า "มื้อเย็นเหลือโควต้า 150 บาท กินได้แค่ราเมงตู้กด หรือ ข้าวปั้น 7-11"
    - ถ้าเงินเหลือ -> AI แนะนำ "วันนี้คุณรวย! ไปกินเนื้อย่างได้"

### Crisis Management (ระบบแก้ปัญหา)
- **Missed Train:** ตกรถไฟทำไงดี? -> AI หา Route ใหม่ที่ราคาถูกที่สุด (อาจเป็น Bus หรือเดิน)
- **Emergency:** ปุ่ม SOS รวมเบอร์ฉุกเฉินสถานทูตไทย, ตำรวจ, โรงพยาบาล พูดภาษาท้องถิ่นให้

---

## 2. Key Features

- **Currency Scanner:** ส่องกล้องไปที่ป้ายราคา -> แปลงเป็นเงินบาทไทยทันที (Real-time Rate) + คำนวณให้ว่าซื้อได้กี่ชิ้นถึงเงินจะไม่หมด
- **Pass Calculator:** คำนวณความคุ้มค่าตั๋วเหมา (เช่น JR Pass) เทียบกับจ่ายรายเที่ยว ว่าแบบไหนคุ้มกว่ากันแน่

---

## 3. Tech Stack

- **Frontend:** Flutter (Offline First! ต้องทำงานได้แม้เน็ตหมด)
- **Database:** Supabase (Local SQLite Sync) เก็บข้อมูลค่าใช้จ่าย
- **Algorithms:** Graph Algorithm สำหรับหาเส้นทางการเดินทาง (Routing)

---

## 4. Development Phases

- **Phase 1 (Wallet):** ระบบบันทึกรายจ่ายและคำนวณงบรายวัน (Daily Cap)
- **Phase 2 (Scanner):** ฟีเจอร์แปลงค่าเงินผ่านกล้อง
- **Phase 3 (Optimizer):** AI ปรับแผนเดินทางอัตโนมัติตามเงินที่เหลือ
