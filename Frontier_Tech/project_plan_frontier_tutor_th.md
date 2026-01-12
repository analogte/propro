# แผนพัฒนาโปรเจกต์: The Coding Tutor (Debugger Pro)

**Theme:** EdTech / Compiler / LLM
**Core Concept:** ติวเตอร์สอนเขียนโค้ดที่ไม่ได้แค่ "บอกคำตอบ" แต่สอนวิธีคิด "แก้ไขบั๊ก" แบบ Socratic Method

---

## 1. System Architecture (สถาปัตยกรรมระบบ)

### The Runtime (สนามเด็กเล่น)
- **WebAssembly (Wasm):** ฝัง Python Runtime (Pyodide) หรือ JS Engine ลงในแอป Flutter เพื่อให้รันโค้ดได้แบบ Offline บนมือถือ
- **Output Stream:** จับ stdout/stderr เพื่อแสดงผลการรันโค้ดและ Error Message แบบ Real-time

### The Pedagogical AI (ครู AI)
- **AST Parser:** แปลงโค้ดของ User เป็นโครงสร้างต้นไม้ (Abstract Syntax Tree) เพื่อทำความเข้าใจ Logic Flow จริงๆ
- **Error Injection Analysis:** AI วิเคราะห์ว่า User ผิดตรงไหน (เช่น ลืม indent, ใช้ตัวแปรผิด scope)
- **Guidance System:** แทนที่จะแก้โค้ดให้ -> AI จะ Generate "คำใบ้" (Hint) เป็นลำดับขั้น
    - Hint 1: *"ลองดู Loop `for` บรรทัดที่ 3 สิ มีอะไรแปลกๆ ไหม?"*
    - Hint 2: *"ตัวแปร `i` ถูกประกาศไว้ข้างนอก Loop หรือเปล่า?"*
    - Solution: (ให้กดดูเมื่อยอมแพ้แล้วเท่านั้น)

---

## 2. Key Features

- **Interactive Lessons:** บทเรียนแบบแชทคุยกัน เขียนโค้ดสลับกับตอบคำถาม
- **Code Visualization:** (Advanced) วาด Diagram การทำงานของ Memory/Variable ให้เห็นภาพจริงว่าค่า `x` เปลี่ยนไปยังไงในแต่ละ Loop
- **Offline Mode:** เรียนได้ทุกที่ (บนเขา/ในรถไฟใต้ดิน) เพราะ Compiler อยู่ในเครื่อง

---

## 3. Tech Stack

- **Frontend:** Flutter + **CodeMirror/Monaco Editor** (Embedded WebView สำหรับ Code Editor สวยๆ)
- **Engine:** **Pyodide** (Python on WASM)
- **AI Model:** **Gemini 1.5 Flash** (เร็วและถูก เหมาะกับงาน Chat ตอบโต้ทันที)

---

## 4. Development Phases

- **Phase 1 (IDE):** สร้าง Code Editor บนมือถือที่รัน Python ได้
- **Phase 2 (Tutor):** เชื่อมต่อ LLM เพื่อวิเคราะห์ Error Message
- **Phase 3 (Socratic):** ปรับแต่ง Prompt ให้ AI สอนแบบตั้งคำถาม (Chain-of-Thought)
