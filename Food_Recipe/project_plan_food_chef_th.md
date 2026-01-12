# แผนพัฒนาโปรเจกต์: The Iron Chef Challenge (AI Kitchen)

**Theme:** Gamification / Creativity / Vision AI
**Core Concept:** เปลี่ยนวัตถุดิบเหลือทิ้งในตู้เย็น ให้กลายเป็นเมนูระดับเชฟด้วยพลัง AI

---

## 1. Gameplay Mechanics (ระบบการเล่น)

### The Vision Challenge (ภารกิจสแกน)
- **Snap & Scan:** ถ่ายรูปภายในตู้เย็น หรือกองวัตถุดิบที่เหลือ
- **AI Recognition:** ใช้ Gemini 1.5 Pro วิเคราะห์ว่าในรูปมีอะไรบ้าง (เช่น "เห็นมะนาวแห้ง 1 ลูก, ไก่ดิบ, ซอสหอยนางรม")
- **Chef's Proposition:** AI (ในบทบาทเชฟ) จะท้าทายคุณ: *"วัตถุดิบแค่นี้หรอ? ลองทำ 'ไก่นึ่งมะนาวสูตรเร่งด่วน' ดูไหมล่ะ?"*

### Cooking Mode (โหมดทำอาหาร)
- **Step-by-Step Voice:** พอเริ่มทำ AI จะอ่านสูตรให้ฟังทีละขั้นตอน (ไม่ต้องมือเปื้อนไปแตะจอ)
- **Timer Integration:** สั่งจับเวลาด้วยเสียงในแอปได้เลย

---

## 2. Key Features

- **Waste Tracker:** สถิติว่าเดือนนี้เราช่วยโลกประหยัดอาหารไปกี่กิโลกรัมแล้ว
- **Gallery of Fame:** ถ่ายรูปจานที่ทำเสร็จแล้วมาอวดใน Community
- **Ingredient Substitution:** ถ้าไม่มีวัตถุดิบ A สามารถถาม AI ได้ว่า "ใช้อะไรแทนได้บ้าง"

---

## 3. Tech Stack

- **Frontend:** Flutter (Mobile Camera Access)
- **AI Model:** **Gemini 1.5 Flash/Pro** (Vision API สำคัญมาก)
- **Backend:** Supabase (เก็บรูปภาพและประวัติ User)

---

## 4. Development Phases

- **Phase 1 (Vision):** ระบบกล้องและส่งรูปไปให้ AI วิเคราะห์ออกมาเป็น Text
- **Phase 2 (Recipe):** Prompt Engineering เพื่อให้ AI สร้างสูตรอาหารที่อร่อยจริงจากวัตถุดิบขยะ
- **Phase 3 (Voice):** ระบบสั่งงานด้วยเสียงขณะทำอาหาร
