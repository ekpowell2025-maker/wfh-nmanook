# คู่มืออัปโหลด WFH nmanook ขึ้น Cloudflare Pages

## 1. อัปโหลดหน้าเว็บขึ้น Cloudflare Pages (ใช้ได้ทันที ได้ HTTPS!)
1. เข้าไปที่ https://dash.cloudflare.com → เมนู **Workers & Pages** → **Create** → แท็บ **Pages** → **Upload assets**
2. ตั้งชื่อโปรเจกต์ (เช่น `wfh-nmanook`)
3. อัปโหลดไฟล์ `wfh-nmanook-cloudflare.zip` (หรือลากโฟลเดอร์ที่มี `index.html` วางได้เลย)
4. กด **Deploy site** → จะได้ลิงก์ `https://wfh-nmanook.pages.dev` พร้อม HTTPS ซึ่งทำให้กล้อง Selfie และ GPS บนมือถือใช้งานได้ทันที

> หมายเหตุ: ไฟล์ `index.html` ที่อยู่ชั้นบนสุดทำงานได้ทันทีแบบ Client-side (เก็บข้อมูลชั่วคราวในเบราว์เซอร์)

## 2. โฟลเดอร์ `backend/` (Express + MySQL + express-session)
Cloudflare Pages รองรับเฉพาะไฟล์ Static Frontend และไม่รันเซิร์ฟเวอร์ Express + MySQL โดยตรง จึงแยกไฟล์ Backend ไว้ในโฟลเดอร์ `backend/` สำหรับนำไปรันบนโฮสต์ Node.js (เช่น VPS, Railway, Render) หรือรันในเครื่องโรงเรียน:

1. นำเข้า `backend/schema.sql` ลงใน MySQL
2. คัดลอก `backend/.env.example` เป็น `backend/.env` แล้วกรอกข้อมูลฐานข้อมูล + `CLIENT_ORIGIN=https://wfh-nmanook.pages.dev`
3. รันคำสั่ง:
   ```bash
   cd backend
   npm install
   node seed.js
   npm start
   ```
