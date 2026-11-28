# ระบบบันทึกและพยากรณ์กระแสเงินสด (Cash Cast AI)

โครงงานปริญญานิพนธ์ คณะวิทยาการสารสนเทศ มหาวิทยาลัยมหาสารคาม

## โครงสร้างไฟล์แผนภาพ

### 1. Context Diagram (`Context-Diagram/`)
- `context_diagram_cash_cast_ai.png`
- `context_diagram_cash_cast_ai.svg`
- `context_diagram_cash_cast_ai.drawio`
- `Context Diagram - ระบบบันทึกและพยากรณ์กระแสเงินสด.md`

### 2. Data Flow Diagram Level 1 (`DFD-Level-1/`)
- **ส่วนที่ 1 (Process 1.0 – 5.0):**
  - `dfd_level1_part1_cash_cast_ai.png`
  - `dfd_level1_part1_cash_cast_ai.svg`
  - `dfd_level1_part1_cash_cast_ai.drawio`
- **ส่วนที่ 2 (ต่อ) (Process 6.0 – 10.0):**
  - `dfd_level1_part2_cash_cast_ai.png`
  - `dfd_level1_part2_cash_cast_ai.svg`
  - `dfd_level1_part2_cash_cast_ai.drawio`

## สรุป Process หลักและ Data Store
- **Processes (1.0 – 10.0):** จัดการข้อมูลผู้ใช้, จัดการรายรับ, จัดการรายจ่าย, จัดการข้อมูลจากรูปภาพ, จัดการข้อมูลจากไฟล์เสียง, ค้นหาประวัติธุรกรรมย้อนหลัง, จัดทำข้อมูลรายงาน, จัดทำแดชบอร์ด, พยากรณ์แนวโน้มกระแสเงินสด, ส่งออกข้อมูลธุรกรรม
- **Data Stores (D1 – D5):** `D1 ข้อมูลผู้ใช้งาน`, `D2 ข้อมูลธุรกรรม`, `D3 หมวดหมู่รายการ`, `D4 ข้อมูลไฟล์สื่อ`, `D5 ข้อมูลผลการพยากรณ์`
