# แบบฝึกหัด: การประมวลผลพร้อมกันในโปรแกรมเครือข่าย (Concurrent Network Programming)

รายวิชา: [การเขียนโปรแกรมเครือข่ายคอมพิวเตอร์]
เสนอ: [อาจารย์ศิวกุล คุณสุข]
จัดทำโดย: [นางสาวธัญรัตน์ พูนทอง] รหัสนักศึกษา [6714951018]

---

## 📌 สรุปแบบฝึกหัด
Repository นี้จัดทำขึ้นเพื่อส่งแบบฝึกหัดเรื่อง Concurrency ในเครือข่ายคอมพิวเตอร์ ประกอบไปด้วย 2 ส่วนหลักคือ:
1. **Multithreading** - การดาวน์โหลดข้อมูลพร้อมกันด้วยการแบ่ง Thread
2. **Asynchronous Programming** - การใช้ `asyncio` และ `aiohttp` เพื่อดึงข้อมูลแบบไม่บล็อกการทำงาน (Non-blocking I/O)

---

## 📁 โครงสร้างโปรเจกต์
- [📂 Multithreading](./Multithreading) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 1
- [📂 Asynchronous](./Asynchronous) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 2

---

## ⚙️ วิธีการทดสอบและรันโปรแกรม

### 1. การติดตั้งไลบรารีที่จำเป็น
```bash
# สำหรับ Multithreading
pip install requests

# สำหรับ Asynchronous
pip install aiohttp
```

### 2. การรันแบบฝึกหัดที่ 1 (Multithreading)
```bash
python Multithreading/Multithreading.py
```

### 3. การรันแบบฝึกหัดที่ 2 (Asynchronous)
```bash
python Asynchronous/Asynchronous.py
```

---

## 📸 ผลการทำงานและคำอธิบาย

### 🔴 แบบฝึกหัดที่ 1: Multithreading
ใช้ไลบรารี `threading` ในการเริ่มดาวน์โหลดหน้าเว็บต่าง ๆ พร้อมกันในเวลาเดียว โดยไม่ต้องรอให้อีกงานเสร็จสิ้นก่อน

**ภาพผลลัพธ์การรัน:**
<img width="970" height="170" alt="Screenshot 2026-12-11 122716" src="https://github.com/user-attachments/assets/548123db-7632-40a9-b726-adefabc8f965" />

คำอธิบายภาพ: จากภาพด้านบน จะสังเกตเห็นว่าการพิมพ์ข้อความ `Starting download` สำหรับทุก URL เกิดขึ้นไล่เลี่ยกันทันที ซึ่งแสดงให้เห็นว่า Threads ได้ทำหน้าที่ทำงานขนานกันไปพร้อม ๆ กัน

---

### 🔵 แบบฝึกหัดที่ 2: Asynchronous Programming (Asyncio)
เป็นการพัฒนาแบบไม่ซิงโครนัส โดยการนำไลบรารี `asyncio` และ `aiohttp` เข้ามาช่วยจัดการงานที่ต้องรอข้อมูลเครือข่ายโดยใช้ทรัพยากรระบบน้อยกว่าการใช้ Thread

**ภาพผลลัพธ์การรัน:**
<img width="640" height="152" alt="Screenshot 2026-12-11 123142" src="https://github.com/user-attachments/assets/a1f2e45f-ee8c-4a91-8ce5-feb0b1982f19" />

คำอธิบายภาพ: โปรแกรมสามารถรันงานพร้อมกันได้โดยทำงานภายใต้ Event Loop ตัวเดียว ช่วยลดภาระการจัดสรรหน่วยความจำและ CPU ประสิทธิภาพสูงกว่าในการทำงานระดับที่ปริมาณ connection สูง
