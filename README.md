# n8n Thai Templates 🇹🇭⚡

> รวม n8n workflow templates สำหรับธุรกิจไทย — LINE OA, Google Sheets, ระบบนัดหมาย, ออกใบเสร็จอัตโนมัติ พร้อม import ใช้งานได้ทันที

[![n8n](https://img.shields.io/badge/n8n-1.x-FF6D5A?logo=n8n)](https://n8n.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

## ทำไมต้อง n8n?

- **Self-hosted** — ข้อมูลไม่ออกนอกองค์กร ปลอดภัยตาม PDPA
- **ฟรี** — Open source, ไม่มีค่า license
- **400+ Integrations** — เชื่อมต่อแอปได้เกือบทุกตัว
- **Visual Workflow** — ลาก-วาง ไม่ต้องเขียนโค้ด

อ่านเพิ่ม: [n8n คืออะไร — คู่มือสำหรับมือใหม่](https://chercode.com/blog/n8n-guide-thai)

---

## 📦 Templates

### 1. LINE OA Auto-Reply
**ไฟล์:** `workflows/line-oa-auto-reply.json`

ตอบข้อความลูกค้าใน LINE OA อัตโนมัติ ตาม keyword ที่ตั้งไว้

```
LINE Webhook → Switch (keyword) → LINE Reply → Log to Sheet
```

**ใช้กับ:** ร้านค้า, คลินิก, ร้านอาหาร ที่ต้องการตอบคำถามเบื้องต้นอัตโนมัติ

---

### 2. LINE OA → Google Sheets
**ไฟล์:** `workflows/line-to-google-sheets.json`

บันทึกข้อความ/ออเดอร์จาก LINE OA ลง Google Sheets อัตโนมัติ

```
LINE Webhook → Parse Message → Google Sheets (Append Row)
```

**ใช้กับ:** ร้านค้าที่รับออเดอร์ผ่าน LINE แล้วต้องจดลง Sheet ด้วยมือ

อ่านเพิ่ม: [เชื่อม LINE OA กับ Google Sheets ด้วย n8n](https://chercode.com/blog/line-oa-google-sheets-automation)

---

### 3. ระบบนัดหมายอัตโนมัติ (Appointment Reminder)
**ไฟล์:** `workflows/appointment-reminder.json`

ส่ง LINE แจ้งเตือนลูกค้า 24 ชม. ก่อนนัดหมาย ลด No-show

```
Cron (ทุกเช้า) → Google Sheets (ดึงนัดวันพรุ่งนี้) → LINE Push Message
```

**ใช้กับ:** คลินิก, สปา, ฟิตเนส, ร้านเสริมสวย

อ่านเพิ่ม: [ระบบจองออนไลน์ผ่าน LINE](https://chercode.com/blog/line-booking-system)

---

### 4. ออกใบเสร็จอัตโนมัติ (Auto Invoice)
**ไฟล์:** `workflows/auto-invoice.json`

สร้าง Invoice PDF อัตโนมัติเมื่อมีออเดอร์ใหม่ ส่งให้ลูกค้าทาง Email/LINE

```
Google Sheets (New Row) → Generate PDF → Send Email + LINE Notify
```

**ใช้กับ:** ธุรกิจที่ออกใบเสร็จด้วยมือทุกวัน

อ่านเพิ่ม: [ระบบออกใบเสร็จอัตโนมัติ](https://chercode.com/blog/automated-invoice-system)

---

### 5. Form → CRM Pipeline
**ไฟล์:** `workflows/form-to-crm.json`

รับข้อมูลจากฟอร์มเว็บไซต์ → สร้าง Lead ใน CRM → แจ้งทีมขาย

```
Webhook (Form Submit) → Google Sheets → LINE Notify (แจ้งทีม) → Email (ขอบคุณลูกค้า)
```

**ใช้กับ:** ทุกธุรกิจที่มีฟอร์มบนเว็บไซต์

---

### 6. Social Media Auto-Post
**ไฟล์:** `workflows/social-auto-post.json`

โพสต์ content เดียวกันลง Facebook + LINE OA Broadcast อัตโนมัติ

```
Google Sheets (Content Calendar) → Cron → Facebook Page Post + LINE Broadcast
```

**ใช้กับ:** ทีมการตลาดที่โพสต์ content หลายช่องทาง

---

## วิธีใช้

### Import ใน n8n

1. เปิด n8n → Menu → Import from File
2. เลือกไฟล์ `.json` จากโฟลเดอร์ `workflows/`
3. ตั้งค่า Credentials (LINE, Google Sheets, Email)
4. Active workflow

### ตั้งค่า Credentials ที่ต้องใช้

| Service | วิธีได้ |
|---------|--------|
| LINE Messaging API | [LINE Developers Console](https://developers.line.biz/) → สร้าง Provider + Channel |
| Google Sheets | n8n → Credentials → Google Sheets → OAuth2 |
| Gmail / SMTP | n8n → Credentials → Email → App Password |
| Facebook Page | n8n → Credentials → Facebook → Page Access Token |

## n8n vs Make vs Zapier

| | n8n | Make | Zapier |
|---|---|---|---|
| ราคา | **ฟรี** (self-hosted) | $9/mo+ | $20/mo+ |
| Self-hosted | ✅ | ❌ | ❌ |
| PDPA (ข้อมูลไม่ออกองค์กร) | ✅ | ❌ | ❌ |
| Integrations | 400+ | 1,000+ | 5,000+ |
| Code Node | ✅ JavaScript/Python | ❌ | ❌ |

อ่านเพิ่ม: [n8n vs Make เปรียบเทียบ](https://chercode.com/blog/n8n-vs-make-comparison)

## Self-Hosting n8n

```bash
# Docker (แนะนำ)
docker run -d --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  n8nio/n8n

# เปิด http://localhost:5678
```

## Contributing

พบข้อผิดพลาด หรืออยากเพิ่ม template? ยินดีรับ PR ครับ!

1. Fork repo → สร้าง branch → เพิ่ม workflow JSON ใน `workflows/`
2. อัปเดต README → สร้าง PR

## Author

**Cher** — Full-Stack Developer & Founder of [CherCode](https://chercode.com)

[รับทำเว็บไซต์](https://chercode.com/website) AI และ Automation สำหรับธุรกิจไทย

- [chercode.com](https://chercode.com)
- [n8n Automation Service](https://chercode.com/automation/n8n) — รับตั้งค่า n8n สำหรับธุรกิจ
- [Make Automation](https://chercode.com/automation/make)
- [LINE Automation](https://chercode.com/automation/line)
- [AI Chatbot](https://chercode.com/ai/chatbot)

### บทความ n8n & Automation
- [n8n คืออะไร — คู่มือมือใหม่](https://chercode.com/blog/n8n-guide-thai)
- [n8n vs Make เปรียบเทียบ](https://chercode.com/blog/n8n-vs-make-comparison)
- [n8n vs Make vs Zapier](https://chercode.com/blog/n8n-vs-make-vs-zapier)
- [เชื่อม LINE OA กับ Google Sheets](https://chercode.com/blog/line-oa-google-sheets-automation)
- [LINE OA Automation 10 Use Cases](https://chercode.com/blog/line-oa-automation-use-cases)
- [คำนวณ ROI ระบบ Automation](https://chercode.com/blog/automation-roi)
- [CRM Automation คืออะไร](https://chercode.com/blog/crm-automation-guide)

## License

MIT License

---

*สร้างด้วย ⚡ โดย [CherCode](https://chercode.com) — รับทำระบบ Automation สำหรับธุรกิจไทย*
