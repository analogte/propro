# แผนพัฒนาโปรเจกต์: AI Stroke Detector (The Lifesaver)

**Theme:** HealthTech / Computer Vision / Audio Analysis
**Core Concept:** แอปพลิเคชันช่วยคัดกรองความเสี่ยงโรคหลอดเลือดสมอง (Stroke) เบื้องต้น ด้วยการวิเคราะห์ใบหน้าและเสียงที่มีความผิดปกติเพียงเล็กน้อย

**⚠️ Disclaimer:** เครื่องมือนี้เป็นเพียงการคัดกรองเบื้องต้น (Screening Tool) ไม่สามารถใช้แทนการวินิจฉัยของแพทย์ได้

---

## 1. System Architecture (สถาปัตยกรรมระบบ)

### Vision Analysis (วิเคราะห์ภาพ)
- **Facial Landmark Detection:** ใช้ **Google MediaPipe Face Mesh** (468 points) จับจุดบนใบหน้าแบบ Real-time
- **Asymmetry Calculation:** เปรียบเทียบระยะห่างของมุมปากซ้าย-ขวา ระหว่าง "หน้านิ่ง" กับ "ตอนยิ้ม" (ถ้ายิ้มแล้วมุมปากข้างหนึ่งไม่ขึ้น = สัญญาณอันตราย)
- **Eye Gaze Tracking:** ตรวจการตอบสนองของดวงตา (Eye Drooping)

### Audio Analysis (วิเคราะห์เสียง)
- **Spectral Analysis:** ให้ผู้ใช้พูดประโยค "The sky is blue" -> แปลงเสียงเป็น Spectrogram
- **Slurred Speech Detection:** ใช้ Deep Learning (CNN) ตรวจหาความ "อู้อี้" หรือจังหวะการพูดที่ผิดปกติ (Dysarthria)

---

## 2. Key Features

- **FAST Protocol:** ออกแบบ UX ตามหลักการแพทย์ FAST (Face, Arms, Speech, Time)
- **Emergency SOS:** ถ้าผลวิเคราะห์เป็น Red Alert -> นับถอยหลัง 10 วินาทีเพื่อโทรหา 1669 พร้อมส่งพิกัด GPS อัตโนมัติ
- **History Log:** บันทึกวิดีโอการทดสอบไว้ให้หมอดูที่โรงพยาบาล (หมอจะได้เห็นอาการตอนเกิดเหตุแรกๆ)

---

## 3. Tech Stack

- **Frontend:** Flutter + **CameraX / ARKit** (เข้าถึง Hardware กล้องลึกๆ)
- **AI (On-device):** **TensorFlow Lite** (รันโมเดลบนมือถือ 100% ไม่ส่งข้อมูลขึ้น Cloud เพื่อ Privacy และความเร็ว)
- **Backend:** Supabase (เก็บเฉพาะ Log การใช้งาน ไม่เก็บรูปหน้า)

---

## 4. Development Phases

- **Phase 1 (Face):** ระบบตรวจจับความเบี้ยวของใบหน้าด้วย Face Mesh
- **Phase 2 (Voice):** ระบบวิเคราะห์เสียงพูด (Speech Processing)
- **Phase 3 (SOS):** ระบบแจ้งเตือนฉุกเฉินและส่ง Location
