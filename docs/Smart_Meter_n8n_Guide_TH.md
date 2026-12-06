# คู่มือ Smart Meter AI บน n8n Cloud

ต้นแบบสำหรับเจ้าหน้าที่รับมิเตอร์ ผู้ตรวจ ผู้อนุมัติ และผู้ตั้งค่า n8n ครั้งแรก (บริบท **กฟฟ.**)  
อ้างอิง Smart_Meter_AI_n8n_Proposal.md หัวข้อ 02–05 · 29 พฤศจิกายน 2569

> **หมายเหตุสถานะปัจจุบัน (อัปเดต 30 พฤศจิกายน 2569):**  
> เอกสารนี้อธิบายสถาปัตยกรรม **ชุดเต็ม 6 Workflows (`WF01`–`WF06`)** ที่รองรับ AI Vision (อ่านรูปถ่ายจาก Google Drive) และสร้างเอกสาร Batch ใน Google Drive  
> สำหรับระบบ **Pilot ที่ใช้งานจริงในปัจจุบัน** ได้รวมขั้นตอนหลักทั้งหมดเป็น Workflow เดียว (**`Smart Meter Pilot | Main` — 45 โหนด**, แบบ No-Photo + Google Apps Script Webhook + LINE & Gmail + `Notification_Config` + Error Handler ในตัว) ดูคู่มือฉบับล่าสุดได้ที่ [Smart_Meter_WF_Pilot_Manual_TH.md](file:///D:/genAI/smart-meter/Smart_Meter_WF_Pilot_Manual_TH.md) และ [Smart_Meter_Mock_Data_Guide_NonIT_TH.md](file:///D:/genAI/smart-meter/capstone-project/Smart_Meter_Mock_Data_Guide_NonIT_TH.md)

## 1. ไฟล์ในชุดและลำดับงาน

| ไฟล์ | วิธีใช้ |
|---|---|
| workflows/WF01_Lookup.json ถึง WF06_Error.json | นำเข้าทีละไฟล์ใน n8n Cloud |
| mock/Smart_Meter_Mock_Data.xlsx | แปลงเป็น Google Sheets มี 16 เคสและพจนานุกรมคอลัมน์ให้ทีมตรวจ |
| mock/Scanner_Import_Example.csv | ดูรูปแบบไฟล์ส่งออกจากเครื่องสแกนหรือปลั๊กอิน |
| mock/images/ | ภาพวาดมิเตอร์สมมติสำหรับทดลองส่งรูปไปให้ Gemini |
| mock/Gemini_Response_Fixtures.json | ผลตอบกลับ API จำลองสำหรับทดสอบกฎให้ได้ผลคงที่ |
| mock/Verification_Report.md | ผลและขอบเขตการตรวจไฟล์ต้นแบบ |

สแกนหรือคัดลอกข้อมูลเข้าชีต → WF01 ค้นทะเบียน → WF02 ส่งภาพให้ Gemini → เจ้าหน้าที่กรอกผลตรวจ → WF03 เสนอผลตามกฎ → ผู้อนุมัติยืนยันในชีต → WF04 จัดทำร่างใบส่ง ส่วน WF05 แจ้งเตือนอีเมล และ WF06 แจ้งข้อผิดพลาดของ Workflow

ชุดนี้ใช้การอ่านสถานะจาก Google Sheets ตามรอบเวลา Google Sheets เป็นจุดเชื่อมระหว่างเครื่องสแกน Excel ผู้ตรวจ และผู้อนุมัติ การทดลองเริ่มได้ด้วยการกดรันทีละ Workflow

## 2. เตรียม Google Sheets และ Drive

1. เข้า n8n Cloud ของทีมด้วยสิทธิสร้าง Workflow และ Credentials เตรียมบัญชี Google ทดสอบที่อ่านและแก้ชีต อัปโหลดไฟล์ และส่ง Gmail ได้
2. สร้างโฟลเดอร์ใน My Drive สองอัน เช่น **Smart Meter Test Photos** และ **Smart Meter Test Drafts**
3. อัปโหลด **Smart_Meter_Mock_Data.xlsx** ไป Drive → เปิดด้วย Google Sheets → **File → Save as Google Sheets** จากนั้นเปิดไฟล์ Google Sheets ที่สร้างใหม่
4. คัดลอก Spreadsheet ID จาก URL ระหว่าง **/d/** และ **/edit** ตัวอย่าง **https://docs.google.com/spreadsheets/d/SHEET_ID/edit** ให้ใช้เฉพาะ **SHEET_ID**
5. เปิดโฟลเดอร์ Test Drafts คัดลอกส่วนหลัง **/folders/** และก่อน **?** หากมี ค่านี้คือโฟลเดอร์ ID สำหรับ WF04
6. เปิด **File → Settings** ตั้งเขตเวลา Bangkok ตรวจคอลัมน์บาร์โค้ด รหัส และวันที่ที่ทีมกรอกโดยเลือก **Format → Number → Plain text** วันที่ใช้ ค.ศ. รูปแบบ **YYYY-MM-DD** ตรวจว่า **000000000101** ยังมีศูนย์นำหน้า
7. เตรียมอีเมลภายในทดสอบสำหรับรับสรุป และอีเมลผู้ดูแลสำหรับแจ้งข้อผิดพลาด

[การใช้ Excel กับ Google Sheets](https://support.google.com/docs/answer/9331167)

### เชื่อมบัญชีและ API

เปิด Node ใน n8n แล้วเลือก **Credential to connect with → Create new credential** หากจะสร้างล่วงหน้าให้เปิดหน้า **Credentials**

| Credential | วิธีตั้งค่า | ใช้ที่ |
|---|---|---|
| Google Sheets OAuth2 API | กด **Sign in with Google** เลือกบัญชีที่แก้ชีตต้นแบบได้ | ทุก Google Sheets Node |
| Google Drive OAuth2 API | กด **Sign in with Google** เลือกบัญชีที่อ่านไฟล์ภาพและอัปโหลดเข้าที่เก็บร่างได้ | WF02 และ WF04 |
| Gmail OAuth2 API | กด **Sign in with Google** เลือกบัญชีส่งแจ้งเตือน | WF05 และ WF06 |
| Header Auth | ไป Google AI Studio → **API keys → Create API key** แล้วสร้าง Credential ชื่อ **Gemini Test Key** ตั้ง Name เป็น **x-goog-api-key** และ Value เป็นคีย์ที่ได้ | WF02 |

n8n Cloud รองรับ Managed OAuth2 สำหรับ Google Sheets, Google Drive และ Gmail หากหน้าเชื่อมบัญชีถาม Client ID/Secret ให้ตรวจว่าเลือก Managed OAuth2 หรือสอบถามผู้ดูแล Workspace หากองค์กรจำกัดแอป คีย์ Gemini ให้ใส่ใน Credential เท่านั้น และใช้รูปสมมติสำหรับทดสอบ

[n8n Google OAuth2](https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/) · [HTTP Request credentials](https://docs.n8n.io/integrations/builtin/credentials/httprequest/) · [Gemini API Keys](https://ai.google.dev/gemini-api/docs/api-key)

### ตั้งสิทธิ์แก้ไขชีต

ใช้ **Data → Protect sheets and ranges → Restrict who can edit** ให้บัญชี n8n มีสิทธิในคอลัมน์ที่ Workflow เขียน ใช้พจนานุกรม **Column_Dictionary** ตรวจผู้รับผิดชอบรายคอลัมน์

| หน้าที่ | ช่วงที่แก้ข้อมูล |
|---|---|
| เจ้าหน้าที่รับเข้า | Scan_Inbox |
| ผู้ดูแลทะเบียนและกฎ | Meter_Master, Warranty_Rules, Vendor_Master |
| ผู้ตรวจ | คอลัมน์ภาพ/Checklist หัวสีเขียวใน Inspection_Log |
| ผู้อนุมัติ | approver_email, approval_note, approval_action หัวสีน้ำตาลใน Inspection_Log |
| ผู้ติดตาม | คอลัมน์วันที่และผลติดตามหัวสีเขียวใน Claim_Records / Repair_Records |
| บัญชี n8n และผู้ดูแล | ผลคัดกรอง สถานะ Batch และ Audit_Log |

อีเมลผู้ตรวจและผู้อนุมัติเป็นค่าที่กรอกในชีต ใช้สิทธิแก้ไขช่วงร่วมกับ Google Sheets version history เพื่อย้อนดูบัญชีผู้แก้จริง ผู้เข้าถึงไฟล์อาจเห็นข้อมูลในแท็บอื่นตามสิทธิของไฟล์เดียวกัน

## 3. Import และตั้งค่ากลาง

1. แตก ZIP แล้วเปิด n8n → **Workflows → Create workflow**
2. เปิดเมนู **⋯ → Import from File** นำเข้า WF06 ก่อน แล้วสร้าง Workflow แยกเพื่อนำเข้า WF01 ถึง WF05
3. ใน **Google Sheets Node ทุกตัว** เลือก Credential, ตั้ง Document เป็น **By ID** แล้วแทน **REPLACE_SPREADSHEET_ID** ด้วย ID จริง ตั้ง Sheet เป็น **By Name** และเลือกชื่อแท็บตามตารางหัวข้อ 6
4. Node อ่านใช้ **Get Row(s)** โดยอ่านทุกแถว Node เขียนใช้ **Append or Update Row → Map Each Column Manually** ตรวจคอลัมน์หลักใน **Column to Match On** ตามตาราง และ **Options → Cell Format → Let n8n format** รักษาหัวตารางแถว 1 และข้อมูลเริ่มแถว 2 ถ้าเปลี่ยน Document แล้ว n8n โหลดหัวคอลัมน์ใหม่ ให้ตรวจ mapping ที่นำเข้า
5. เปิดแท็บ **Settings** ของ Node อ่านชีตที่ระบุ **Execute Once** ในหัวข้อ 6 แล้วเปิดตัวเลือกนี้ก่อนรันครั้งแรก Google Sheets Node เวอร์ชัน 4.7 อ่านแท็บซ้ำตามจำนวนรายการขาเข้าเมื่อปิดตัวเลือกนี้ การเปิด **Execute Once** ยังอ่านครบทุกแถวในแท็บ แต่เริ่มอ่านเพียงครั้งเดียวต่อรอบ ตั้งค่านี้เฉพาะ Node อ่านที่ระบุเพื่อให้ Node เขียนยังบันทึกได้ครบหลายรายการ
6. ใน WF04 แทน **REPLACE_DISPATCH_FOLDER_ID** ด้วย ID ของโฟลเดอร์เก็บร่าง ใน WF05 และ WF06 เปลี่ยน **REPLACE_INTERNAL_EMAIL** เป็นอีเมลภายในที่เตรียมไว้
7. ใน Settings ของ WF01–WF05 เลือก **Error Workflow** เป็น Smart Meter WF06 ตรวจ Timezone เป็น **Asia/Bangkok** และ Timeout 180 วินาทีหากแพลนแสดงตัวเลือก
8. **Save** และใช้ **Execute workflow** ทดสอบทีละงานตามหัวข้อ 7 เมื่อผ่านแล้วจึง **Publish** Workflow ที่ใช้ Schedule ตามแพลนและปริมาณงาน

ชื่อ Node ในไฟล์ถูกอ้างถึงใน Expressions คงชื่อเดิมระหว่างทดสอบ หากเปลี่ยนชื่อภายหลังให้ตรวจ Expression ที่อ้างด้วย

| งาน | รอบเวลาไทยที่กำหนดในไฟล์ | ปริมาณต่อรอบ |
|---|---|---|
| WF01 | นาที 00, 20, 40 ทุกชั่วโมง | สูงสุด 25 รายการใหม่ |
| WF02 | นาที 05, 25, 45 | 1 ภาพ |
| WF03 | นาที 10, 30, 50 | สูงสุด 25 เคสที่เปลี่ยนสถานะ |
| WF04 | นาที 15, 35, 55 | 1 ชุด สูงสุด 10 เคส ใช้ 2 รอบต่อชุด |
| WF05 | จันทร์–ศุกร์ 08.00 น. | อีเมลสรุป 1 ฉบับต่อวันเมื่อมีรายการ |
| WF06 | เมื่อการรันอัตโนมัติล้มเหลว | ตาม Execution ที่ผิดพลาด |

ตาราง WF01–WF04 รวม 288 รอบต่อวันเมื่อเปิดทุกตัว แม้บางรอบไม่มีรายการใหม่ ให้เริ่มจากกดรันเองก่อน แล้วปรับรอบให้สอดคล้องกับโควตา n8n Cloud หลีกเลี่ยงการกดรัน Workflow ตัวเดิมซ้อนกับรอบอัตโนมัติ

[Import and export](https://docs.n8n.io/workflows/export-import/) · [Workflow settings](https://docs.n8n.io/workflows/settings/) · [Node settings](https://docs.n8n.io/build/understand-workflows/workflow-components/work-with-nodes/#node-settings) · [Schedule Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.scheduletrigger/) · [Google Sheets operations](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googlesheets/sheet-operations/)

## 4. วิธีปฏิบัติงานในชีต

### รับเข้าจากเครื่องสแกน

1. ถ้าปลั๊กอินเขียน Google Sheets ได้ ให้ชี้ไปที่ **Scan_Inbox** เครื่องสแกนที่ทำงานเหมือนคีย์บอร์ดสามารถสแกนลงเซลล์ **barcode** ได้โดยตรง ถ้าได้ Excel หรือ CSV ให้เปิดสเปรดชีตปลายทางแล้วเลือก **File → Import → Insert new sheet(s)** เพื่อนำข้อมูลเข้าแท็บพัก จากนั้นคัดลอกเฉพาะแถวข้อมูลจากแท็บพักไปที่แถวว่างใน **Scan_Inbox** ด้วย **Paste special → Values only** คงหัวตารางเดิมไว้ ตรวจว่าบาร์โค้ดเก็บเป็นข้อความพร้อมศูนย์นำหน้าและวันที่อยู่ในรูป **YYYY-MM-DD** หากโปรแกรมต้นทางตัดศูนย์นำหน้า ให้ส่งออกบาร์โค้ดเป็นข้อความใหม่ก่อนนำเข้า
2. กรอก **scan_id**, **barcode**, **received_on**, **scanner_source** ตัวอย่าง **D20261129-001**, **000000000101**, **2026-11-29**, **SCANNER_XLSX** หากปลั๊กอินส่งเพียงบาร์โค้ด ให้คนรับเข้ากรอกรหัสรายการและวันเพิ่ม
3. scan_id มีได้ไม่เกิน 48 ตัว ใช้อังกฤษ/ตัวเลข/ขีดกลาง/ขีดล่าง ขึ้นต้นด้วยอังกฤษหรือตัวเลข ส่งข้อมูลเหตุการณ์เดิมซ้ำด้วย ID เดิม รับเข้าครั้งใหม่ใช้ ID ใหม่ ระบบข้ามแถวที่ไม่มี ID หรือผิดรูปแบบ
4. เมื่อรัน WF01 ให้ดู Case ID และ **lookup_status** ใน **Inspection_Log** หากเคสเข้า **REVIEW_INTAKE** ให้แก้ต้นทางแล้วเพิ่มแถวรับเข้าใหม่ด้วย **scan_id ใหม่** ใส่หมายเหตุในเซลล์รหัสรายการใหม่เพื่ออ้างถึง Case ID เดิม และเก็บแถวเดิมไว้ตามประวัติ WF01 ข้าม Case ID ที่มีอยู่แล้วแม้แก้ข้อมูลต้นทาง การรันซ้ำด้วยรหัสเดิมจึงใช้สำหรับส่งเหตุการณ์เดิมซ้ำ

[นำเข้า Excel ใน Google Sheets](https://support.google.com/docs/answer/9331167) · [Paste special ภายในสเปรดชีตเดียวกัน](https://support.google.com/docs/answer/161768)

### ตรวจภาพและให้คนยืนยัน

1. เลือกเคส **WAIT_INSPECTION** อัปโหลด JPEG, PNG หรือ WebP ขนาดไม่เกิน 4 MiB ไปยังโฟลเดอร์ Test Photos
2. เปิดภาพใน Drive จาก URL **https://drive.google.com/file/d/FILE_ID/view** คัดลอกเฉพาะ FILE_ID ใส่ **photo_file_id** แล้วกรอก **inspection_ready=YES** เป็นช่องสุดท้าย
3. รัน WF02 แล้วตรวจว่า **case_status=WAIT_HUMAN_CONFIRM** จากนั้นอ่าน **ai_status** และผล **ai_*** ก่อนตรวจ Checklist ถ้า **ai_status=NEEDS_REVIEW** ให้อ่าน **ai_reason** เช่น SERIAL_MISMATCH, POOR_IMAGE หรือ GEMINI_REQUEST_FAILED หากต้องแก้ไฟล์ภาพหรือรันตรวจภาพซ้ำ ให้ทำตามขั้นที่ 6
4. กรอก **reviewer_email**, **human_defect**, **human_seal**, **human_burn**, **human_impact**, **human_water**, **technical_test_confirmed**, **evidence_complete**, **repairable**, **human_notes** ใช้รหัสจาก Test_Cases หรือ Column_Dictionary ถ้าต้องตรวจทางเทคนิคให้ใช้ผลจากผู้มีหน้าที่ตามขั้นตอนของหน่วยงาน
5. กรอก **human_confirmed=YES** เป็นช่องสุดท้าย แล้วรัน WF03 เพื่อเสนอผลและเปลี่ยนสถานะเป็น **WAIT_APPROVAL**
6. กรณีส่งภาพใหม่ ให้ผู้ดูแลหยุดรอบอัตโนมัติ ยืนยันว่าเคสยังไม่อนุมัติ เปลี่ยน photo_file_id และเคลียร์ human_confirmed กับ approval_action จากนั้นตั้ง **case_status=WAIT_INSPECTION** และ **inspection_ready=YES** แล้วรัน WF02 ใหม่

### อนุมัติ จัดทำร่าง และส่งต่อ

1. ผู้อนุมัติกรอง **WAIT_APPROVAL** ตรวจ **proposed_route**, **decision_reason**, **rule_source** และหลักฐานประกอบ
2. กรอก **approver_email** และ **approval_note** เลือก **APPROVE** หรือ **RETURN** ใน **approval_action** แล้วรัน WF03 สำหรับทั้งสองคำสั่ง เมื่อส่งกลับสำเร็จ เคสจะเป็น **WAIT_HUMAN_CONFIRM** ระบบล้าง **human_confirmed** กับ **approval_action** และบันทึก **RETURNED_FOR_RECHECK** ผู้ตรวจจึงต้องตรวจและยืนยันใหม่
3. หากแก้ข้อมูลประกอบก่อนอนุมัติ ให้รัน WF03 เพื่ออัปเดตข้อเสนอ เมื่อขึ้น **INPUT_CHANGED_CONFIRM_AGAIN** ให้ตรวจหลักฐานและข้อเสนอใหม่ ระบบล้าง **approval_action** และคง **human_confirmed=YES** หากผู้ตรวจยืนยันไว้แล้ว ถ้าต้องให้ผู้ตรวจยืนยันอีกครั้ง ให้ผู้อนุมัติส่งกลับด้วย **RETURN** ตามขั้นที่ 2 เมื่ออนุมัติเคลมหรือซ่อมสำเร็จ ให้ตรวจว่าเคสเป็น **APPROVED_DISPATCH**
4. รัน WF04 ครั้งแรกเพื่อสร้างไฟล์ TXT ที่มีร่างใบส่งและข้อความอีเมลใน Drive เมื่อขึ้น **DOCUMENT_READY** ให้รันอีกครั้งเพื่อสร้างแถวใน Claim_Records หรือ Repair_Records และเปลี่ยนเคสเป็น **DRAFT_READY**
5. เมื่อเจ้าหน้าที่ส่งต่อจริง ให้กรอก **tracking_status=SENT**, **sent_on**, **sla_due_on** ตามข้อตกลงจริง เมื่อรับคืนให้กรอก **RETURNED**, **returned_on** และ **result_note** ค่า sla_days ใน Vendor_Master ใช้ประกอบการกรอกวันครบ SLA

## 5. เกณฑ์ที่ต้นแบบใช้

ใช้วันรับเข้า **received_on** ตัดสิทธิในข้อมูลสมมติ วันเริ่มและวันสิ้นสุดประกันนับรวม สำหรับเคสที่ยังอยู่ในประกัน WF03 ต้องพบกฎที่ตรงบริษัท รุ่น วันที่มีผล และ **enabled=YES** เพียงหนึ่งกฎ หากพบหลายกฎให้ตรวจเพิ่ม ตัวอย่างกฎและผู้ขายในไฟล์มีไว้เทียบชื่อคอลัมน์กับสัญญาจริงของทีม

| เงื่อนไข | ผลเสนอ | หลังอนุมัติ |
|---|---|---|
| ประกันยังมีผล อาการอยู่ในขอบเขตกฎและหลักฐานครบ | CLAIM | จัดทำร่างใบส่งเคลม |
| หมดประกันและผู้ตรวจยืนยันว่าซ่อมได้ | REPAIR | จัดทำร่างใบส่งซ่อม |
| หมดประกันและผู้ตรวจยืนยันว่าซ่อมไม่ได้ | DISPOSAL_REVIEW | คิวพิจารณาจำหน่าย |
| AI ไม่แน่ใจ ภาพต่างจากตอนตรวจ หลักฐานไม่ครบ หรือมีข้อยกเว้นด้านสภาพ/กฎ | REVIEW | คิวเจ้าหน้าที่ตรวจทางเทคนิคหรือเอกสาร |
| ทะเบียนหาย ซ้ำ หรือวันที่ผิด | REVIEW_INTAKE | เข้าคิวตรวจข้อมูลก่อนคัดกรอง |

## 6. วิธีตั้งค่าแต่ละ Node

**Code** และ **If** มีค่าและตรรกะติดมากับไฟล์ ตรวจจาก Input/Output หลังรันครั้งแรก Node อ่านชีตเปิด **Always Output Data** เพื่อให้ทางเดินยังทำงานได้เมื่อแท็บว่าง Node เขียนใช้การจับคู่ ID และส่งเฉพาะคอลัมน์ของขั้นตอนนั้น

### WF01 · Lookup

| Node | ตั้งค่า / ผลที่ตรวจ |
|---|---|
| Run manually | Manual Trigger กด Execute workflow |
| Run on schedule | Schedule Trigger → Custom Cron `0 0,20,40 * * * *` |
| Read scan inbox | Google Sheets → Get Row(s) จาก **Scan_Inbox** |
| Read meter register | Google Sheets → Get Row(s) จาก **Meter_Master** เปิด **Settings → Execute Once** |
| Read existing cases | Google Sheets → Get Row(s) จาก **Inspection_Log** เปิด **Settings → Execute Once** |
| Match barcode and open case | Code ค้นทะเบียน ตรวจวันและสร้าง SM- ตามด้วย scan_id |
| Prepare intake audit | Code เตรียมเหตุการณ์รับเข้า |
| Save intake audit | Google Sheets → เขียน **Audit_Log** ด้วย **event_id** |
| Restore new cases | Code คืนข้อมูลเคสใหม่จากขั้นค้นทะเบียน |
| Save new cases | Google Sheets → เขียน **Inspection_Log** ด้วย **case_id** |

### WF02 · Inspection

| Node | ตั้งค่า / ผลที่ตรวจ |
|---|---|
| Run manually | Manual Trigger รันหลังกรอกข้อมูลภาพ |
| Run on schedule | Schedule Trigger → `0 5,25,45 * * * *` |
| Read cases for Vision | Google Sheets → Get Row(s) จาก **Inspection_Log** |
| Select ready inspection | Code เลือก 1 เคสที่พร้อมและตรวจรูปแบบ File ID |
| Has usable file ID | If ส่งไปดาวน์โหลดเมื่อ hasFile เป็น true กรณีอื่นไป Validate Vision result |
| Download photo | Google Drive → File → Download → File **By ID** ใช้ Expression **{{ $json.photo_file_id }}** ตั้ง Binary output เป็น **data** หาก UI แสดงช่องนี้ |
| Prepare Gemini request | Code ตรวจชนิดและขนาดรูป แปลงภาพเป็น Base64 สร้างคำสั่ง/Schema โมเดลเริ่มต้น **gemini-3.1-flash-lite** |
| Has valid image | If เรียก API เมื่อ hasImage เป็น true |
| Call Gemini Vision | HTTP Request → POST → Generic Credential Type → Header Auth → **Gemini Test Key** → Send Body JSON → Using JSON → Timeout **25000** ms |
| Validate Vision result | Code ตรวจ JSON ค่า Serial ความชัด และผลที่ขัดแย้ง |
| Prepare Vision audit | Code เตรียมบันทึกผลตรวจภาพ |
| Save Vision audit | Google Sheets → เขียน **Audit_Log** ด้วย **event_id** |
| Restore inspection result | Code คืนค่า ai_* และเหตุผล |
| Save Vision result | Google Sheets → เขียน **Inspection_Log** ด้วย **case_id** |

#### API ที่ใช้ใน WF02

| รายการ | ค่า |
|---|---|
| Method | POST |
| URL | https://generativelanguage.googleapis.com/v1beta/models/gemini-3.1-flash-lite:generateContent |
| Authentication | Header **x-goog-api-key** ผ่าน Credential |
| Content-Type | application/json |
| Body | contents[0].parts มี text และ inlineData ที่มี mimeType/data ส่วน generationConfig กำหนด responseMimeType, responseJsonSchema และ maxOutputTokens |
| Response | candidates[0].content.parts[].text ต้องเป็น JSON และ finishReason เป็น STOP |

ข้อความที่ส่งใช้ขอบเขตตรวจจากภาพตามข้อเสนอ ได้แก่ อ่าน Serial จำแนกอาการที่เห็น ตรวจรอยไหม้/สภาพซีล/ความชัด และยืนยันว่าต้องให้เจ้าหน้าที่ตรวจเสมอ AI ได้รับรูปและคำสั่งตรวจ ส่วน Serial จากทะเบียนนำมาเทียบภายใน n8n

| ฟิลด์ตอบกลับ | ค่าที่คาด |
|---|---|
| visible_serial | ข้อความ หรือ unknown |
| defect_type | DISPLAY_FAILURE, CRACK, BURN_MARK, SEAL_DAMAGE, CORROSION, OTHER, UNKNOWN |
| visible_burn_mark | yes, no, unknown |
| seal_status | intact, abnormal, unknown |
| image_quality | adequate, poor |
| technical_test_required | true หรือ false |
| human_review_required | true |

ลอง API ง่ายที่สุดด้วย **Execute step** ที่ Call Gemini Vision หลังภาพเข้าสู่ Prepare Gemini request ตรวจ Output ของ Node โดยใช้รูปสมมติ หากทดสอบใน Postman ให้ใช้ POST และ URL ด้านบน ใน Headers ใส่ Content-Type และ **x-goog-api-key** จากตัวแปรลับของโปรแกรม ใน Body เลือก raw JSON ใช้ body จาก **Prepare Gemini request → payload** ผลลัพธ์ตัวอย่างมีใน **mock/Gemini_Response_Fixtures.json** Node Prepare Gemini request จัด Base64 และ Schema ให้ HTTP Request Gemini ไม่มี Agent Tools ที่จะสั่งชีตหรืออีเมลได้

[Gemini API](https://ai.google.dev/api/generate-content) · [Image inputs](https://ai.google.dev/gemini-api/docs/image-understanding) · [Structured output](https://ai.google.dev/gemini-api/docs/structured-output) · [Gemini 3.1 Flash-Lite](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-lite) · [Google Drive operations](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googledrive/file-operations/)

### WF03 · Decision / Approval

| Node | ตั้งค่า / ผลที่ตรวจ |
|---|---|
| Run manually | Manual Trigger รันหลังยืนยันและหลังสั่งอนุมัติ |
| Run on schedule | Schedule Trigger → `0 10,30,50 * * * *` |
| Read cases for decision | Google Sheets → Get Row(s) จาก **Inspection_Log** |
| Read warranty rules | Google Sheets → Get Row(s) จาก **Warranty_Rules** เปิด **Settings → Execute Once** |
| Apply rules and check approval | Code เทียบกฎ ตรวจการเปลี่ยนหลักฐานและบันทึกการอนุมัติ |
| Prepare decision audit | Code เตรียมบันทึกผู้ดำเนินการและ Rule ID/Version |
| Save decision audit | Google Sheets → เขียน **Audit_Log** ด้วย **event_id** |
| Restore decision rows | Code คืนผลเสนอและข้อมูลอนุมัติ |
| Save decision and approval | Google Sheets → เขียน **Inspection_Log** ด้วย **case_id** |

### WF04 · Dispatch

| Node | ตั้งค่า / ผลที่ตรวจ |
|---|---|
| Run manually | Manual Trigger รันเพื่อสร้างไฟล์ แล้วรันอีกครั้งเพื่อปิดชุด |
| Run on schedule | Schedule Trigger → `0 15,35,55 * * * *` |
| Read cases for dispatch | Google Sheets → Get Row(s) จาก **Inspection_Log** |
| Read vendor directory | Google Sheets → Get Row(s) จาก **Vendor_Master** เปิด **Settings → Execute Once** |
| Read dispatch batches | Google Sheets → Get Row(s) จาก **Dispatch_Batches** เปิด **Settings → Execute Once** |
| Plan one dispatch batch | Code เลือกเคสอนุมัติแล้ว จัดกลุ่ม หรือหยิบชุดที่สร้างไฟล์แล้ว |
| Finalize saved document | If ถ้ามีเอกสารแล้วไป Claim batch กรณีอื่นไปสร้างร่าง |
| Prepare reservation row | Code ตั้งชุดเป็น UPLOADING |
| Reserve Drive upload | Google Sheets → เขียน **Dispatch_Batches** ด้วย **batch_id** |
| Build dispatch document | Code สร้าง TXT UTF-8 และ Binary field **data** |
| Upload dispatch document | Google Drive → File → Upload → Input Data Field Name **data**, File Name **{{ $json.file_name }}**, Parent Drive **My Drive**, Parent Folder **By ID** |
| Capture Drive document ID | Code อ่าน id ที่ Drive คืนมาและสร้าง URL |
| Save uploaded document | Google Sheets → เขียน **Dispatch_Batches** ด้วย **batch_id** ให้เป็น DOCUMENT_READY |
| Claim batch | If เคลมไป Build claim rows และซ่อมไป Build repair rows |
| Build claim rows | Code สร้าง CL- ตามด้วย case_id |
| Save claim records | Google Sheets → เขียน **Claim_Records** ด้วย **claim_id** |
| Build repair rows | Code สร้าง RP- ตามด้วย case_id |
| Save repair records | Google Sheets → เขียน **Repair_Records** ด้วย **repair_id** |
| Prepare dispatch audit | Code จัด Audit ต่อเคส |
| Save dispatch audit | Google Sheets → เขียน **Audit_Log** ด้วย **event_id** |
| Build dispatched case rows | Code เตรียม DRAFT_READY และ batch_id |
| Save case handoff status | Google Sheets → เขียน **Inspection_Log** ด้วย **case_id** |
| Finish dispatch batch | Code เตรียมเวลาเสร็จและสถานะ COMPLETE |
| Complete dispatch batch | Google Sheets → เขียน **Dispatch_Batches** ด้วย **batch_id** |

ถ้าชุดค้าง UPLOADING ให้ค้นชื่อ **batch_id.txt** ใน Drive ก่อน หากพบไฟล์ที่ถูกต้อง ใส่ **document_id** และ **document_url** รูปแบบ **https://drive.google.com/open?id=FILE_ID** แล้วตั้ง DOCUMENT_READY และรัน WF04 ต่อ ถ้าตรวจแล้วไม่มีไฟล์และไม่มี Execution กำลังทำงาน ให้ผู้ดูแลสำรองแถว UPLOADING ในชีตทดสอบก่อนนำแถวจองนั้นออกและรันใหม่

ถ้าชุดค้าง **DOCUMENT_READY** ให้ผู้ดูแลหยุดตารางเวลา WF04 และรอให้รอบที่กำลังทำงานจบ เปิดข้อผิดพลาดจาก Node **Plan one dispatch batch** แล้วตรวจแถวชุดใน **Dispatch_Batches**

- ถ้าขึ้น **Invalid document batch** ให้ตรวจรูปแบบ **document_url** และเปิดไฟล์ที่อ้างใน Drive ตรวจ **route** กับ **snapshot_json** ว่าตรงกับร่าง หากผิดเฉพาะ URL ให้แก้จาก ID ของไฟล์ที่ตรวจแล้วตามรูปแบบด้านบน
- ถ้าขึ้น **Batch conflicts with case status** ให้เทียบ **case_id**, **approved_at** และเส้นทางอนุมัติในชุดกับ **Inspection_Log** ทุกเคสต้องอยู่ใน **APPROVED_DISPATCH** หรือ **DRAFT_READY** และ **batch_id** ต้องว่างหรือตรงกับชุดนี้ ตรวจด้วยว่ามีแถวติดตามหรือ Audit เขียนไปแล้วหรือยัง หากข้อมูลอนุมัติเปลี่ยนจริง ให้เก็บชุดและร่างเดิมไว้พร้อมบันทึกเหตุ แล้วให้ผู้อนุมัติยืนยันตามข้อมูลล่าสุดก่อนให้ผู้ดูแลจัดการชุดเดิม สำหรับการตรวจรับให้ใช้สำเนาชีตและโฟลเดอร์ใหม่เพื่อเริ่มเส้นทางทดสอบใหม่
- เมื่อข้อมูลชุดและเคสตรงกัน ให้รันด้วยมือและตรวจว่าได้ **COMPLETE** ที่ชุดและ **DRAFT_READY** ที่ทุกเคสก่อนเปิดตารางเวลาอีกครั้ง WF04 หยิบชุด **DOCUMENT_READY** ก่อนสร้างชุดใหม่ ชุดที่ยังขัดกันจึงขวางชุดถัดไป

### WF05 · Monitor

| Node | ตั้งค่า / ผลที่ตรวจ |
|---|---|
| Run manually | Manual Trigger ทดสอบอีเมลภายใน |
| Run on schedule | Schedule Trigger → `0 0 8 * * 1-5` เวลาไทย |
| Read cases for reminders | Google Sheets → Get Row(s) จาก **Inspection_Log** |
| Read claim tracking | Google Sheets → Get Row(s) จาก **Claim_Records** เปิด **Settings → Execute Once** |
| Read repair tracking | Google Sheets → Get Row(s) จาก **Repair_Records** เปิด **Settings → Execute Once** |
| Read draft tracking | Google Sheets → Get Row(s) จาก **Dispatch_Batches** เปิด **Settings → Execute Once** |
| Read warranty expiries | Google Sheets → Get Row(s) จาก **Meter_Master** เปิด **Settings → Execute Once** |
| Read reminder audit | Google Sheets → Get Row(s) จาก **Audit_Log** เปิด **Settings → Execute Once** |
| Build daily reminder | Code รวมงานค้าง ประกันหมดใน 30 วัน และรายการเกิน SLA ครั้งเดียวต่อวัน |
| Prepare email reservation | Code เตรียม MAIL_RESERVED |
| Reserve daily reminder | Google Sheets → เขียน **Audit_Log** ด้วย **event_id** ก่อนส่ง |
| Send internal reminder | Gmail → Message → Send → To = อีเมลทดสอบภายใน → Subject/Message คง Expression เดิม → Email Type = Text |
| Mark email accepted | Code ตรวจ Gmail message ID |
| Save email delivery result | Google Sheets → เขียน **Audit_Log** ด้วย **event_id** เป็น MAIL_ACCEPTED |

ถ้า Audit ค้าง MAIL_RESERVED ให้ตรวจ Gmail Sent และ Execution ก่อน Gmail อาจส่งสำเร็จแต่ขั้นเขียนชีตล้มเหลว หากยังไม่ส่งจริงและไม่มีงานซ้อน ให้ผู้ดูแลสำรอง Audit แถวเดิมในชุดทดลองก่อนนำรายการจองออกและรันอีกครั้ง

### WF06 · Error

| Node | ตั้งค่า / ผลที่ตรวจ |
|---|---|
| Catch workflow failure | Error Trigger ตั้งให้ WF01–WF05 อ้างจาก Settings → Error Workflow |
| Summarize execution failure | Code สรุปชื่อ Workflow, Node และ Execution ID |
| Prepare error audit | Code จัดแถว WORKFLOW_FAILED |
| Save workflow failure | Google Sheets → เขียน **Audit_Log** ด้วย **event_id** หากชีตล้มเหลว Workflow ยังพยายามเรียก Gmail ต่อ |
| Email workflow administrator | Gmail → Message → Send → To = อีเมลผู้ดูแลทดสอบ → Type = Text คง Expression Subject/Message |

Error Trigger ใช้กับการรันอัตโนมัติ การกดรันเองให้ดูข้อผิดพลาดใน Executions ส่วนความผิดพลาดที่ WF02 รับมือได้จะมีเหตุผลในเคสและเข้าคิวเจ้าหน้าที่

[Error workflows](https://docs.n8n.io/flow-logic/error-handling/) · [Gmail Send](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.gmail/message-operations/)

## 7. ขั้นตอนตรวจรับ

ใช้สำเนาชีตทดสอบใหม่และปิดตารางเวลาของ WF01–WF05 ระหว่างตรวจรับ ตรวจว่าเปิด **Execute Once** ครบตามหัวข้อ 6

1. รัน WF01 บนข้อมูลตัวอย่าง **17 แถว** ใน **Scan_Inbox** ตรวจ Output ของ **Read meter register** ให้ได้ **15 รายการ** และตรวจ **Inspection_Log** ให้ได้ **16 เคส** แบ่งเป็น **11 เคส WAIT_INSPECTION** และ **5 เคส REVIEW_INTAKE** รัน WF01 ซ้ำแล้วตรวจว่าจำนวนเคสยังเป็น 16
2. อัปโหลด **meter_SM101.png** แล้วตั้ง **photo_file_id** และ **inspection_ready=YES** เฉพาะ **SM-T001** ใช้สำเนา WF02 ที่ยังไม่ Publish และเชื่อมกับชีตทดสอบ ที่ Output ของ **Call Gemini Vision** เปิดมุมมอง JSON แล้วใช้ **Edit** เพื่อใส่ค่าภายในคีย์ **SM-T001** จาก **mock/Gemini_Response_Fixtures.json** เป็นหนึ่ง item ใน array แล้วกด **Save** เพื่อ pin ค่า หากยังไม่มี Output ให้รัน **Execute step** ให้มีผลใน Node นี้ก่อน รันสำเนา WF02 จาก Manual Trigger แล้วตรวจ **case_status=WAIT_HUMAN_CONFIRM**, **ai_status=OK** และ **ai_serial=SM101**
3. ใช้แถว SM-T001 ใน **Test_Cases** กรอก Checklist, **reviewer_email** เช่น **tester@example.invalid** และ **human_notes** แล้วตั้ง **human_confirmed=YES** รัน WF03 และตรวจ **WAIT_APPROVAL** กับ **proposed_route=CLAIM**
4. ลองรัน WF04 ระหว่างรออนุมัติ ควรยังไม่มีชุดของเคสนี้ จากนั้นกรอก approver_email, approval_note และ APPROVE แล้วรัน WF03 ให้ได้ APPROVED_DISPATCH
5. รัน WF04 สองครั้ง เปิด TXT ใน Drive แล้วตรวจ ID ของเคสใน Claim_Records และ Audit_Log รัน WF04 ซ้ำอีกครั้งเพื่อเช็กการกันรายการเดิม
6. รัน WF05 และตรวจกล่องอีเมลภายใน ควรเห็น **CL-MOCK-OVERDUE** ในหัวข้อเกิน SLA และรันซ้ำวันเดียวกันแล้วได้อีเมลเพียงครั้งเดียว
7. ทดสอบ WF06 สร้าง Workflow ทดสอบแยกโดยต่อ Schedule Trigger → Stop And Error ตั้ง Error Workflow เป็น WF06 แล้ว Publish ชั่วคราว ตรวจ Audit/กล่องอีเมลหลังเกิดข้อผิดพลาดหนึ่งครั้ง และปิดตารางเวลาของ Workflow ทดสอบ

| เคส | ค่าที่ใช้เทียบ |
|---|---|
| T001 + T002 | ใช้สำเนาชีตใหม่หรือทดสอบแทนขั้นที่ 5 อนุมัติทั้งคู่ก่อนรัน WF04 ครั้งแรก ตรวจว่าทั้งสอง Case ID อยู่ใน **Dispatch_Batches** ชุดเดียวกัน |
| T003 / T004 | หมดประกัน ซ่อมได้เทียบกับพิจารณาจำหน่าย |
| T005 | รอยไหม้/ซีลผิดปกติ ให้ตรวจเพิ่ม |
| T006 | กฎมีผลพร้อมกันสองฉบับ ให้ตรวจเพิ่ม |
| T007 | ใช้ภาพ T001 กับ T007 และ fixture ของ **SM-T007** ตรวจ **ai_reason=SERIAL_MISMATCH** |
| T008 | ใช้ภาพเบลอและ fixture ของ **SM-T008** ตรวจ **ai_reason=POOR_IMAGE** |
| T009 | วันรับเข้าตรงวันสุดท้ายของประกัน ยังเป็น ACTIVE |
| T010 | เว้น **photo_file_id** ตั้ง **inspection_ready=YES** แล้วรัน WF02 ตามปกติ ตรวจ **ai_reason=MISSING_OR_INVALID_FILE_ID** |
| T011 | หลักฐานไม่ครบ ให้ตรวจเพิ่ม |
| T012–T016 | ทะเบียนซ้ำ ไม่พบทะเบียน ID ซ้ำ วันรับเข้าผิด และวันประกันไม่ครบ |

หลังทดสอบด้วย fixture ให้ **Unpin** ที่ **Call Gemini Vision** ใช้เคสใหม่หรือสำเนาชีตทดสอบใหม่เพื่อทดลอง Gemini จริงตามหัวข้อ 4 ตรวจว่า API คืน JSON ที่อ่านได้และบันทึกผลลงชีต ระบบจะให้ **ai_status=OK** เมื่อผ่านเกณฑ์ หรือ **NEEDS_REVIEW** พร้อมเหตุผลเมื่อภาพหรือข้อมูลไม่ผ่านเกณฑ์ ผลอ่านภาพจริงอาจต่างจาก fixture

[Pin และแก้ข้อมูลทดสอบใน n8n](https://docs.n8n.io/build/work-with-data/pin-and-mock-data/#edit-output-data)

ในการประชุมตรวจคอลัมน์ ให้ทีมเทียบชื่อและความหมายใน Column_Dictionary กับทะเบียนเดิมและกฎจริง โดยเริ่มจาก Serial กับ barcode, วันตัดสิทธิ, รหัสบริษัท/รุ่น, ข้อยกเว้น, หลักฐาน, ผู้ยืนยัน, ผู้อนุมัติ, วันส่งและ SLA

## 8. แก้ปัญหาที่พบบ่อย

| อาการ | ตรวจจุดนี้ |
|---|---|
| WF01 ไม่สร้างเคส | ชื่อแท็บ หัวตาราง และรูปแบบ scan_id |
| พบ DUPLICATE_BARCODE หลายเคสพร้อมกัน | ตรวจ **Execute Once** ที่ **Read meter register** และเทียบจำนวนรายการ Output กับจำนวนแถวทะเบียน |
| พบทะเบียนใน Excel แต่ค้นไม่เจอ | เปรียบเทียบบาร์โค้ดทั้งสองแท็บจาก Formula bar ว่าศูนย์นำหน้าครบ |
| Google Sheets แจ้ง Column names changed | เลือก Document/Sheet ใหม่ Refresh mapping และตรวจ Column to Match On |
| วันที่ผิด | เลือก Plain text แล้วกรอกใหม่เป็น YYYY-MM-DD ค.ศ. |
| Drive 403/404 | เปิดไฟล์ด้วยบัญชี Drive Credential ตรวจสิทธิและ File ID |
| Gemini 400 | ตรวจชื่อโมเดล, MIME, Base64 และ Schema |
| Gemini 401/403 | ตรวจชื่อ Header และสิทธิ API key ของโครงการ |
| Gemini 404 | ตรวจรุ่นที่เปิดให้ใช้ในบัญชี |
| Gemini 429 / 5xx / Timeout | ตรวจโควตา/บริการ ดู Execution และเข้าคิวตรวจภาพใหม่เมื่อพร้อม |
| ไม่ออกจาก WAIT_APPROVAL | ตรวจอีเมลผู้อนุมัติ, หมายเหตุ, คำสั่ง APPROVE และฟิลด์ approval_issue |
| ไม่ได้ร่าง | ตรวจสถานะ APPROVED_DISPATCH, บริษัทใน Vendor_Master และสิทธิโฟลเดอร์ |
| สร้างไฟล์แล้วไม่มีแถวติดตาม | รัน WF04 รอบที่สอง หากค้าง **DOCUMENT_READY** ให้ตรวจข้อผิดพลาดและเทียบชุดกับเคสตามหัวข้อ 6 |
| ไม่มีอีเมล | ตรวจ To, Gmail Sent, Inbox และ Audit ของวันนั้น |
| Error Trigger เงียบ | ตรวจการตั้ง Error Workflow และทดสอบแบบ Schedule |

## 9. สิ่งที่ต้นแบบทำได้และข้อจำกัด

ชุดนี้ทำร่าง TXT และเตรียมข้อมูลติดตามไว้ให้ เจ้าหน้าที่ตรวจทานและส่งเคลมหรือส่งซ่อมจริง ส่วน Gmail ใช้กับการแจ้งเตือนภายในและแจ้งผู้ดูแล ข้อมูลกฎและวันตัดสิทธิที่มากับไฟล์เป็นข้อมูลสมมติ ต้องเทียบกับสัญญาจริงก่อนนำไปใช้กับการตัดสินสิทธิ

การจับคู่ด้วย ID และการจองสถานะก่อนสร้าง Drive file หรือส่ง Gmail ช่วยกันการรันซ้ำแบบทีละงาน ชุดต้นแบบไม่มีธุรกรรมครอบหลายแท็บและบริการภายนอกพร้อมกัน จึงควรใช้เพียงหนึ่งสำเนาของแต่ละ Workflow ต่อชีตในระหว่างทดสอบ ถ้าบางส่วนทำงานสำเร็จแล้วให้ทำตามกรณีกู้คืนของ WF04/WF05

ไฟล์ตั้งให้เก็บ Execution ที่ผิดพลาด และปิดการเก็บผลรันสำเร็จ/รันด้วยมือโดยค่าเริ่มต้น ตรวจนโยบายข้อมูลของโครงการก่อนเปลี่ยนการเก็บ Execution เพราะขั้นเรียก Vision มีภาพในข้อมูลระหว่างประมวลผล
