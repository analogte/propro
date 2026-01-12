# แผนพัฒนาโปรเจกต์: The Content Creator's Muse (Idea Factory)

**Theme:** Creativity / Generative AI / Marketing
**Core Concept:** เครื่องมือ "สังเคราะห์ไอเดีย" ที่ผสมผสานวัตถุดิบความรู้เดิมของเรา ให้กลายเป็น Content ใหม่ที่สดใหม่เสมอ

---

## 1. Gameplay Mechanics (ระบบการเล่น)

### The Mixer (เครื่องปั่นไอเดีย)
- **Input Sources:** เลือกวัตถุดิบตั้งต้น (เช่น 3 บทความที่เคยเซฟ, 1 รูปภาพ, 1 เทรนด์ทวิตเตอร์ปัจจุบัน)
- **Remix Prompt:** เลือกรูปแบบผลลัพธ์:
    - *"เขียนเป็น Thread Twitter แบบกวนๆ"*
    - *"เขียนเป็นสคริปต์ YouTube ยาว 10 นาที"*
    - *"เปลี่ยนเป็นนิทานสอนเด็ก"*
- **Output:** AI จะไม่เขียนมั่วๆ แต่จะเขียนโดยอ้างอิงข้อมูลจริงจาก Input ที่เราเลือก (ลดปัญหา AI Hallucination)

### The Clone (ร่างโคลน)
- **Style Training:** อัปโหลดงานเขียนเก่าๆ ของเรา 50 ชิ้นให้ AI วิเคราะห์ Tone of Voice, คำศัทพ์ที่ชอบใช้, จังหวะการเล่าเรื่อง
- **Ghostwriter:** ให้ AI ช่วยร่าง (Draft) โดยสำนวนจะเหมือนเราเขียนเอง 90% เราแค่มาเกลาตอนจบ

---

## 2. Key Features

- **Trend Jacking:** ดึงเทรนด์ฮิตประจำวัน (Google Trends) มาชนกับฐานความรู้ของเรา -> AI เสนอหัวข้อ Content ที่เกาะกระแสได้
- **Multi-Format Export:** เขียนทีเดียว -> แปลงเป็น IG Caption, Blog Post, และ Newsletter พร้อมกัน

---

## 3. Tech Stack

- **Frontend:** Flutter Web / Desktop (เน้นจอใหญ่สำหรับวาง Layout งานเขียน)
- **AI Model:** **Gemini 1.5 Pro** (เก่งเรื่อง Creative Writing และทำความเข้าใจ Style ภาษาไทย)
- **Backend:** Supabase (เก็บ Draft และ Version Control ของงานเขียน)

---

## 4. Development Phases

- **Phase 1 (Library):** ระบบจัดการคลัง Content (The Knowledge Base)
- **Phase 2 (Mixer):** ระบบ Remix ข้อมูลข้ามแหล่ง (Cross-reference generation)
- **Phase 3 (Style):** ระบบ Fine-tune AI ให้เลียนแบบสไตล์การเขียนของผู้ใช้
