# แผนพัฒนาโปรเจกต์: The Meeting Co-pilot (Corporate Jarvis)

**Theme:** Productivity / Enterprise AI / Real-time Assistance
**Core Concept:** ผู้ช่วย AI ในห้องประชุมที่ไม่ได้แค่ "จดบันทึก" แต่ช่วย "คิดและโต้แย้ง" แบบ Real-time

---

## 1. System Architecture (สถาปัตยกรรมระบบ)

### The Listener (หูทิพย์)
- **Audio Stream:** รับเสียงจาก Mic (หรือ Virtual Audio Driver ถ้าประชุมผ่าน Zoom/Teams)
- **Speaker Diarization:** แยกแยะเสียงคนพูดว่าใครเป็นใคร (Boss, Me, Client)
- **Live Transcription:** แปลงเสียงเป็นข้อความ Real-time (ใช้ Google Speech-to-Text หรือ Whisper Turbo)

### The Context Engine (สมองกล)
- **RAG (Retrieval-Augmented Generation):** เมื่อมีคีย์เวิร์ดสำคัญ (เช่น "Project Titan", "งบไตรมาส 3") -> AI จะไปค้น Second Brain ของเราทันที
- **Active Suggestion:** ขึ้น Pop-up ที่หน้าจอ:
    - 💡 *"มีอีเมลจากคุณ John เมื่อวาน พูดถึงเรื่องนี้ไว้ว่า..."*
    - ⚠️ *"ตัวเลขที่เขาพูดไม่ตรงกับรายงานล่าสุด (รายงานบอก 50M, เขาพูด 60M)"*

---

## 2. Key Features

- **Instant Fact Check:** ตรวจสอบความถูกต้องของข้อมูลที่ถูกพูดในที่ประชุมทันที
- **Action Item Extraction:** จับประโยคคำสั่ง (Imperative Sentences) เช่น "คุณ A ช่วยตามเรื่องนี้หน่อย" -> สร้าง To-do List ให้คุณ A อัตโนมัติ
- **Auto-Email:** จบประชุม -> กด 1 ปุ่ม -> ส่งสรุปการประชุมให้ทุกคนทางอีเมล

---

## 3. Tech Stack

- **Frontend:** Flutter Desktop (Windows/Mac) เพราะต้องรันไปพร้อมกับ Zoom/Teams
- **AI Model:** **Gemini 1.5 Pro** (เพราะ Context Window กว้างมาก ใส่เอกสารทั้งบริษัทเข้าไปประมวลผลได้)
- **Database:** Vector Database (Supabase pgvector) สำหรับเก็บ Knowledge Base ของบริษัท

---

## 4. Development Phases

- **Phase 1 (Scribe):** ระบบจดบันทึกและแยกเสียงคนพูด
- **Phase 2 (Recall):** ระบบค้นหาเอกสารที่เกี่ยวข้องแบบ Real-time
- **Phase 3 (Active):** ระบบ Fact Check และแจ้งเตือนข้อผิดพลาด
