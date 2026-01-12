# แผนพัฒนาโปรเจกต์: Dungeon Survivor (Habit RPG)

**Theme:** Action / RPG / Fighting
**Core Concept:** เปลี่ยน "ความมีวินัย" เป็น "พลังโจมตี" เพื่อเอาชนะปีศาจในดันเจี้ยน

---

## 1. Gameplay Mechanics (ระบบการเล่น)

### The Battle Loop (ลูปการต่อสู้)
- **Monsters (ศัตรู):** ในแต่ละวันจะมีมอนสเตอร์ปรากฏตัวขึ้น (แทนความท้าทายประจำวัน)
- **Action (การโจมตี):**
    - ติ๊กทำ Habit เสร็จ 1 อย่าง = โจมตี 1 ครั้ง (ลด HP มอนสเตอร์)
    - ทำ Habit ยากๆ = ใช้ท่าไม้ตาย (Critical Hit)
- **Damage (การบาดเจ็บ):** ถ้าหมดวันแล้วทำ Habit ไม่ครบ -> มอนสเตอร์จะโจมตีกลับ -> ลด HP ของผู้เล่น
- **Death (การตาย):** ถ้า HP หมด = เสีย Level หรือเสีย Gold (แต่ไม่ลบ ID เริ่มใหม่ เพื่อไม่ให้ท้อเกินไป)

### Stats & Progression (ค่าพลังและความก้าวหน้า)
- **STR (Strength):** เพิ่มจากการออกกำลังกาย (ทำให้โจมตีแรงขึ้น)
- **INT (Intelligence):** เพิ่มจากการอ่านหนังสือ/เรียนรู้ (เพิ่ม MP หรือค่า Experience)
- **VIT (Vitality):** เพิ่มจากการกินอาหารดี/นอนเร็ว (เพิ่ม Max HP)
- **Equipment:** นำ Gold ที่ได้ไปซื้อดาบ, เกราะ ที่เปลี่ยนหน้าตาตัวละครได้จริง

---

## 2. Key Features

- **Avatar System:** ระบบแต่งตัวละคร 8-bit หรือ Pixel Art
- **Boss Raid (Weekly):** ทุกวันอาทิตย์ บอสใหญ่จะโผล่มา ต้องรักษาวินัยต่อเนื่องทั้งอาทิตย์เพื่อชนะมัน
- **Collection:** สมุดสะสมการ์ดมอนสเตอร์ที่เคยปราบได้

---

## 3. Tech Stack

- **Frontend:** Flutter + **Flame Engine** (สำหรับระบบ Game Loop และ Sprite Animation)
- **Backend:** Supabase (เก็บ Save Data, Inventory, Stats)
- **Art Style:** Pixel Art (สามารถหา Free Asset หรือจ้างวาดได้ง่าย)

---

## 4. Development Phases

- **Phase 1 (Battle):** ระบบติ๊ก Habit แล้วมอนสเตอร์เลือดลด / ระบบ HP ผู้เล่น
- **Phase 2 (Shop & Stats):** ระบบร้านค้า, เก็บเงิน, และการอัปเกรด Status
- **Phase 3 (Boss & Animation):** ใส่ Animation ท่าไม้ตาย และระบบ Boss Fight
