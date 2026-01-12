# แผนพัฒนาโปรเจกต์: The Hyper-Local Guide

**Theme:** Insightful / Authentic / Exclusive
**Core Concept:** เจาะลึกข้อมูลจากคนท้องถิ่น (Local) เพื่อหนีกับดักนักท่องเที่ยว (Tourist Traps)

---

## 1. Gameplay Mechanics (ระบบการเล่น)

### Data Mining (การขุดข้อมูล)
- **Source:** AI จะ Scan แพลตฟอร์มท้องถิ่นโดยเฉพาะ (เช่น *Naver Map* เกาหลี, *Dianping* จีน, *Tablelog* ญี่ปุ่น)
- **Translation:** แปลรีวิวเหล่านั้นเป็นภาษาไทย และสรุปใจความสำคัญ (เช่น "ร้านนี้อร่อยแต่ป้าเจ้าของดุ", "ต้องจองล่วงหน้า 3 วัน")
- **Rating Gap:** เปรียบเทียบ Rating ของคนท้องถิ่น vs นักท่องเที่ยว (ถ้าร้านไหนฝรั่งให้ 5 ดาว แต่คนญี่ปุ่นให้ 2 ดาว -> AI เตือนว่า Tourist Trap!)

### Crowd Avoidance (หนีคน)
- **Real-time Traffic:** ดึงข้อมูลความหนาแน่นคน (Google Popular Times)
- **Suggestion:** "ตอนนี้วัด Sensoji คนแน่นมาก... ลองไปวัดข้างๆ สิ สวยเหมือนกันแต่ไม่มีคนเลย"

---

## 2. Key Features

- **Menu Decoder:** ถ่ายรูปเมนูภาษาญี่ปุ่น/จีน -> AI แปล + บอกว่า **"จานไหนคือ Signature ที่คน local สั่งเยอะที่สุด"**
- **Etiquette tips:** แจ้งธรรมเนียมควรรู้ของร้านนั้นๆ (เช่น ห้ามถ่ายรูป, ต้องถอดรองเท้า, ห้ามแชร์อาหาร)

---

## 3. Tech Stack

- **Frontend:** Flutter (Map Inteface)
- **AI:**
    - **Language Models (LLMs):** ระบบแปลภาษาที่เข้าใจ Slang วัยรุ่นท้องถิ่น
- **APIs:** Google Places API + SerpApi (สำหรับดึงข้อมูลเว็บท้องถิ่น)

---

## 4. Development Phases

- **Phase 1 (Miner):** ระบบดึงข้อมูลจากแหล่งท้องถิ่นและแปลภาษา
- **Phase 2 (Gap Analysis):** อัลกอริทึมเปรียบเทียบคะแนน Local vs Tourist
- **Phase 3 (Decoder):** ระบบแปลเมนูและแนะนำจานเด็ด
