# แผนพัฒนาโปรเจกต์: Tinder for Food (The Dining Match)

**Theme:** Social / Casual / Utility
**Core Concept:** แก้ปัญหาโลกแตก "เย็นนี้กินไรดี?" ด้วยการปัดเลือกเมนูร่วมกันกับแฟนหรือเพื่อน

---

## 1. Gameplay Mechanics (ระบบการเล่น)

### The Swipe Deck (ระบบปัดเลือก)
- **Visual Menu:** แสดงการ์ดรูปอาหารขนาดใหญ่ ดูน่ากิน (Food Porn)
- **Constraint Filters:** ระบบจะคัดเลือกการ์ดมาให้ปัด *เฉพาะ* เมนูที่:
    - วัตถุดิบในตู้เย็นมีครบ (Link กับ Inventory)
    - ร้านอาหารใกล้บ้าน (กรณีสั่ง Delivery)
- **Coupling Mode:**
    - สร้าง Room ID แล้วชวนแฟนเข้ามา
    - ต่างคนต่างปัดในเครื่องตัวเอง
    - **It's a Match!:** เมื่อทั้งคู่ปัดขวาเมนูเดียวกัน -> แจ้งเตือนพร้อมโชว์สูตรทันที

---

## 2. Key Features

- **Pantry Inventory:** ระบบจัดการสต็อกวัตถุดิบ (ใส่ของที่มี เพื่อให้แอพแนะนำเมนู)
- **Shopping Generator:** ถ้า Match เมนูที่ "ของขาด" แอพจะลิสต์รายการของที่ต้องซื้อเพิ่มให้ทันที
- **Nearby Restaurants:** ถ้าขี้เกียจทำเอง ปุ่ม "สั่งเลย" จะค้นหาร้านที่มีเมนูนี้ใน Grab/Lineman (Deep Link)

---

## 3. Tech Stack

- **Frontend:** Flutter + **TinderCard Library** (swiping mechanics)
- **Backend:** Supabase Realtime (เพื่อให้สถานะการ Match เด้งทันทีทั้งสองเครื่อง)
- **AI:** Recommender System ง่ายๆ ที่เรียนรู้ว่าเราชอบกินเผ็ด/ไม่เผ็ด

---

## 4. Development Phases

- **Phase 1 (Deck):** หน้า UI ปัดการ์ด และฐานข้อมูลเมนูอาหาร
- **Phase 2 (Sync):** ระบบห้อง (Room) และการ Matching แบบ Real-time
- **Phase 3 (Pantry):** ระบบตัดสต็อกวัตถุดิบและแนะนำเมนูตามของที่มี
