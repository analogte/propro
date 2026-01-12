# แผนพัฒนาโปรเจกต์: Squad Hunters (Social Party RPG)

**Theme:** Multiplayer / Co-op / Social
**Core Concept:** "รวมกันเราอยู่ แยกหมู่เราตาย" - ใช้พลังมิตรภาพกดดันให้ทุกคนมีวินัย

---

## 1. Gameplay Mechanics (ระบบการเล่น)

### The Party System (ระบบปาร์ตี้)
- **Squad:** ผู้เล่นจับกลุ่มกัน 3-5 คน (เช่น แก๊งค์จะตื่นเช้า, แก๊งค์ลดพุง)
- **Shared HP (เลือดรวม):** ทั้งปาร์ตี้มีหลอดเลือดเดียวกัน!
    - นาย A ทำสำเร็จ -> ปาร์ตี้ได้ XP
    - นาย B อู้ -> ปาร์ตี้เลือดลด (ทุกคนโดนดาเมจไปด้วย)
- **Resurrection (การชุบชีวิต):** ถ้าเพื่อนตาย (ทำ Habit ไม่ไหว) เพื่อนคนอื่นต้องทำ "Extra Habit" เพื่อช่วยดึงเพื่อนกลับมา

### Quests & Raids
- **Daily Quest:** ภารกิจส่วนตัวที่ทุกคนต้องทำ
- **Guild Raid:** บอสใหญ่ประจำเดือน ที่ต้องอาศัยความร่วมมือของ "ทุกปาร์ตี้" ใน Server ช่วยกันทำ Habit เพื่อลดเลือดบอสตัวเดียวกัน (Global Event)

---

## 2. Key Features

- **Nudge Button:** ปุ่ม "สะกิด" เพื่อน (ส่ง Notification ไปเตือนเพื่อนที่ยังไม่ทำ Habit)
- **Leaderboard:** ตารางจัดอันดับ Squad ที่แข็งแกร่งที่สุด
- **Chat Room:** ห้องแชทเฉพาะกลุ่ม ไว้ขิง หรือให้กำลังใจกัน

---

## 3. Tech Stack

- **Frontend:** Flutter (เน้น UI Chat และ Dashboard ที่รวดเร็ว)
- **Backend:** Supabase **Realtime** (หัวใจสำคัญ: ต้องเห็นสถานะเพื่อนอัปเดตทันที) + Cloud Functions (สำหรับคำนวณ Shared HP)
- **Art Style:** Modern UI / E-sports Theme (ดูโฉบเฉี่ยว กระฉับกระเฉง)

---

## 4. Development Phases

- **Phase 1 (Lobby):** ระบบสร้างห้อง, ชวนเพื่อน, และหน้า Dashboard รวม
- **Phase 2 (Sync):** ระบบ Shared HP และการคำนวณคะแนนแบบ Real-time
- **Phase 3 (Nudge & Chat):** ระบบแจ้งเตือนเพื่อนและแชท
