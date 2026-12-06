# รายงานวิเคราะห์และเปรียบเทียบสถาปัตยกรรมเวิร์คโฟล Smart Meter (n8n)

**วันที่จัดทำ:** 7 ธันวาคม 2026  
**ขอบเขต:** เปรียบเทียบเวิร์คโฟลอ้างอิงแบบ Single-Purpose (13 โหนด) กับ `Smart Meter Pilot | Main` (41 โหนด) และ `Smart Meter Pilot | Main v2` (48 โหนด)

---

## 1. สรุปผู้บริหาร (Executive Summary)

- **`Smart Meter Pilot | Main`** (`z6hvz4pnGKGgWobH`, 41 โหนด) ออกแบบเป็นระบบ **End-to-End** ครบวงจรตั้งแต่รับเข้าสแกน → คัดกรองด้วยกฎประกัน + AI → รอคนยืนยัน/อนุมัติ 2 ด่าน → ออกใบเคลม/ใบซ่อม → บันทึก Audit Log และแจ้งเตือนอีเมลตาม Role จาก Google Sheet (`Notification_Config`)
- **เวิร์คโฟลอ้างอิงในภาพ** (~13 โหนด) ออกแบบเป็นระบบ **Single-Purpose** เฉพาะช่วงจำแนกสาเหตุเคลมและส่งอีเมลสรุปรายบริษัท จึงมีจำนวนโหนดน้อยกว่ามาก
- **`Smart Meter Pilot | Main v2`** (`dvVqRwqLkBkm38kh`, 48 โหนด) ผสานจุดเด่นของทั้งสองแนวทางเข้าด้วยกัน ได้แก่ **Lookup-first Pre-filter** (ประหยัด Token), **โหนด Google Gemini สำเร็จรูป**, และ **Monthly Claim Summary** พร้อมจัดกลุ่มโหนดบน Canvas

---

## 2. ตารางเปรียบเทียบเวิร์คโฟล

| หัวข้อเปรียบเทียบ | เวิร์คโฟลอ้างอิง (ในภาพ) | `Smart Meter Pilot | Main` (v1) | `Smart Meter Pilot | Main v2` |
|---|---|---|---|
| **จำนวนโหนด** | ~13 โหนด | 41 โหนด | 48 โหนด (จัดกลุ่ม 3 กล่องหลัก) |
| **ขอบเขตงาน** | จำแนกสาเหตุเคลม → ลงชีต → ส่งเมลสรุป | ครบวงจร: Intake → Screening → Approval → Dispatch | ครบวงจร + Monthly Claim Summary |
| **การใช้ Gemini** | โหนด Google Gemini โดยตรง (เฉพาะเคสที่ไม่ตรง Lookup) | `HTTP Request` ยิง Gemini API (คุม JSON schema ละเอียด) | โหนด Google Gemini สำเร็จรูป (`v1.2`) + Lookup-first Pre-filter |
| **การประหยัด Token** | ส่ง AI เฉพาะเคสที่ Lookup ไม่เจอ | มี `decision_signature` กันเรียก AI ซ้ำ | มีทั้ง `decision_signature` + **Rule Fast-Path** ข้าม AI เมื่อเข้ากฎชัดเจน |
| **Human-in-the-Loop** | ไม่มี (AI จำแนกแล้วบันทึกเลย) | มี 2 ด่าน (`human_confirmed` + `approval_action`) | มี 2 ด่านครบเหมือน v1 |
| **Audit & Governance** | ไม่มี `Audit_Log` แยก | มี `Audit_Log` ทุกเหตุการณ์ + `Error Trigger` แจ้งแอดมิน | มีครบเหมือน v1 |
| **การแจ้งเตือนอีเมล** | สรุปยอดรายบริษัทผู้ผลิต | แจ้งเตือนรายเคสตาม Role (`Notification_Config`) | แจ้งเตือนรายเคส + สาขา **Monthly Claim Summary** แยกอิสระ |

---

## 3. ทำไมจำนวนโหนดถึงต่างกันมาก?

1. **ขอบเขตงาน (End-to-End vs Single-Purpose):** เวิร์คโฟลในภาพทำเพียง 1 ช่วงงาน (จำแนกสาเหตุเคลม) ขณะที่ `Smart Meter Pilot` ครอบคลุม 4 ช่วงงานต่อเนื่องกัน
2. **Human-in-the-Loop 2 ด่าน:** ระบบของเราไม่ปล่อยให้ AI อนุมัติเคลมหรือปฏิเสธเอง ต้องผ่านการยืนยันผลตรวจ (`WAIT_HUMAN_CONFIRM`) และการอนุมัติ (`WAIT_APPROVAL`)
3. **ความปลอดภัยและตรวจสอบย้อนหลังระดับ Production:** มี `Audit_Log`, `decision_signature` ป้องกันการประมวลผลซ้ำ, โหนด `Restore rows` เพื่อรักษาข้อมูลเดิมหลังเขียน Google Sheet, และ `Error Trigger` สำหรับแจ้งผู้ดูแลระบบ

---

## 4. สิ่งที่ปรับปรุงเพิ่มเติมใน `Main v2`

- **Lookup-first Pre-filter (`Needs AI Review?` + `Build Rule-Only Screening`):** เคสที่ประกันหมดอายุ, ไม่พบในทะเบียน, หลักฐานไม่ครบ, หรือมีอาการตัดสิทธิ์ชัดเจน (ไหม้/น้ำเข้า/ซีลขาด/กระแทก) จะผ่านทางด่วน `RULE-LOOKUP` โดยไม่เสีย Token เรียก Gemini
- **Native Google Gemini Node (`Gemini - Classify Screening`):** เปลี่ยนจาก `HTTP Request` เป็นโหนด Google Gemini โดยตรง เพื่อให้อ่านและนำเสนอได้ง่ายขึ้น
- **Monthly Claim Summary (`Run Monthly Claim Summary` → `Email Manufacturer - Claim Summary`):** แยก Trigger อิสระเพื่อสรุปยอด `Claim_Records` รายบริษัทผู้ผลิต ไม่ยิงอีเมลซ้ำทุกครั้งที่มีแถวใหม่

---

## 5. ข้อแนะนำการใช้งานจริง (บูธ vs เฟสถัดไป)

- **สำหรับขึ้นบูธ / สาธิตซ้ำ:** แนะนำใช้ **`Smart Meter Pilot | Main` (`z6hvz4pnGKGgWobH`)** คู่กับ **`Smart Meter | Reset Demo` (`ByW5C4KI7sc7nP9K`)** เนื่องจากผ่านการทดสอบ End-to-End ครบทุกรอบแล้ว
- **สำหรับพัฒนาต่อ / นำเสนอสถาปัตยกรรมเฟสถัดไป:** ใช้ **`Smart Meter Pilot | Main v2` (`dvVqRwqLkBkm38kh`)** และหากต้องการให้หน้า Canvas กระชับยิ่งขึ้น แนะนำแยกสาขา `Monthly Claim Summary` ออกเป็นเวิร์คโฟลย่อยต่างหาก

---

> **Iron Rule Reminder:** No key, token, password, or secret appears in this handoff, the checkpoint, the PR body, or any log from this session. Secrets were handled by presence/count checks only.
