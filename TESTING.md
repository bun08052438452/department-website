# รายงานผลการทดสอบเว็บไซต์ (TESTING.md)

เอกสารนี้จัดทำโดย **สมาชิก 4** บน Branch `test-website` เพื่อตรวจสอบความถูกต้องของเว็บไซต์ `department-website` ก่อนและหลังรวมเข้าสู่ Branch `main`

## 1. ขอบเขตการทดสอบ
- ตรวจสอบโครงสร้างไฟล์ HTML และ CSS (`index.html`, `course.html`, `activities.html`, `css/style.css`)
- ตรวจสอบการเชื่อมโยงลิงก์เมนูหลัก (Navbar) และส่วนท้าย (Footer)
- ตรวจสอบการแสดงผลภาษาไทย (`UTF-8`)
- ตรวจสอบการทำงานของตัวกรองหมวดหมู่กิจกรรม (JavaScript) ในหน้า `activities.html`
- ตรวจสอบการรองรับหน้าจอขนาดเล็ก (Responsive Design)

## 2. รายการตรวจสอบ (Test Checklist)

| ลำดับ | รายการทดสอบ | ไฟล์ที่เกี่ยวข้อง | ผลการทดสอบ |
| :---: | :--- | :--- | :---: |
| 1 | เปิดหน้าแรกและแสดง Hero, สถิติ, จุดเด่น, ตารางทีม | `index.html` | ✅ ผ่าน |
| 2 | เปิดหน้าแนะนำหลักสูตร แสดง ปวช./ปวส. รายวิชา และอาชีพ | `course.html` | ✅ ผ่าน |
| 3 | เปิดหน้ากิจกรรม แสดงการ์ดกิจกรรมและตารางกำหนดการ | `activities.html` | ✅ ผ่าน |
| 4 | ลิงก์เมนูเชื่อมโยงระหว่าง `index.html`, `course.html`, `activities.html` | ทุกหน้า | ✅ ผ่าน |
| 5 | โหลดสไตล์ชีตกลาง `css/style.css` ถูกต้อง | ทุกหน้า | ✅ ผ่าน |
| 6 | ปุ่มกรองหมวดหมู่ (ทั้งหมด / อบรม / แข่งขัน / ข่าวสาร) | `activities.html` | ✅ ผ่าน |
| 7 | แสดงผลภาษาไทยไม่เพี้ยน (`<meta charset="UTF-8">`) | ทุกหน้า | ✅ ผ่าน |
| 8 | เมนูและการ์ดปรับขนาดอัตโนมัติบนหน้าจอแคบ (`@media max-width: 720px`) | `css/style.css` | ✅ ผ่าน |
| 9 | ลิงก์ไป GitHub Repository เปิดหน้าใหม่ได้อย่างปลอดภัย (`rel="noopener noreferrer"`) | ทุกหน้า | ✅ ผ่าน |

## 3. การตรวจสอบกระบวนการ Git & GitHub
- มี Repository `department-website` พร้อมไฟล์ `README.md`
- มี Issues 4 รายการ แบ่งหน้าที่ครบทั้ง 4 บทบาท
- แยกพัฒนา 4 Branch: `feature-home`, `feature-course`, `feature-activities`, `test-website`
- เปิด Pull Request และตรวจสอบโค้ดก่อน Merge เข้าสู่ Branch `main`
- คงเหลือ Branch ของแต่ละส่วนงานไว้เป็นหลักฐานการทำงานของทีม

## 4. ข้อเสนอแนะเพิ่มเติม
- สามารถแก้ไขชื่อสมาชิก 2–4 ในตารางทีมให้เป็นชื่อเพื่อนร่วมทีมจริง และเชิญเป็น Collaborators บน GitHub ได้ในหน้า Settings → Collaborators
- สามารถเปิดใช้งาน **GitHub Pages** (Settings → Pages → Branch `main` / root) เพื่อเผยแพร่เว็บไซต์ออนไลน์จริงได้ทันที
