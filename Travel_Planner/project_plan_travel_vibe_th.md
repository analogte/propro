# แผนพัฒนาโปรเจกต์: The Cinematic Vibe Planner

**Theme:** Aesthetic / Emotional / Content Creation
**Core Concept:** เปลี่ยนทริปเที่ยวให้กลายเป็นฉากหนัง โดยใช้ AI เลือกสถานที่ตาม "อารมณ์" (Mood)

---

## 1. Gameplay Mechanics (ระบบการเล่น)

### Mood-Based Selection (เลือกจากอารมณ์)
- **Vibe Input:** ผู้ใช้เลือก Mood Board หรือพิมพ์ Prompt เช่น "อยากได้ฟีลเหงาๆ ฝนตก เหมือนหนังฮ่องกงยุค 90s"
- **AI Curation:** AI จะไม่แนะนำสถานที่ท่องเที่ยวทั่วไป (Landmark) แต่จะแนะนำ:
    - ตรอกเล็กๆ ที่มีแสงไฟนีออนสวยๆ
    - ร้านกาแฟเก่าวินเทจ
    - จุดชมวิวที่คนน้อยๆ
- **Time & Weather:** AI แนะนำ "ช่วงเวลา" ที่ดีที่สุดของสถานที่นั้น (เช่น ไปที่นี่ตอน 5 โมงเย็น แสง Golden Hour สวยสุด)

### The Scene Director (ผู้กำกับส่วนตัว)
- **Photo Spots:** แนะนำมุมถ่ายรูป พร้อมตัวอย่าง Reference (เช่น "ยืนตรงนี้ หันหลัง 45 องศา")
- **Playlist generator:** สร้าง Spotify Playlist ให้ฟังตอนเดินเที่ยว เพื่อบิ๊วอารมณ์

---

## 2. Key Features

- **Route by Vibe:** เส้นทางเดินเท้าที่เชื่อมต่อสถานที่ Mood เดียวกัน (เช่น เส้นทาง Cyberpunk Walk ในโตเกียว)
- **AR Filters:** ฟิลเตอร์กล้องในแอปที่ปรับแสงสีให้เหมิอนหนังเรื่องนั้นๆ ทันที

---

## 3. Tech Stack

- **Frontend:** Flutter + **AR Kit/Core ML** (สำหรับ AR Filter เบื้องต้น)
- **AI:**
    - **Gemini Pro (Multi-modal):** ให้ AI ดูรูป Reference หนัง แล้วหา Location ที่คล้ายใน Google Maps
    - **Spotify API:** สร้าง Playlist
- **Backend:** Supabase (เก็บ User Collections)

---

## 4. Development Phases

- **Phase 1 (Mood):** ระบบ Search สถานที่ด้วย Keyword ทางอารมณ์ (Melancholy, Retro, Cyberpunk)
- **Phase 2 (Route):** ระบบจัดเส้นทางเดินเท้า
- **Phase 3 (Director):** ระบบแนะนำมุมถ่ายรูปและ Playlist
