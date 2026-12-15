# CP352005 Computer Networks 🌐
### Template Repository สำหรับส่งงานและรายงานผลการเรียนรู้

> **คำชี้แจง:** Repository นี้เป็น **Template ตัวอย่าง** สำหรับนักศึกษารายวิชา **CP352005** ใช้เป็นแนวทางในการจัดโครงสร้างโฟลเดอร์ บันทึกประวัติการทำงาน และส่งงาน (Assignments, Labs และ Certificates) ผ่าน GitHub

---

## 👤 ข้อมูลนักศึกษา (Student Information)

- **ชื่อ - นามสกุล:** นายกันต์พงษ์ อนุรักษ์เจริญ
- **รหัสนักศึกษา:** 683380406-7
- **กลุ่มเรียน (Section):** Section 3
- **อีเมลมหาวิทยาลัย:** kanphong.a@kkumail.com


---

## 📂 โครงสร้าง Repository (Directory Structure)

การจัดวางไฟล์และโฟลเดอร์ใน Repository ควรจัดหมวดหมู่ให้ชัดเจนและเป็นระเบียบ ดังนี้:

```text
CP352005_68XXXXXXX-X/
├── ASSIGNMENTS/                   # โฟลเดอร์เก็บงานการบ้าน / งานที่ได้รับมอบหมาย
│   ├── ASS01/                    # งานการบ้านชุดที่ 1
│   │   └── .gitkeep
│   └── ASS02/                    # งานการบ้านชุดที่ 2 (ตัวอย่าง)
│       ├── CP352005_ASS02.pdf    # รายงานหรือเอกสารประกอบ (.pdf)
│       └── Week1_Sample1.pkt     # ไฟล์จำลองระบบเครือข่าย Cisco Packet Tracer (.pkt)
├── LABORATORY/                    # โฟลเดอร์เก็บงานปฏิบัติการในห้องเรียน (Lab)
│   ├── LAB01/                    # ปฏิบัติการที่ 1
│   └── LAB02/                    # ปฏิบัติการที่ 2
├── CERTIFICATE/                   # โฟลเดอร์เก็บใบประกาศนียบัตร / หลักสูตรอบรม
│   └── CCNA_Enterprise_Networking_Security_and_Automation.pdf
├── .gitignore                     # ไฟล์กำหนดสิ่งที่ไม่ต้องการให้อัปโหลดขึ้น Git
└── README.md                      # ไฟล์สรุปข้อมูลนักศึกษาและตารางติดตามการส่งงาน
```

### รายละเอียดแต่ละโฟลเดอร์
1. **`ASSIGNMENTS/`**: ใช้สำหรับรวบรวมงานการบ้านหรืองานมอบหมายเดี่ยว/กลุ่ม โดยแบ่งโฟลเดอร์ย่อยตามชื่องาน เช่น `ASS01/`, `ASS02/` ภายในประกอบด้วยไฟล์รายงาน PDF, ไฟล์ Cisco Packet Tracer (`.pkt`), หรือโค้ดที่เกี่ยวข้อง
2. **`LABORATORY/`**: ใช้สำหรับเก็บผลการทดลองหรือปฏิบัติการประจำสัปดาห์ เช่น `LAB01/`, `LAB02/`
3. **`CERTIFICATE/`**: ใช้สำหรับจัดเก็บไฟล์หลักฐานใบประกาศนียบัตร เช่น Cisco Networking Academy (CCNA), คอร์สออนไลน์ หรือกิจกรรมที่กำหนดในรายวิชา

---

## 📋 ตารางติดตามการส่งงาน (Submission Tracking)

### 1. การบ้าน (Assignments)
| รหัสงาน | หัวข้องาน | ไฟล์ที่ส่ง | สถานะ | ลิงก์ตรวจงาน |
| :---: | :--- | :---: | :---: | :---: |
| **ASS01** | Assignment 1: Introduction to Network Topology | PDF / PKT | 🟢 Completed | [ดูงานในโฟลเดอร์](ASSIGNMENTS/ASS01/) |
| **ASS02** | Assignment 2: Subnetting & Router Configuration | PDF, PKT | 🟢 Completed | [ดูงานในโฟลเดอร์](ASSIGNMENTS/ASS02/) |
| **ASS03** | Assignment 3: Switching & VLANs | - | ⚪ Not Started | - |

### 2. งานปฏิบัติการ (Laboratory)
| รหัสแลป | หัวข้อปฏิบัติการ | ไฟล์ที่ส่ง | สถานะ | ลิงก์ตรวจงาน |
| :---: | :--- | :---: | :---: | :---: |
| **LAB01** | Lab 1: Basic Packet Tracer & Cable Types | - | 🟡 In Progress | [ดูงานในโฟลเดอร์](LABORATORY/) |
| **LAB02** | Lab 2: IP Addressing & Configuration | - | ⚪ Not Started | [ดูงานในโฟลเดอร์](LABORATORY/) |

### 3. ใบประกาศนียบัตร (Certificates)
| ลำดับ | รายชื่อหลักสูตร / สถาบัน | สถาบันผู้ออกบัตร | สถานะ | เอกสารอ้างอิง |
| :---: | :--- | :---: | :---: | :---: |
| 1 | CCNA: Enterprise Networking, Security, and Automation | Cisco Networking Academy | 🟢 Completed | [ดูใบประกาศ](CERTIFICATE/) |

*หมายเหตุสถานะ: 🟢 Completed (ส่งแล้ว) | 🟡 In Progress / Pending (กำลังดำเนินการ) | ⚪ Not Started (ยังไม่เริ่ม)*

---
