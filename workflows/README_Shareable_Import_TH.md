# คู่มือนำเข้า Smart Meter Pilot (shareable)

ไฟล์: `WF_Pilot_Main.shareable.json` — เป็น workflow ที่ import เข้า n8n ได้ทันที มี 45 nodes, 37 connections ทำความสะอาดแล้ว (ไม่มี credential และไม่มีข้อมูลระบุตัวตนของผู้ส่ง) จึงต้อง **สร้าง credential เอง** และ **เติมข้อมูลที่แทนด้วย placeholder เอง** ก่อนใช้งานจริง

---

## 1. นำเข้า workflow

1. เปิด n8n ของคุณเอง
2. เมนูซ้ายบน → **Import from File** (หรือเมนู ⋯ → Import)
3. เลือกไฟล์ `WF_Pilot_Main.shareable.json`
4. workflow ชื่อ **Smart Meter Pilot | Main** จะปรากฏ — ยัง **ยัง active ไม่ได้** จนกว่าจะเติม credential ครบ

---

## 2. สร้าง credential (ทำใน n8n ของคุณเอง)

ไปที่ **Credentials → Add credential** สร้าง 4 ชนิด ตามที่ workflow ใช้:

| ชนิด credential | ใช้กี่ node | วิธีสร้าง |
|---|---|---|
| `Google Sheets OAuth2` | 16 | เลือกชนิดนี้ → ล็อกอินบัญชี Google ของคุณ → อนุญาต |
| `Google Sheets Trigger OAuth2` | 2 | เลือกชนิดนี้ → ล็อกอินบัญชี Google ของคุณ → อนุญาต |
| `Gmail OAuth2` | 3 | เลือกชนิดนี้ → ล็อกอินบัญชี Google → อนุญาต |
| `Google Gemini (PaLM) API` | 1 | เอาคีย์จาก Google AI Studio ของคุณ → ใส่ |
| `Header Auth` (LINE) | 2 | ตั้งชื่อ credential ว่า LINE → ใส่ LINE Channel Access Token ของคุณในรูปแบบ header `Authorization: Bearer <token>` |

หมายเหตุ: ตัวเลขรวมทุก node ที่ต้องใช้ credential = 24 node (บาง node ใช้ซ้ำชนิดเดียวกัน)

---

## 3. ผูก credential เข้าแต่ละ node

เปิดแต่ละ node ที่มีไอคอน credential (สีเตือน) แล้วเลือก credential ที่สร้างไว้ในข้อ 2:

- ทุก node Google Sheets → เลือก `Google Sheets OAuth2` หรือ `Google Sheets Trigger OAuth2`
- node `Call Gemini screening` → เลือก `Google Gemini (PaLM) API`
- node `Send LINE screening alert` และ `Send LINE approval alert` → เลือก `Header Auth` (LINE)
- node `Send screening email`, `Send approval email`, `Email workflow administrator` → เลือก `Gmail OAuth2`

---

## 4. เติมข้อมูลแทน placeholder

ค้นหาใน workflow (Ctrl+F) แล้วแทนที่แต่ละ placeholder ด้วยข้อมูลจริงของคุณ:

| Placeholder | จำนวน | แทนด้วย |
|---|---|---|
| `<GOOGLE_SHEET_ID>` | 18 | ID ของ Google Sheet ที่คุณสร้างเอง (ส่วนที่อยู่ระหว่าง `/d/` กับ `/edit` ใน URL) |
| `<LINE_USER_OR_GROUP_ID>` | 2 | LINE userId (U...) หรือ groupId (C...) ที่จะปลายทางการแจ้งเตือน |
| `<ADMIN_EMAIL>` | 3 | อีเมลผู้ดูแลระบบของคุณ |
| `<WEBHOOK_ID_MAIN>` | 1 | ปล่อยเป็นค่าเดิมได้ หรือให้ n8n สร้าง webhook ใหม่เอง |
| `<WEBHOOK_ID_SCREEN_EMAIL>` | 1 | เช่นเดียวกัน |
| `<WEBHOOK_ID_APPROVAL_EMAIL>` | 1 | เช่นเดียวกัน |
| `<WEBHOOK_ID_ERROR>` | 1 | เช่นเดียวกัน |

หมายเหตุ webhook: `webhookId` ที่เป็น placeholder สามารถเปิด node `Watch sheet webhook` แล้ว **บันทึก (Save)** ให้ n8n สร้าก webhookId ใหม่ให้อัตโนมัติได้

---

## 5. เตรียม Google Sheet

workflow อ้างถึง sheet ชื่อเหล่านี้ในไฟล์เดียวกัน (สร้างแท็บให้ครบ):

- `Scan_Inbox`
- `Meter_Master`
- `Inspection_Log`
- `Audit_Log`
- `Warranty_Rules`
- `Vendor_Master`
- `Claim_Records`
- `Repair_Records`
- `Notification_Config`

โครงสร้างคอลัมน์ของแต่ละแท็บ ดูได้จาก node Google Sheets ที่เกี่ยวข้อง (หัวข้อ columns ในแต่ละ node)

---

## 6. ทดสอบและใช้งาน

1. คลิก **Save**
2. ทดสอบด้วย **Test workflow** หรือเปิด manual trigger `Run manually`
3. เมื่อ credential ครบและ placeholder ถูกเติมแล้ว → เปิด **Active**
4. ตรวจ webhook URL ที่ได้จาก node `Watch sheet webhook` แล้วผูกกับ Apps Script trigger ของ Google Sheet (ถ้าใช้)

---

## ข้อควรระวัง

- ไฟล์นี้ไม่มี secret ใด ๆ ติดมา — ปลอดภัยในการแชร์ แต่ผู้รับต้องสร้าง credential เองเสมอ
- อย่า commit ไฟล์ที่กรอก credential/ข้อมูลจริงแล้ว ลง git สาธารณะ
- ตรวจสอบสิทธิ์ Google Sheet ให้เฉพาะบัญชีที่ใช้งานจริง