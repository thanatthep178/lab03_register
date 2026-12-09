# Lab L3 · Answers

## ตารางทดสอบ AC1–AC6

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
| :--- | :--- | :--- | :--- |
| AC1 | ทุกช่องว่าง กด Register | “Required” 4 ช่อง ไม่มี SnackBar | แสดง “Required” ครบทั้ง 4 ช่อง ไม่มี SnackBar และตัวนับยังคงเป็น Registered: 0 |
| AC2 | Name “ Nok ” ช่องอื่นถูก (เช่น Student ID “6612345”) | SnackBar “Thanatthep (67112938)” | แสดง SnackBar “Registered: Thanatthep (67112938)” โดยตัดช่องว่างหัวท้ายของชื่อออก |
| AC3 | Student ID “66a2345” | “Digits only” | แสดงข้อความ error “Digits only” ใต้ช่อง Student ID |
| AC3 | Student ID “661234” (6 หลัก) | “Must be 7–10 digits” | แสดงข้อความ error “Must be 7–10 digits” ใต้ช่อง Student ID |
| AC4 | Email “nok@mail” | “Invalid email” | แสดงข้อความ error “Invalid email” ใต้ช่อง Email |
| AC5 | Year 0 แล้ว 9 | “Must be 1–8” ทั้งสองค่า | แสดงข้อความ error “Must be 1–8” ใต้ช่อง Year ทั้งเมื่อกรอก 0 และ 9 |
| AC5 | Year 1 แล้ว 8 | ผ่าน ไม่มี error | ผ่าน ไม่มีข้อความ error ทั้งค่า 1 และ 8 |
| AC6 | กรอกถูกทุกช่อง กด Register | SnackBar ช่องว่างหมด “Registered: 1” | แสดง SnackBar “Registered: ...” ช่องกรอกถูกล้างว่างทั้งหมด และตัวนับเปลี่ยนเป็น Registered: 1 |

---

## Q1 · Requirement → โค้ด
เลือก **AC3 (รหัสนักศึกษาต้องเป็นตัวเลขความยาว 7–10 หลัก)**:
* **บรรทัดใน `lib/validators.dart`:** อยู่ในฟังก์ชัน `validateStudentId` บรรทัดที่ 13 (`if (!_digits.hasMatch(text)) return 'Digits only';`) สำหรับตรวจว่าเป็นตัวเลขล้วน และบรรทัดที่ 14 (`if (text.length < 7 || text.length > 10) return 'Must be 7–10 digits';`) สำหรับตรวจความยาว 7–10 หลัก
* **การตรวจสอบ:** ตรวจด้วย unit test ชื่อ `'AC3: non-digits are rejected'` และ `'AC3: 6 and 11 digits are rejected, 7 and 10 are OK'` ใน `test/validators_test.dart` รวมถึงแถว AC3 ในตารางทดสอบด้านบน
* **หาก requirement เปลี่ยนเป็น “รหัส 8 หลักพอดี”:** ต้องแก้เงื่อนไขบรรทัดที่ 14 ใน `validateStudentId` (`lib/validators.dart`) จาก `if (text.length < 7 || text.length > 10)` เป็น `if (text.length != 8) return 'Must be 8 digits';` (และอัปเดตข้อความคาดหวังในไฟล์ test ให้ตรงกัน)

## Q2 · Event flow
1. **ลำดับการทำงานเมื่อกดปุ่ม Register:**
   * ผู้ใช้แตะปุ่ม `FilledButton` ซึ่งเรียก callback `_register()` ใน `_RegisterPageState`
   * `_register()` เรียก `_formKey.currentState!.validate()` เพื่อสั่งรัน `validator` ของ `TextFormField` ทั้ง 4 ช่องพร้อมกัน หากมีช่องใดคืนข้อความ error ฟังก์ชันจะ `return` หยุดทันทีโดยไม่เพิ่มตัวนับและไม่แสดง SnackBar
   * หากผ่านทุกช่อง ระบบจะดึงค่าที่ `trim()` แล้วจาก `_name` และ `_id` จากนั้นเรียก `setState(() => _count++)` เพื่ออัปเดตค่า `_count` และสั่งให้ Flutter เรียก `build()` วาดหน้าจอใหม่พร้อมตัวเลข `Registered: $_count` ที่เพิ่มขึ้น
   * ถัดมาเรียก `ScaffoldMessenger.of(context).showSnackBar(...)` เพื่อแสดงแถบแจ้งเตือนด้านล่าง และวนลูปล้างข้อความใน controller ทั้ง 4 ตัวด้วย `c.clear()`
2. **ทำไม `_count++` ต้องอยู่ใน `setState` แต่ SnackBar ไม่ต้อง:**
   * `_count` เป็นตัวแปร state ที่ใช้แสดงผลใน `Text('Registered: $_count')` ภายในเมธอด `build()` หากเพิ่มค่าโดยไม่ห่อด้วย `setState()` ตัวแปรจะเปลี่ยนในหน่วยความจำแต่ Flutter จะไม่รู้ว่าต้อง rebuild วิดเจ็ต ทำให้ตัวเลขบนจอไม่อัปเดต
   * ส่วน `ScaffoldMessenger.of(context).showSnackBar(...)` เป็นการสั่งให้ `ScaffoldMessenger` สร้างและแสดง overlay ของ SnackBar ขึ้นมาโดยตรงตามคำสั่ง ไม่ได้อาศัยการ rebuild ตัว `RegisterPage` ใหม่ จึงไม่ต้องใส่ใน `setState()`

## Q3 · ลำดับการตรวจและค่าขอบ
* **เหตุผลที่ `validateStudentId` ตรวจ ว่าง → ตัวเลข → ความยาว ตามลำดับ:**
  1. ตรวจค่าว่าง (`text.isEmpty`) ก่อน เพื่อแยกกรณีที่ผู้ใช้ยังไม่ได้กรอกอะไรเลยให้ขึ้น `'Required'` ชัดเจน แทนที่จะไปฟ้องว่าไม่เป็นตัวเลขหรือความยาวไม่ครบ
  2. ตรวจรูปแบบตัวเลข (`!_digits.hasMatch(text)`) เป็นลำดับถัดมา เพื่อให้แน่ใจว่าอินพุตเป็นตัวเลขล้วนก่อนนับจำนวนหลัก เช่น หากกรอก `'66ab'` (4 ตัวอักษรที่มีตัวอักษรปน) ผู้ใช้จะได้ข้อความ `'Digits only'` ซึ่งตรงจุดกว่า `'Must be 7–10 digits'`
  3. ตรวจความยาว (`text.length < 7 || text.length > 10`) เป็นขั้นสุดท้าย เพราะมั่นใจแล้วว่าข้อมูลไม่ว่างและเป็นตัวเลขทั้งหมด จึงแจ้งขอบเขตจำนวนหลักที่ถูกต้องได้แม่นยำ
* **ค่าขอบที่เลือกทดสอบ:**
  * **Year (ช่วงที่ยอมรับคือ 1–8):** เลือก **`0` และ `1`** (ขอบล่าง: `0` คือนอกช่วงตัวแรกต้องขึ้น `'Must be 1–8'`, `1` คือค่าต่ำสุดที่ต้องผ่าน) และ **`8` และ `9`** (ขอบบน: `8` คือค่าสูงสุดที่ต้องผ่าน, `9` คือนอกช่วงตัวแรกต้องขึ้น `'Must be 1–8'`)
  * **Student ID (ความยาวที่ยอมรับคือ 7–10 หลัก):** เลือก **ความยาว `6` หลัก (เช่น `'661234'`) และ `7` หลัก (เช่น `'6612345'`)** เพื่อเช็กขอบล่างระหว่างไม่ผ่านกับผ่าน รวมถึง **ความยาว `10` หลัก และ `11` หลัก** เพื่อเช็กขอบบนว่าไม่ตัดเกินหรือขาดไป 1 หลัก

## การใช้ AI
มีการใช้ผู้ช่วย AI ช่วยตรวจสอบโค้ดใน `lib/validators.dart` และ `lib/main.dart` ช่วยแก้ปัญหาข้อความขีดกลางใน unit test และช่วยจัดโครงร่างคำตอบกับตารางทดสอบในไฟล์นี้ โดยผู้เขียนได้รันทดสอบบนเครื่องจริงและตรวจสอบการทำงานด้วยตนเอง