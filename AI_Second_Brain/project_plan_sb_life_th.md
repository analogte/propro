# แผนพัฒนาโปรเจกต์: The Personal Wikipedia (Life Logger)

**Theme:** Journaling / Mental Health / Digital Legacy
**Core Concept:** แพลตฟอร์มเก็บความทรงจำที่ "มีชีวิต" เปลี่ยนข้อมูล Digital Footprint ให้กลายเป็นชีวประวัติส่วนตัว

---

## 1. System Architecture (สถาปัตยกรรมระบบ)

### The Aggregator (เครื่องดูดความทรงจำ)
- **Connectors:** เชื่อมต่อ APIs ต่างๆ:
    - **Google Photos:** ดึงรูปพร้อม Location/Date
    - **Spotify:** ดึงเพลงที่ฟังบ่อยในช่วงนั้น
    - **Calendar:** ดึงนัดหมายและกิจกรรมที่ทำ
    - **Location History:** ดึงเส้นทางการเดินทาง
- **Timeline Gen:** นำข้อมูลทั้งหมดมาร้อยเรียงเป็นเส้นเวลาเดียว (Unified Timeline)

### The Biographer (นักเขียนชีวประวัติ)
- **Daily Recap:** AI สรุปจบวัน: *"วันนี้คุณดูยุ่งนะ มีประชุม 5 ที่ แต่ก็ได้กินกาแฟร้านโปรดตอนบ่าย ฟังเพลง Jazz ตลอดทางกลับบ้าน"*
- **Conversation Mode:** คุยกับ AI เพื่อระลึกความหลัง:
    - User: *"จำได้ไหม ทริปเชียงใหม่ปีที่แล้ว ฉันพักที่ไหนนะ?"*
    - AI: *"คุณพักที่ The Inside House ครับ แถมยังบ่นในโน้ตด้วยว่ากาแฟไม่อร่อย"*

---

## 2. Key Features

- **On This Day:** แจ้งเตือนความทรงจำในอดีต แต่ไม่ได้แค่โชว์รูป -> AI จะเล่าเรื่องราวประกอบด้วย
- **Mood Tracking:** วิเคราะห์อารมณ์จากสไตล์การพิมพ์และเพลงที่ฟัง เพื่อทำกราฟสุขภาพจิตระยะยาว
- **Yearly Book:** สิ้นปี กดปุ่มเดียว -> Generate PDF หนังสือสรุปชีวิต 1 ปี พร้อมรูปประกอบ (พิมพ์ออกมาเก็บได้เลย)

---

## 3. Tech Stack

- **Frontend:** Flutter (Mobile Focus เน้นความสวยงามและ Private)
- **AI Model:** **Gemini 1.5 Pro** (Multimodal: เก่งเรื่องดูรูปแล้วอธิบายความรู้สึก)
- **Privacy:** ข้อมูล Sensitive ทั้งหมดเข้ารหัส (Encryption) และประมวลผล Local-first ถ้าทำได้

---

## 4. Development Phases

- **Phase 1 (Timeline):** ระบบดึงข้อมูลจาก Photos/Calendar มาแสดงผล
- **Phase 2 (Chat):** ระบบ RAG เพื่อให้คุยตอบโต้กับความทรงจำได้
- **Phase 3 (Story):** ระบบ AI เขียนสรุปรายวันและรายปี (Narrative Generation)
