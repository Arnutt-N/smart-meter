# รายงานตรวจเช็กความพร้อมก่อน Publish (Pre-Publish Readiness Report)

**วันที่ตรวจ:** 2026-11-30 12:32 (Asia/Bangkok)  
**n8n Instance:** `https://hrinno.app.n8n.cloud` (Project `Fol5dL3MIH5pwHBb`)  
**Workflow หลัก:** `Smart Meter Pilot | Main` (`z6hvz4pnGKGgWobH`)  
**สถานะปัจจุบัน:** `active: false` (ยังไม่ Publish — พร้อม Publish)

---

## 1. ผลการตรวจโครงสร้างและค่า Settings (`z6hvz4pnGKGgWobH`)

| รายการตรวจ | ผลลัพธ์ | รายละเอียดที่พบจริง |
| :--- | :---: | :--- |
| จำนวนโหนดทั้งหมด | PASS | **45 โหนด** (รวมสาย A, B1, B2, Webhook, Email Routing, Notification_Config และ Error Handler) |
| Triggers | PASS | **5 ตัว:** `Watch scan inbox`, `Watch inspection log`, `Run manually`, `Watch sheet webhook` (`POST /webhook/smart-meter-pilot`), `Catch workflow failure` (`errorTrigger`) |
| ความสมบูรณ์ของ Connections | PASS | `Missing targets: []`, `Orphan nodes: []` |
| การอ้างอิง `$('...')` ใน Code | PASS | `Broken $() refs: []` |
| Credentials ที่ผูกไว้ | PASS | `Missing credentials: []` (Google Sheets OAuth2, Google Sheets Trigger OAuth2, Google Gemini PaLM API, LINE `httpHeaderAuth`, Gmail OAuth2 ครบทุกโหนด) |
| `executeOnce: true` บนโหนดอ่านชีต | PASS | ครบทั้ง 7 โหนด (`Read scan inbox`, `Read meter register`, `Read existing cases`, `Read cases for screening`, `Read warranty rules`, `Read vendor directory`, `Read notification config`) |
| Production Settings | PASS | `timezone: "Asia/Bangkok"`, `saveManualExecutions: false`, `saveDataSuccessExecution: "none"`, `saveDataErrorExecution: "all"`, `executionTimeout: 180` |
| Error Handling | PASS | รวม `WF06_Error` เข้ามาใน workflow แล้ว และล้าง `settings.errorWorkflow` เพื่อไม่ให้ชนกัน; ตัวแยก `Smart Meter WF06 | Error` (`5IJ9AENz0EBtwkuf`) ถูก `unpublish` (`active: false`) แล้ว |

---

## 2. ผลการทดสอบก่อน Publish (`test_workflow` รอบล่าสุด)

> หมายเหตุ: รอบทดสอบก่อน Publish ใช้ `test_workflow` (`pinData`) เพื่อตรวจ logic ทุกเส้นทางบนเวอร์ชัน 45 โหนดล่าสุดโดยไม่เขียนข้อมูลทดสอบลง Google Sheets ที่ล้างสะอาดไว้แล้ว

| Execution ID | Trigger ที่ทดสอบ | เงื่อนไขที่จำลอง | ผลลัพธ์ |
| :---: | :--- | :--- | :---: |
| `37` | `Watch scan inbox` | สาย A: `T001` (พบในทะเบียน → `WAIT_HUMAN_CONFIRM`) และ `T999` (ไม่พบในทะเบียน → `REVIEW_INTAKE`) | `success` |
| `38` | `Watch inspection log` | สาย B1 (`CLAIM`, `FORWARD`, `REJECT`, `GUARDRAIL_OVERRIDE` → `NEEDS_REVIEW`, `MISSING_OR_INVALID_REVIEWER_EMAIL`) + สาย B2 (`APPROVE` → `CLAIM`/`FORWARD`, `APPROVE_REJECT` Override, `RETURN`) + `Notification_Config` (`ADMIN`, `APPROVER`, `REPAIR_TEAM`) | `success` |
| `39` | `Watch sheet webhook` | ทริกเกอร์ `POST` จาก Google Apps Script เข้าสาย A และสาย B | `success` |

---

## 3. หลักฐานการทดสอบเชื่อมต่อระบบจริงก่อนหน้า (Live Runtime Evidence)

| ระบบภายนอก | หลักฐาน Execution จริง | ผลลัพธ์ที่ยืนยันแล้ว |
| :--- | :--- | :--- |
| Google Sheets (อ่าน/เขียน/กันซ้ำ) | `16`, `18`, `19`, `28` (ล้างชีต), `35` (สร้าง `Notification_Config`) | อ่านและเขียน `Inspection_Log`, `Claim_Records`, `Audit_Log`, `Notification_Config` สำเร็จ |
| Google Gemini (`gemini-3.5-flash-lite`) | `18` | คัดกรอง `SM-T001` ได้ผล JSON ภาษาไทยและเหตุผลถูกต้อง |
| LINE Messaging API | `18`, `19`, `31` | ส่งข้อความจริงสำเร็จ (`sentMessages[0].id`: `642810793863938087`, `642810875887222955`, `642874681401279118`) |
| Error Trigger + Gmail (`hrinno.moj@gmail.com`) | `31` | ทริกเกอร์ Error ในโหมด Production สำเร็จ |

---

## 4. รายการตรวจขั้นสุดท้ายก่อนกด Publish (Go-Live Checklist)

1. ตรวจสอบแท็บ **`Notification_Config`** ใน Google Sheets (`1rXZEFFPZtLRoS8L9S7G-7K86evbBNFqSynpzDyhDqXU`) และเพิ่ม/เปิดใช้งานอีเมลตามบทบาท `ADMIN`, `APPROVER`, `REPAIR_TEAM`
2. ตรวจสอบว่าไม่มีแถวทดสอบค้างใน `Inspection_Log`, `Claim_Records`, `Repair_Records`, `Audit_Log` (หากมีแถว `WF06-31` จากรอบทดสอบ Error ให้ลบออกก่อนเริ่มใช้งานจริง)
3. (ถ้าต้องการทำงานทันทีแบบ Real-time) ตั้งค่า Google Apps Script (`onSheetEvent`) พร้อม Installable Triggers (`On change`, `On edit`) ชี้มาที่ `https://hrinno.app.n8n.cloud/webhook/smart-meter-pilot`
4. กด **Publish (`active: true`)** บน `Smart Meter Pilot | Main` (`z6hvz4pnGKGgWobH`)
