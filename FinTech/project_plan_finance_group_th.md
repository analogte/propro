# แผนพัฒนาโปรเจกต์: Group Trip Splitter AI (Fair Share)

**Theme:** Utility / AI Vision / Social
**Core Concept:** จัดการบิลกลุ่มเพื่อนที่ซับซ้อนให้จบในคลิกเดียว ด้วยพลัง AI Scan และ Face Selection

---

## 1. Gameplay Mechanics (ระบบการเล่น)

### Smart Scan (สแกนบิลอัจฉริยะ)
- **OCR Receipt:** ถ่ายรูปใบเสร็จยาวๆ -> AI (Gemini Vision) แปลงเป็นรายการอาหารรายบรรทัด (เข้าใจภาษาไทย/Eng)
- **Face Tagging:** ในแอปจะมีรูปหน้าเพื่อนทุกคนในทริป -> จิ้มที่รายการอาหาร "ปลากระพงทอด" แล้วจิ้มหน้า A, B, C (แปลว่า 3 คนนี้กิน) -> AI หารราคาให้ทันที
- **Tax/Service Charge:** กระจายค่า Service Charge 10% และ VAT 7% เข้าไปในรายการอาหารของแต่ละคนอย่างถูกต้อง

### Optimal Settlement (อัลกอริทึมเคลียร์หนี้)
- **Simplify Graph:** ลดความยุ่งเหยิงของการโอน
    - Before: "A จ่ายแทน B, B ยืม C, C ติดเงิน A" (วุ่นวาย)
    - After: "B โอนให้ A 500 บาท จบ" (AI หาเส้นทางที่สั้นที่สุด)
- **QR Gen:** สร้าง QR Code พร้อมเพย์ยอดสุทธิของแต่ละคน ส่งเข้าไลน์กลุ่มทันที

---

## 2. Key Features

- **Multi-Currency:** ไปเที่ยวญี่ปุ่น ใช้เงิน Yen แต่ตอนหารอยากให้โชว์ยอดเงินบาท (ดึง Rate วันที่รูดบัตรมาคำนวณ)
- **Guest Mode:** เพิ่มเพื่อนชั่วคราว (Guest) ที่ไม่ได้ลงแอปได้

---

## 3. Tech Stack

- **Frontend:** Flutter
- **AI:** Google Gemini Vision (เก่งเรื่องอ่านใบเสร็จมาก)
- **Algorithm:** Graph Reduction Algorithm

---

## 4. Development Phases

- **Phase 1 (Split):** ระบบหารเงินแบบ Manual (กรอกเอง)
- **Phase 2 (Scan):** ระบบ OCR ใบเสร็จ
- **Phase 3 (Simplify):** อัลกอริทึมคำนวณการโอนที่สั้นที่สุด
