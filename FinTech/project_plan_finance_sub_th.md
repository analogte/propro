# แผนพัฒนาโปรเจกต์: The Anti-Subscription (The Leech Hunter)

**Theme:** Utility / Money Saving / Analytics
**Core Concept:** เครื่องมือสแกนหาและจัดการ "รายจ่ายแฝง" รายเดือน (Subscription) ที่คอยดูดเงินเราทีละนิด

---

## 1. Gameplay Mechanics (ระบบการเล่น)

### The Hunter (ระบบค้นหา)
- **SMS/Email Parsing:** (Advanced) ขอ Permission อ่าน SMS หรือ Email เพื่อหา Keyword เช่น "Spofity", "Netflix", "Payment Successful"
- **Manual Hunt:** ให้ผู้ใช้เลือกจากลิสต์บริการยอดนิยม 100+ เจ้า (Adobe, Youtube, Tinder, Gym)
- **Cost Aggregator:** รวมยอดให้เห็นชัดๆ ว่า "เดือนนึงคุณเสียค่าสมาชิกไป 3,500 บาท! (ปีละ 42,000 บาท)"

### The Killer (ระบบจัดการ)
- **Usage Tracker:** ให้ผู้ใช้ประเมิน (หรือเชื่อม API ถ้าทำได้) ว่าเดือนนี้ใช้งานไปกี่ครั้ง
- **Worth-it Score:** คำนวณความคุ้มค่า เช่น "Disney+ เดือนนี้ดูไปเรื่องเดียว = ตกชั่วโมงละ 200 บาท แนะนำให้ยกเลิก!"
- **Reminder:** แจ้งเตือนล่วงหน้า 3 วัน ก่อนจะถึงรอบตัดบัตรเครดิต ให้เราไหวตัวทันก่อนเสียเงิน

---

## 2. Key Features

- **Price Hike Alert:** แจ้งเตือนเมื่อบริการต่างๆ มีการ "แอบขึ้นราคา" (เช่น Youtube Premium ปรับราคา)
- **Alternative Finder:** แนะนำบริการอื่นที่ถูกกว่า หรือโปรโมชัน Family Plan ที่คุ้มกว่า

---

## 3. Tech Stack

- **Frontend:** Flutter (Data Visualization กราฟแท่งสวยๆ)
- **Backend:** Supabase (ฐานข้อมูลราคา Subscription Services)
- **Integration:** Gmail API (ถ้าจะทำฟีเจอร์อ่านเมล์) หรือรับ SMS OTP (บน Android)

---

## 4. Development Phases

- **Phase 1 (List):** ระบบบันทึก Subscription ด้วยมือ และ Dashboard สรุปยอด
- **Phase 2 (Reminder):** ระบบแจ้งเตือนล่วงหน้าก่อนตัดรอบบิล
- **Phase 3 (Scan):** (ยากสุด) ระบบอ่านข้อมูลจาก SMS/Email อัตโนมัติ
