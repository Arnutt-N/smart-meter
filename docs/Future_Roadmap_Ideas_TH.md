# แนวทางต่อยอดในอนาคต (Future Options — อาจนำมาใช้หรือไม่ใช้ก็ได้)

> **สถานะเอกสาร:** รวบรวมข้อเสนอแนะและแนวทางที่ *อาจจะ* นำมาต่อยอดในอนาคต (ไม่ใช่ข้อกำหนดบังคับ 100%) สำหรับโปรเจกต์ **Smart Meter AI** ต่อเนื่องจากระบบ Pilot ปัจจุบัน (`WF_Pilot_Main`)

---

## 1. การจัดการข้อมูลระยะยาว & Archive / Backup (เมื่อ Google Sheets มีแถวเยอะ)

เมื่อใช้งานต่อเนื่องจนแถวข้อมูลสะสมหลักพัน–หลักหมื่นแถว Google Sheets อาจเริ่มหน่วงหรือเข้าใกล้ขีดจำกัดการประมวลผลของ API

> **ข้อควรระวังสำคัญของ `WF_Pilot_Main`:**  
> ระบบใช้ `Inspection_Log` เทียบกับ `Scan_Inbox` ด้วย `scan_id` เพื่อป้องกันการเปิดเคสซ้ำ หากลบแถวเก่าออกจาก `Inspection_Log` โดยที่ `scan_id` เดิมยังอยู่ใน `Scan_Inbox` โฟลว์จะเปิดเคสซ้ำทันที  
> **หลักการย้ายที่ปลอดภัย:** ต้องย้ายเฉพาะเคสที่ปิดงานแล้ว (`APPROVED_CLAIM`, `APPROVED_FORWARD`, `REJECTED`) และเก่าเกินเกณฑ์ (เช่น > 90 วัน) ออกจาก **`Inspection_Log` และแถวที่คู่กันใน `Scan_Inbox` พร้อมกัน** (รวมถึง `Claim_Records`, `Repair_Records`, `Audit_Log`)

### ทางเลือกที่ทำได้
1. **n8n Schedule Workflow (`WF_Archive_Backup`):**
   * ใช้ `Schedule Trigger` รันอัตโนมัติรายสัปดาห์/รายเดือน (เช่น 02:00 น.)
   * อ่านข้อมูล → กรองเคสปิดงานที่ `updated_at` เกิน 90 วัน → `append` ลง **ไฟล์ Google Sheets Backup แยกต่างหาก** (เช่น `Smart_Meter_Archive_2026`) เพื่อลดจำนวนเซลล์รวมของไฟล์หลัก → ลบแถวต้นทางจากล่างขึ้นบน (`row_number` มากไปน้อย)
   * *ข้อดี:* ควบคุมใน n8n ได้ทั้งหมด และแจ้งเตือนสรุปทาง LINE/Email หลังแบ็คอัพเสร็จได้
2. **Google Apps Script (Time-driven Trigger):**
   * เขียนสคริปต์ใน Google Sheets ตั้งรันอัตโนมัติ ย้ายข้อมูลเก่าไป `SpreadsheetApp.openById('ARCHIVE_SHEET_ID')` แล้วลบแถวจากล่างขึ้นบน
   * *ข้อดี:* ทำงานฝั่ง Google โดยตรง เร็ว และไม่ใช้โควตา execution ของ n8n
3. **ย้ายฐานข้อมูลหลักไป Database จริง (เมื่อข้อมูลโตระดับหมื่น–แสนแถว/ปี):**
   * ย้ายตัวเก็บหลักไป **Supabase (PostgreSQL)**, **NocoDB**, หรือ **n8n Data Tables** (มี Index ค้นหา `scan_id`/`case_id` เร็ว)
   * ใช้ Google Sheets เฉพาะเป็นหน้าจอมอนิเตอร์หรือดูเคสย้อนหลัง 30–90 วันล่าสุด

---

## 2. การต่อยอดระบบเต็มรูปแบบ & AI Vision (ตามที่ออกแบบไว้ตอนต้น)

ในระยะเริ่มต้น (Pilot) ระบบใช้ `WF_Pilot_Main` แบบ **No-Photo** เพื่อให้ทีมทดสอบ flow หลักได้เร็ว หากในอนาคตต้องการเปิดใช้งานระบบตรวจด้วย **AI Vision** และแยกโฟลว์เต็มรูปแบบ มีต้นแบบเดิมที่ออกแบบไว้ในโฟลเดอร์ `workflows/` และคู่มือ [Smart_Meter_n8n_Guide_TH.md](file:///D:/genAI/smart-meter/Smart_Meter_n8n_Guide_TH.md):

| โฟลว์ต้นแบบ | จำนวนโหนด | บทบาทที่ออกแบบไว้ |
| :--- | :---: | :--- |
| [WF01_Lookup.json](file:///D:/genAI/smart-meter/workflows/WF01_Lookup.json) | 10 | รับบาร์โค้ดจาก `Scan_Inbox` ค้นหาทะเบียนมิเตอร์และสถานะประกัน |
| [WF02_Inspection.json](file:///D:/genAI/smart-meter/workflows/WF02_Inspection.json) | 14 | **AI Vision:** ดึงรูปถ่ายมิเตอร์จาก Google Drive (`photo_file_id`) ส่งให้ Gemini วิเคราะห์ภาพ |
| [WF03_Decision.json](file:///D:/genAI/smart-meter/workflows/WF03_Decision.json) | 9 | รวมผลตรวจจาก AI + ผลยืนยันคน + กฎสัญญา เพื่อเสนอแนวทาง (`CLAIM` / `FORWARD` / `REJECT`) |
| [WF04_Dispatch.json](file:///D:/genAI/smart-meter/workflows/WF04_Dispatch.json) | 24 | สร้างร่างเอกสารส่งเคลม/ส่งซ่อม (`document_url`) และอัปโหลดเข้า Google Drive |
| [WF05_Monitor.json](file:///D:/genAI/smart-meter/workflows/WF05_Monitor.json) | 14 | ตรวจสอบเคสค้าง/ใกล้ครบกำหนด SLA และแจ้งเตือนติดตาม |

### แนวคิดการใช้ AI Vision ช่วยตรวจสอบ (`WF02_Inspection`)
* **Input:** รูปถ่ายมิเตอร์ที่อัปโหลดเข้า Google Drive (อ้างอิงผ่าน `photo_file_id` ใน `Inspection_Log`)
* **AI Vision Output (Structured JSON):**
  * `ai_serial` (อ่านเลขซีเรียลจากภาพ), `ai_defect` (จำแนกความเสียหาย เช่น `DISPLAY_FAILURE`, `CRACK`, `BURN_MARK`, `SEAL_DAMAGE`, `CORROSION`), `ai_burn`, `ai_seal`, `ai_image_quality`
  * `ai_technical_test_required`, `ai_human_review_required`, `ai_reason`
* **หลักการควบคุมความเสี่ยง (Guardrails & PDPA):**
  * ไม่ส่งข้อมูลส่วนบุคคล (PII) เช่น อีเมลหรือชื่อบุคคลให้ AI
  * คงหลัก **Human-in-the-Loop**: AI เป็นผู้ช่วยคัดกรองเบื้องต้นเท่านั้น เจ้าหน้าที่ยังคงต้องตรวจและยืนยัน (`human_confirmed = YES`) และผู้อนุมัติสามารถ Override ผลได้เสมอ
* **ไฟล์จำลองสำหรับทดสอบ AI Vision:** มีภาพตัวอย่างใน `mock/images/` และผลลัพธ์จำลองใน `mock/Gemini_Response_Fixtures.json`

---

## 3. แนวทางเสริมสำหรับระบบ Pilot ปัจจุบัน (`WF_Pilot_Main`)

* **Trigger แบบทันที (Real-time):** ใช้ Google Apps Script (`On change` / `On edit`) ยิงเข้า Webhook `https://hrinno.app.n8n.cloud/webhook/smart-meter-pilot` แทนการรอ Polling ทุก 5 นาที
* **การจัดการผู้รับอีเมล:** ปรับเพิ่ม/ลดรายชื่อและบทบาท (`ADMIN`, `APPROVER`, `REPAIR_TEAM`) ในแท็บ `Notification_Config` ของ Google Sheets หรือเปลี่ยนไปใช้ Google Group / Distribution List กลางในระดับองค์กร
