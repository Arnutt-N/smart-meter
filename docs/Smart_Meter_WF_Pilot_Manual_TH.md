# คู่มือระบบ Smart Meter (WF Pilot Main) ฉบับสมบูรณ์สำหรับผู้ใช้งานทั่วไป (Non-IT)

เอกสารฉบับนี้จัดทำขึ้นเพื่ออธิบายการทำงานของระบบ **Smart Meter Pilot (`Smart Meter Pilot | Main`)** บน **n8n Cloud** โดยอ้างอิงจากใบงาน Day 6 Capstone Project และไฟล์ Workflow ล่าสุด ([WF_Pilot_Main.json](file:///D:/genAI/smart-meter/workflows/WF_Pilot_Main.json) — 45 โหนด รวม Error Handler, Webhook, และระบบแจ้งเตือน LINE + Email แล้ว) ด้วยภาษาที่เข้าใจง่าย แม้ไม่มีพื้นฐานเขียนโปรแกรมก็สามารถเข้าใจภาพรวม การตั้งค่า และการใช้งานได้ครบถ้วน

---

## บทที่ 1: ภาพรวมโครงการ (อ้างอิงตามใบงาน Day 6 Capstone)

### 1.1 ปัญหาเดิมที่ต้องการแก้ไข (Problem Statement)
ในงานรับคืนและคัดกรองมิเตอร์ไฟฟ้าที่ชำรุดหรือส่งคืนจาก **กฟฟ. หน้างาน** เดิมมีปัญหาหลัก 2 ด้าน คือ:
1. **การตรวจสอบและคัดกรองแบบ Manual ใช้เวลานานและเสี่ยงผิดพลาด:** เมื่อมีมิเตอร์ไฟฟ้าชำรุดหรือส่งคืนจาก กฟฟ. หน้างาน เจ้าหน้าที่ต้องนำรหัสบาร์โค้ดหรือหมายเลข S/N ไปค้นหาในทะเบียนของมิเตอร์นั้นๆ เพื่อตรวจสอบวันเริ่ม-สิ้นสุดประกัน และเทียบเงื่อนไขในสัญญาด้วยตนเองในสเปรดชีต การตรวจสอบและคัดกรองข้อมูลของมิเตอร์ดังกล่าวใช้เวลานาน เสี่ยงต่อการกรอกข้อมูลผิดพลาด รวมถึงใช้ปริมาณบุคลากรเพิ่มขึ้น
2. **ขาดระบบติดตาม แจ้งเตือน และบันทึกประวัติอัตโนมัติ:** รวมถึงการส่งต่อข้อมูลให้ผู้อนุมัติ หัวหน้าหน่วยงาน หรือบริษัทคู่สัญญา เพื่อรับทราบเกี่ยวกับมิเตอร์ที่ชำรุดในกรณีต่างๆ ซึ่งปกติการเก็บบันทึกรายการเคลม/ส่งซ่อมยังต้องทำด้วยมือ ทำให้เกิดความล่าช้าในกระบวนงาน

### 1.2 แนวคิดของระบบ Smart Meter Pilot (No-Photo + LINE & Email Alert)
ระบบ Pilot นี้ออกแบบมาให้ **"คนกับ AI ช่วยกันทำงาน"** สำหรับงานคัดกรองมิเตอร์ของ **กฟฟ.** โดยใช้ **Google Sheets** เป็นหน้าจอทำงานกลาง, ใช้ **Google Apps Script + Webhook** ช่วยสะกิดให้ระบบทำงานทันที, ใช้ **n8n** เป็นตัวเดินเรื่องอัตโนมัติ, ใช้ **Google Gemini AI** ช่วยอ่านเงื่อนไขและสรุปคำแนะนำ, และส่งแจ้งเตือนผ่าน **LINE** และ **Gmail** ให้ผู้อนุมัติ หัวหน้าหน่วยงาน และบริษัทคู่สัญญาตามบทบาทผู้รับ

> **เปรียบเทียบให้เห็นภาพง่าย ๆ:**
> - **Google Sheets** = โต๊ะทำงานและแฟ้มเอกสารกลาง ที่เจ้าหน้าที่ ผู้อนุมัติ และผู้ดูแลตั้งค่าผู้รับอีเมล (`Notification_Config`) ร่วมกัน
> - **Google Apps Script (Webhook)** = กระดิ่งเรียกงานทันที (1–2 วินาที) เมื่อมีการเพิ่ม/แก้ข้อมูลสำคัญในชีต
> - **n8n Cloud** = พนักงานเดินเอกสารอัตโนมัติ คอยรับงานจาก Webhook/Polling แล้วหยิบส่งต่อให้ทันที
> - **Google Gemini AI** = ผู้ช่วยนักวิเคราะห์ อ่านกฎสัญญา + อาการเสีย แล้วสรุปให้ว่าควร "เคลม / ส่งซ่อม / ปฏิเสธ" พร้อมเหตุผลภาษาไทย
> - **LINE Messaging API** = ผู้ส่งสารด่วน คอยเด้งแจ้งเตือนเข้า LINE ทันทีเมื่อ AI วิเคราะห์เสร็จ หรือเมื่อหัวหน้าอนุมัติแล้ว
> - **Gmail (ใน `WF_Pilot_Main`)** = ผู้ส่งเอกสารและแจ้งเตือนตามบทบาท (ส่งผลให้ผู้ตรวจ/ผู้ขาย/ทีมซ่อม, แจ้งเคสต้องตรวจซ้ำ, และแจ้งผู้ดูแลทันทีเมื่อระบบเกิดขัดข้อง)

```mermaid
flowchart LR
    A["1. เจ้าหน้าที่รับเข้า<br/>สแกนบาร์โค้ดลง Scan_Inbox"] -->|"Apps Script Webhook / Poll"| B["2. สาย A (n8n)<br/>ตรวจทะเบียนและวันประกัน"]
    B --> C["3. เจ้าหน้าที่ตรวจอาการ<br/>กรอกอาการ + human_confirmed=YES"]
    C -->|"Apps Script Webhook / Poll"| D["4. สาย B1 (n8n + Gemini AI)<br/>คัดกรอง CLAIM / FORWARD / REJECT<br/>+ ตรวจ Hard Guardrail"]
    D --> E["5. แจ้งเตือน LINE + Email<br/>(NEEDS_REVIEW / APPROVER)"]
    E --> F["6. สาย B2 (ผู้อนุมัติ + n8n)<br/>กด APPROVE / RETURN<br/>ลง Claim_Records หรือ Repair_Records<br/>+ แจ้งเตือน LINE + Email ตามบทบาท"]
```

### 1.3 ผลลัพธ์และ KPI ที่คาดหวัง (ตามใบงาน)
- **ลดเวลาการทำงานลง 70–80%:** ลดเวลาตรวจทะเบียน-กฎสัญญา-สรุปผลต่อเคส
- **ลดงาน Manual ลง 80%:** ระบบรับเข้า คำนวณประกัน คัดกรอง และแยกบันทึกรายการเคลม/ส่งซ่อมให้เอง
- **ตอบสนองเร็วขึ้น 85%:** แจ้งเตือนผ่าน LINE และ Email ทันทีที่เคสพร้อมอนุมัติหรืออนุมัติเสร็จ
- **ลดข้อผิดพลาดลง 90%:** รักษาเลขศูนย์หน้าบาร์โค้ด ป้องกันเคสซ้ำ และมีกฎเหล็ก (Hard Guardrail) ห้าม AI แนะนำเคลมถ้าประกันหมด
- **ช่วยวิเคราะห์ข้อมูล 100%:** ทุกเคสมีเหตุผลภาษาไทยและบันทึกประวัติใน `Audit_Log` ครบถ้วน

---

## บทที่ 2: โครงสร้างข้อมูลใน Google Sheets (โต๊ะทำงานกลาง)

แท็บหลักที่ระบบ n8n ใช้งานในไฟล์ `Smart_Meter_Mock_Data` มี **9 แท็บ** (จากทั้งหมด 13 แท็บในไฟล์):

| ชื่อแท็บ (Sheet) | หน้าที่แบบเข้าใจง่าย | ใครเป็นคนแก้ข้อมูล |
|---|---|---|
| `Scan_Inbox` | กล่องรับเข้า สำหรับกรอก/สแกน `scan_id`, `barcode`, `received_on` | เจ้าหน้าที่รับมิเตอร์ |
| `Meter_Master` | ทะเบียนมิเตอร์ทั้งหมด (บาร์โค้ด, Serial, รุ่น, บริษัทผู้ขาย, วันประกัน) | ผู้ดูแลทะเบียน |
| `Warranty_Rules` | กฎและข้อยกเว้นตามสัญญาของแต่ละบริษัท/รุ่นมิเตอร์ | ผู้ดูแลสัญญา |
| `Vendor_Master` | รายชื่อบริษัทผู้ขาย อีเมลติดต่อ (`contact_email`) และระยะเวลา SLA | ผู้ดูแลทะเบียน |
| `Notification_Config` | **ตารางตั้งค่าผู้รับอีเมล** แยกตามบทบาท (`ADMIN`, `APPROVER`, `REPAIR_TEAM`) และเปิด/ปิดได้ (`YES`/`NO`) | ผู้ดูแลระบบ / หัวหน้าทีม |
| `Inspection_Log` | **กระดานงานหลัก** แสดงสถานะเคส ผลตรวจเจ้าหน้าที่ ผล AI และช่องอนุมัติ | เจ้าหน้าที่ + ผู้อนุมัติ + n8n |
| `Claim_Records` | ทะเบียนรายการที่อนุมัติ **เคลมผู้ขาย** (`CL-<case_id>`) | n8n เขียนอัตโนมัติ (เจ้าหน้าที่ติดตามผล) |
| `Repair_Records` | ทะเบียนรายการที่อนุมัติ **ส่งซ่อม/ตรวจเพิ่ม** (`RP-<case_id>`) | n8n เขียนอัตโนมัติ (เจ้าหน้าที่ติดตามผล) |
| `Audit_Log` | สมุดบันทึกประวัติทุกเหตุการณ์ (รวมถึง Error ของระบบ) | n8n เขียนอัตโนมัติอย่างเดียว |

*(นอกจากนี้ยังมีแท็บอ้างอิงอีก 4 แท็บสำหรับคนอ่าน/ทดสอบ: `START_HERE`, `Column_Dictionary`, `Dispatch_Batches`, `Test_Cases`)*

### กฎการใช้งาน Google Sheets ที่ห้ามลืม
1. **คอลัมน์บาร์โค้ดต้องเป็น Plain Text:** เพื่อไม่ให้เลข `0` ข้างหน้า (เช่น `000000000101`) หายไป
2. **รูปแบบวันที่ต้องเป็น ค.ศ. `YYYY-MM-DD`:** เช่น `2026-11-30`
3. **กรอกช่องยืนยันเป็นช่องสุดท้าย:**
   - เจ้าหน้าที่ตรวจอาการ: กรอก `reviewer_email`, อาการ (`human_defect`, ซีล/รอยไหม้/กระแทก/น้ำเข้า, `repairable`, `human_notes`) ให้ครบก่อน แล้วค่อยใส่ `human_confirmed = YES` เป็นช่องสุดท้าย
   - ผู้อนุมัติ: กรอก `approver_email` และ `approval_note` ให้ครบก่อน แล้วค่อยเลือก `approval_action` (`APPROVE`, `APPROVE_CLAIM`, `APPROVE_FORWARD`, `APPROVE_REJECT`, หรือ `RETURN`)
4. **การใส่อีเมลใน `Notification_Config`:** สามารถใส่หลายเมลในช่องเดียวคั่นด้วย `,` ได้ (เช่น `a@company.com, b@company.com`) หรือแยกคนละแถวก็ได้

---

## บทที่ 3: อธิบายการทำงานครบทุกโหนดใน `Smart Meter Pilot | Main` (45 โหนด)

ใน Workflow `WF_Pilot_Main` แบ่งการทำงานออกเป็น **4 ส่วน** อยู่ในหน้าเดียวกัน เพื่อให้ง่ายต่อการดูแล:

### สาย A: รับเข้าและตรวจทะเบียน (โหนดที่ 1–11)
ทำหน้าที่รับบาร์โค้ดใหม่จาก `Scan_Inbox` มาเปิดเป็นเคสใน `Inspection_Log`

| ลำดับ | ชื่อโหนดใน n8n | ประเภท | หน้าที่แบบเข้าใจง่าย |
|---|---|---|---|
| 1 | **Watch scan inbox** | Google Sheets Trigger | คอยเฝ้าแท็บ `Scan_Inbox` ทุก 5 นาที ถ้ามีแถวใหม่ถูกเพิ่มเข้ามา (`rowAdded`) จะปลุก Workflow ให้เริ่มทำงาน |
| 2 | **Run manually** | Manual Trigger | ปุ่มกดรันด้วยมือ เอาไว้ใช้ตอนทดสอบระบบ |
| 3 | **Watch sheet webhook** | Webhook Trigger | รับสัญญาณ `POST /webhook/smart-meter-pilot` จาก Google Apps Script เพื่อรันทั้งสาย A และสาย B ทันที (1–2 วินาที) |
| 4 | **Read scan inbox** | Google Sheets (Read) | อ่านข้อมูลทุกแถวใน `Scan_Inbox` (ตั้ง `executeOnce = True`) |
| 5 | **Read meter register** | Google Sheets (Read) | อ่านข้อมูลทะเบียนมิเตอร์ทั้งหมดจาก `Meter_Master` |
| 6 | **Read existing cases** | Google Sheets (Read) | อ่านเคสที่เคยเปิดไว้แล้วใน `Inspection_Log` เพื่อป้องกันการเปิดเคสซ้ำ |
| 7 | **Match barcode and open case** | Code (JS) | **สมองของสาย A:** ตรวจรูปแบบ `scan_id`, จับคู่บาร์โค้ดกับทะเบียน, เช็กวันรับเข้าเทียบวันประกัน (`ACTIVE`/`EXPIRED`) → ถ้าครบถ้วนตั้งสถานะ `WAIT_HUMAN_CONFIRM` ถ้ามีปัญหาตั้ง `REVIEW_INTAKE` (รับได้สูงสุดรอบละ 25 เคส) |
| 8 | **Prepare intake audit** | Code (JS) | ดึงเฉพาะข้อความประวัติ (Audit) ออกจากผลลัพธ์ เพื่อเตรียมลงสมุดบันทึก |
| 9 | **Save intake audit** | Google Sheets (Write) | บันทึกประวัติการรับเข้าลงแท็บ `Audit_Log` |
| 10 | **Restore new cases** | Code (JS) | กู้ข้อมูลเคสใหม่ที่เตรียมไว้กลับคืนมา (หลังแวะเขียน Audit เสร็จ) |
| 11 | **Save new cases** | Google Sheets (Write) | บันทึกเคสใหม่ (`SM-<scan_id>`) ลงในแท็บ `Inspection_Log` |

---

### สาย B1: AI คัดกรองและแจ้งเตือน LINE + Email (โหนดที่ 12–28)
ทำงานเมื่อเจ้าหน้าที่ตรวจอาการเสร็จและกรอก `human_confirmed = YES`

| ลำดับ | ชื่อโหนดใน n8n | ประเภท | หน้าที่แบบเข้าใจง่าย |
|---|---|---|---|
| 12 | **Watch inspection log** | Google Sheets Trigger | คอยเฝ้าแท็บ `Inspection_Log` ทุก 5 นาที เมื่อมีการแก้ไขคอลัมน์ `human_confirmed` หรือ `approval_action` (`rowUpdate`) |
| 13 | **Read cases for screening** | Google Sheets (Read) | อ่านรายการเคสทั้งหมดใน `Inspection_Log` |
| 14 | **Read warranty rules** | Google Sheets (Read) | อ่านกฎสัญญาและข้อยกเว้นจาก `Warranty_Rules` |
| 15 | **Read vendor directory** | Google Sheets (Read) | อ่านข้อมูลผู้ขายจาก `Vendor_Master` |
| 16 | **Read notification config** | Google Sheets (Read) | อ่านรายชื่อผู้รับอีเมลตามบทบาทจาก `Notification_Config` (ตั้ง `onError = continueRegularOutput` เพื่อไม่ให้สะดุดถ้าแท็บว่าง) |
| 17 | **Route screening or approval** | Code (JS) | **สมองของสาย B:** แยกแยะว่าเคสไหน "รอส่งให้ AI คัดกรอง" (สาย B1) หรือ "รอผู้อนุมัติสั่งการ" (สาย B2) พร้อมตรวจความครบถ้วนของอีเมล/อาการ และเตรียม Prompt แบบ **ไม่ติดข้อมูลส่วนบุคคล (PII-free)** |
| 18 | **Is screening?** | IF (ทางแยก) | ตรวจสอบว่าเป็นงานส่ง AI (`mode === 'SCREEN'`) ใช่หรือไม่ ถ้าใช่ไปข้อ 19 (สาย B1) ถ้าไม่ใช่ไปข้อ 29 (สาย B2) |
| 19 | **Call Gemini screening** | HTTP Request | ส่งข้อมูลเคสและ Prompt ไปให้ **Google Gemini API (`gemini-3.5-flash-lite`)** วิเคราะห์และตอบกลับเป็น JSON |
| 20 | **Parse Gemini screening** | Code (JS) | แกะคำตอบจาก AI (`CLAIM`/`FORWARD`/`REJECT` + เหตุผลภาษาไทย) และใช้ **Hard Guardrail** บล็อกไม่ให้ `CLAIM` ถ้าประกันไม่ `ACTIVE` หรือกฎไม่ชัดเจน |
| 21 | **Prepare screening audit** | Code (JS) | เตรียมข้อมูลประวัติผลการคัดกรอง |
| 22 | **Save screening audit** | Google Sheets (Write) | บันทึกประวัติการคัดกรองลง `Audit_Log` |
| 23 | **Restore screening rows** | Code (JS) | ดึงข้อมูลผลคัดกรองกลับมาเพื่ออัปเดตเคสหลัก |
| 24 | **Save screening result** | Google Sheets (Write) | อัปเดตผลของ AI และเปลี่ยนสถานะเคสเป็น `WAIT_APPROVAL` ใน `Inspection_Log` |
| 25 | **Build LINE screening alert** | Code (JS) | จัดรูปแบบข้อความสรุปเคสที่รออนุมัติ เตรียมส่งเข้า LINE |
| 26 | **Send LINE screening alert** | HTTP Request | ยิง API ส่งข้อความแจ้งเตือนเข้า LINE ทันที |
| 27 | **Build screening email** | Code (JS) | จัดเตรียมอีเมลเฉพาะเคส `NEEDS_REVIEW` (ส่งให้ `ADMIN`) และเคสที่รอ `APPROVER` (ตาม `Notification_Config` หรือ `approver_email`) |
| 28 | **Send screening email** | Gmail | ส่งอีเมลแจ้งเตือนสายคัดกรอง (`onError = continueRegularOutput`) |

---

### สาย B2: อนุมัติ, แยกบันทึก เคลม/ส่งซ่อม และแจ้งเตือน LINE + Email (โหนดที่ 29–40)
ทำงานเมื่อผู้อนุมัติเลือกคำสั่งในคอลัมน์ `approval_action`

| ลำดับ | ชื่อโหนดใน n8n | ประเภท | หน้าที่แบบเข้าใจง่าย |
|---|---|---|---|
| 29 | **Prepare approval audit** | Code (JS) | เตรียมข้อมูลประวัติการอนุมัติ (หรือการส่งกลับแก้ไข `RETURN` / แจ้งเตือนข้อมูลขาด) |
| 30 | **Save approval audit** | Google Sheets (Write) | บันทึกประวัติการตัดสินใจของผู้อนุมัติลง `Audit_Log` |
| 31 | **Restore approval rows** | Code (JS) | ดึงข้อมูลเคสที่อนุมัติแล้วกลับมา |
| 32 | **Save approval result** | Google Sheets (Write) | อัปเดตสถานะสุดท้ายลง `Inspection_Log` (`APPROVED_CLAIM`, `APPROVED_FORWARD`, `REJECTED` หรือกลับเป็น `WAIT_HUMAN_CONFIRM` ถ้ากด `RETURN`) |
| 33 | **Extract claim records** | Code (JS) | คัดเฉพาะเคสที่อนุมัติ **เคลม (`CLAIM`)** และสร้างรหัส `CL-<case_id>` |
| 34 | **Save claim records** | Google Sheets (Write) | บันทึกรายการเคลมลงแท็บ `Claim_Records` |
| 35 | **Extract repair records** | Code (JS) | คัดเฉพาะเคสที่อนุมัติ **ส่งต่อซ่อม (`FORWARD`)** และสร้างรหัส `RP-<case_id>` |
| 36 | **Save repair records** | Google Sheets (Write) | บันทึกรายการส่งซ่อมลงแท็บ `Repair_Records` |
| 37 | **Build LINE approval alert** | Code (JS) | จัดรูปแบบข้อความสรุปผลการอนุมัติ (หรือแจ้งเตือนกรณี `RETURN`) |
| 38 | **Send LINE approval alert** | HTTP Request | ยิง API ส่งผลอนุมัติเข้า LINE ทันที |
| 39 | **Build approval email** | Code (JS) | แยกผู้รับเมลตามผล: `APPROVED_CLAIM` (ส่ง `reviewer_email` + `Vendor_Master.contact_email`), `APPROVED_FORWARD` (ส่ง `reviewer_email` + `REPAIR_TEAM`), `REJECTED`/`RETURN` (ส่ง `reviewer_email`) |
| 40 | **Send approval email** | Gmail | ส่งอีเมลแจ้งผลอนุมัติ (`onError = continueRegularOutput`) |

---

### สาย Error Handler (รวมอยู่ใน `WF_Pilot_Main` แล้ว — โหนดที่ 41–45)
ทำงานอัตโนมัติเมื่อ `WF_Pilot_Main` เกิดปัญหาในโหมด Production (เช่น เน็ตหลุด, API ล่ม, สิทธิ์ Google Sheets ขาด) *(หมายเหตุ: ตัวแยก `Smart Meter WF06 | Error` เดิมถูก Archive ออกจากหน้าแดชบอร์ดแล้วเพื่อไม่ให้ซ้ำซ้อน)*

41. **Catch workflow failure (`Error Trigger`):** รับแจ้งเหตุการณ์เมื่อ Workflow เกิด Error
42. **Summarize execution failure (`Code`):** สรุปว่าพังที่ Workflow ไหน โหนดไหน และ Execution ID อะไร
43. **Prepare error audit (`Code`):** เตรียมข้อความลง `Audit_Log`
44. **Save workflow failure (`Google Sheets`):** บันทึก Error ลง `Audit_Log` (`onError = continueRegularOutput`)
45. **Email workflow administrator (`Gmail`):** ส่งอีเมลแจ้งเตือนผู้ดูแลระบบทันที

---

## บทที่ 4: การเชื่อมต่อเครื่องมือ API, LINE, Gmail และ Google Apps Script

### 4.1 หลักการของ Credential (กุญแจเชื่อมต่อ)
ใน n8n เราจะ **ไม่เขียนรหัสผ่านหรือ API Key ลงในโค้ดตรง ๆ** แต่จะสร้างเก็บไว้ในเมนู **Credentials** ของ n8n เพื่อความปลอดภัย แล้วค่อยเลือกผูกเข้ากับโหนดต่าง ๆ

### 4.2 การเชื่อมต่อแต่ละบริการ

#### 1) Google Sheets (ใช้ในทุกสายงาน)
- **ประเภท Credential:** `Google Sheets OAuth2 API`
- **วิธีตั้งค่า:** กด **Sign in with Google** ด้วยบัญชีที่มีสิทธิ์แก้ไขไฟล์ Google Sheets ของโครงการ
- **สิ่งที่ต้องตั้งค่าในทุกโหนด Google Sheets:**
  - **Document:** เลือก `By ID` แล้วใส่ Spreadsheet ID (รหัสที่อยู่ระหว่าง `/d/` และ `/edit` ใน URL ของ Google Sheets)
  - **Sheet:** เลือกแท็บตามตารางในบทที่ 2

#### 2) Google Gemini API (ใช้ในโหนด `Call Gemini screening`)
- **โมเดลที่ใช้:** `gemini-3.5-flash-lite` (รุ่นที่เร็ว ประหยัด และรองรับ Structured JSON Output)
- **URL ปลายทาง:** `https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`
- **วิธีขอ Key:** ไปที่ Google AI Studio → **API keys → Create API key**
- **การตั้งค่า Credential ใน n8n:** สร้างแบบ **Header Auth** (หรือ `googlePalmApi` ที่ตั้งไว้)

#### 3) LINE Messaging API (ใช้ใน `Send LINE screening alert` และ `Send LINE approval alert`)
- **URL ปลายทาง:** `https://api.line.me/v2/bot/message/push`
- **การตั้งค่า Credential ใน n8n:** สร้างแบบ **Header Auth** (`httpHeaderAuth`)
  - **Name:** `Authorization`
  - **Value:** `Bearer <Channel Access Token ของคุณ>` *(ต้องมีคำว่า `Bearer ` นำหน้าและเว้นวรรค 1 เคาะ)*
- **จุดที่ตั้งค่าผู้รับในโค้ด:** กำหนด `const targetId = '...';` เป็น Group ID (`C...`) หรือ User ID (`U...`) ใน `Build LINE screening alert` และ `Build LINE approval alert`

#### 4) Gmail API (ใช้ใน `Send screening email`, `Send approval email`, และ `Email workflow administrator`)
- **ประเภท Credential:** `Gmail OAuth2 API`
- **วิธีตั้งค่า:** กด **Sign in with Google** และจัดการรายชื่อผู้รับผ่านแท็บ **`Notification_Config`** ใน Google Sheets (ส่วน `Email workflow administrator` ตั้งอีเมลผู้ดูแลระบบไว้โดยตรงเป็นตัวสำรองกรณี Google Sheets ขัดข้อง)

#### 5) Google Apps Script + Webhook (ทริกเกอร์ทำงานทันที)
- ใน `WF_Pilot_Main` มีโหนด `Watch sheet webhook` เปิดรับ `POST` ที่ URL: `https://hrinno.app.n8n.cloud/webhook/smart-meter-pilot`
- ใน Google Sheets ไปที่ **Extensions → Apps Script** ใส่ฟังก์ชัน `onSheetEvent(e)` แล้วยืนยันสิทธิ์พร้อมตั้ง **Installable Triggers** 2 ตัว:
  1. `On change` (จับแถวใหม่ใน `Scan_Inbox`)
  2. `On edit` (จับการแก้คอลัมน์ `human_confirmed` หรือ `approval_action` ใน `Inspection_Log`)

### 4.3 การตั้งค่า Workflow Settings ที่สำคัญ (ใน `Smart Meter Pilot | Main`)
กดปุ่มจุดสามจุด (`⋯`) → **Settings** แล้วตรวจเช็กค่าเหล่านี้:
- **Timezone:** `Asia/Bangkok` (สำคัญมาก เพื่อให้การเทียบวันที่รับเข้า `received_on` กับวันนี้ตรงกับเวลาไทย)
- **Execution Timeout:** `180` วินาที
- **Error Workflow:** ปล่อยเป็นค่าเริ่มต้น (ไม่ต้องชี้ไปไฟล์อื่น เพราะมี `Catch workflow failure` อยู่ในตัวเดียวกันแล้ว)
- **Save Manual Executions / Save Data Success Execution:** ตั้งเป็น **`false` / `"none"`** เมื่อใช้งานจริง เพื่อประหยัดพื้นที่เก็บ Log บน n8n Cloud (เก็บเฉพาะ Error เป็น `"all"`)

---

## บทที่ 5: สิ่งที่มักตกหล่นและข้อควรระวัง (Checklist & Troubleshooting)

1. **ความแตกต่างระหว่าง "ทดสอบกดรันเอง" กับ "เปิดใช้งานจริง (Publish)":**
   - ถ้า Workflow ยังเป็น `Inactive` (ยังไม่ Publish) ทั้ง Production Webhook (`/webhook/smart-meter-pilot`) และตัว Polling Google Sheets ทุก 5 นาทีจะยังไม่ทำงานอัตโนมัติ ต้องกด **Publish (`Active = ON`)** ก่อนจึงจะทำงานเอง
2. **ทำไมกรอก `human_confirmed = YES` แล้ว AI ไม่ยอมทำงาน?**
   - ระบบบังคับให้กรอก `reviewer_email` (รูปแบบอีเมลถูกต้อง) **และ** ต้องระบุ `human_defect` (ที่ไม่ใช่ `UNKNOWN`) หรือ `human_notes` อย่างน้อย 1 อย่าง
   - หากลืมกรอก ระบบจะล้าง `human_confirmed` ออกและเขียนแจ้งเตือนในคอลัมน์ `approval_issue` เช่น `MISSING_OR_INVALID_REVIEWER_EMAIL` หรือ `MISSING_DEFECT_OR_NOTES`
3. **ทำไมผู้อนุมัติกด `APPROVE` แล้วไม่บันทึก?**
   - ผู้อนุมัติต้องกรอก `approver_email` และ `approval_note` ให้ครบก่อนเลือก `approval_action` มิฉะนั้นระบบจะแจ้ง `MISSING_OR_INVALID_APPROVER_EMAIL` หรือ `MISSING_APPROVAL_NOTE` ในคอลัมน์ `approval_issue`
4. **การปกป้องข้อมูลส่วนบุคคล (PDPA / Security):**
   - โหนด `Route screening or approval` จะ **ตัดอีเมลของเจ้าหน้าที่และผู้อนุมัติออก** ก่อนส่งข้อมูลไปให้ Gemini API (`PII-free payload`)
   - ห้ามนำไฟล์รหัสลับ (`secrets/`) หรือ API Key อัปโหลดขึ้น GitHub โดยเด็ดขาด (มี `.gitignore` ป้องกันไว้แล้ว)
5. **การจัดการผู้รับอีเมลหลายราย:**
   - ใช้แท็บ `Notification_Config` ใน Google Sheets เพิ่ม/ลด/ปิดใช้งานอีเมล (`enabled = YES/NO`) ตามบทบาท `ADMIN`, `APPROVER`, `REPAIR_TEAM` ได้ทันทีโดยไม่ต้องแก้ Workflow
6. **การล้างข้อมูลทดสอบหรือย้ายข้อมูลเก่า (Archive):**
   - หากลบแถวออกจาก `Inspection_Log` ต้องลบแถวคู่กันใน `Scan_Inbox` ด้วย มิฉะนั้น n8n จะนึกว่าเป็นบาร์โค้ดใหม่แล้วเปิดเคสซ้ำ

---

## บทที่ 6: เกร็ดการทำงานอัตโนมัติเพิ่มเติม (ควรรู้เมื่อใช้งานจริง)

1. **ขีดจำกัดปริมาณงานต่อรอบ (Batch Limit):**
   - **สาย A (รับเข้า):** เปิดเคสใหม่ได้สูงสุด **25 เคสต่อรอบ** (ถ้าใส่มา 40 แถว ระบบจะทำ 25 แถวแรกก่อน และเก็บอีก 15 แถวในรอบถัดไปอัตโนมัติ)
   - **สาย B1 (ส่ง AI):** คัดกรองได้สูงสุด **10 เคสต่อรอบ** เพื่อป้องกันระบบค้างหรือเกินขีดจำกัดของ API
2. **ระบบป้องกันเมื่อ AI ขัดข้อง (Fallback to Human):**
   - หาก Gemini API ขัดข้องชั่วคราว หรือตอบกลับไม่สมบูรณ์ ระบบจะ **ไม่ค้างหรือทิ้งเคส** แต่จะปัดเคสเป็น `FORWARD` (ส่งต่อ) พร้อมติดป้าย `ai_status = NEEDS_REVIEW` (`GEMINI_REQUEST_FAILED` / `GEMINI_INVALID_OUTPUT`) และส่งเมลแจ้ง `ADMIN` เพื่อให้เจ้าหน้าที่ตรวจสอบต่อได้ทันที
3. **ผู้อนุมัติสามารถเห็นต่างจาก AI ได้ (Human Override):**
   - หาก AI แนะนำ `FORWARD` แต่ผู้อนุมัติพิจารณาแล้วว่าเคลมได้ สามารถเลือก `APPROVE_CLAIM` (หรือ `APPROVE_FORWARD` / `APPROVE_REJECT`) เพื่อเปลี่ยนเส้นทางได้ทันที ระบบจะบันทึกแท็ก `[Override]` ไว้ใน `Audit_Log` และแจ้งใน LINE + Email ให้ทราบด้วย
4. **ถ้าแก้ข้อมูลอาการตอนรออนุมัติ (`WAIT_APPROVAL`) ระบบจะคัดกรองใหม่ให้เอง:**
   - ระบบจำลายนิ้วมือของข้อมูล (`decision_signature`) เอาไว้ หากมีใครแก้ผลตรวจอาการระหว่างที่เคสกำลังรออนุมัติ รอบถัดไประบบจะส่งให้ Gemini วิเคราะห์ใหม่ให้อัตโนมัติ พร้อมขึ้นเตือน `INPUT_CHANGED_CONFIRM_AGAIN`
5. **การต่อยอดในอนาคต (Optional Roadmap):**
   - สามารถดูแนวทางเพิ่มเติม (การทำ `WF_Archive_Backup` เมื่อชีตมีแถวเยอะ และการต่อยอด AI Vision จาก `WF01`–`WF05`) ได้ใน [Future_Roadmap_Ideas_TH.md](file:///D:/genAI/smart-meter/Future_Roadmap_Ideas_TH.md)
