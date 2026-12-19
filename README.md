# ระบบบันทึกและพยากรณ์กระแสเงินสด (Cash Cast AI)

โครงงานปริญญานิพนธ์ คณะวิทยาการสารสนเทศ มหาวิทยาลัยมหาสารคาม

## โครงสร้างไฟล์แผนภาพ

### 1. Context Diagram (`Context-Diagram/`)
- `context_diagram_cash_cast_ai.png`
- `context_diagram_cash_cast_ai.svg`
- `context_diagram_cash_cast_ai.drawio`
- `Context Diagram - ระบบบันทึกและพยากรณ์กระแสเงินสด.md`

### 2. Data Flow Diagram Level 1 (`DFD-Level-1/`)
- **ส่วนที่ 1 (Process 1.0 – 6.0):**
  - `dfd_level1_part1_cash_cast_ai.png`
  - `dfd_level1_part1_cash_cast_ai.svg`
  - `dfd_level1_part1_cash_cast_ai.drawio`
- **ส่วนที่ 2 (ต่อ) (Process 7.0 – 11.0):**
  - `dfd_level1_part2_cash_cast_ai.png`
  - `dfd_level1_part2_cash_cast_ai.svg`
  - `dfd_level1_part2_cash_cast_ai.drawio`

## สรุป Process หลักและ Data Store
- **Processes (1.0 – 11.0):** จัดการข้อมูลผู้ใช้, การจัดหมวดหมู่รายการ, จัดการรายรับ, จัดการรายจ่าย, สกัดข้อความจากรูปภาพ(OCR), สกัดข้อความจากไฟล์เสียง (speech to text), ค้นหาประวัติธุรกรรมย้อนหลัง, จัดทำข้อมูลรายงาน, จัดทำแดชบอร์ด, พยากรณ์แนวโน้มกระแสเงินสด, ส่งออกข้อมูลธุรกรรม
- **Data Stores (D1 – D6):** `D1 ข้อมูลผู้ใช้งาน`, `D2 ข้อมูลรายรับ`, `D3 ข้อมูลรายจ่าย`, `D4 หมวดหมู่รายการ`, `D5 ข้อมูลไฟล์สื่อ`, `D6 ข้อมูลผลการพยากรณ์`
