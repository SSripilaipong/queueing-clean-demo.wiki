Domain model ที่เราใช้ในการคำนวณในส่วนของ Domain ไม่ควรจะเป็น object ตัวเดียวกับที่ใช้ save ลง Database

และเราไม่ควรพึ่งพาเครื่องมือของ Database (เช่น SQL) ให้ทำการคำนวณที่เกี่ยวข้องกับ Business logic มากเกินไป (ไม่ทำเลย, ถ้าเป็นไปได้)

# เทคนิคที่มีประโยชน์
- **พยายามใช้ pattern `read-modify-write` ถ้าเป็นไปได้** คือ read ข้อมูลออกจาก Database มาแก้บน application แล้ว save กลับลงไป
- `Optimistic Locking/Pessimistic Locking` ในการทำ `read-modify-write` จะต้องใช้ Lock เพื่อป้องกัน concurrent request เซฟข้อมูลทับกัน SQL Database ใช้ `Pessimistic Locking` ง่าย (ก็คือ transaction ธรรมดา) ส่วน NoSQL บางตัวอาจจะต้องใช้ `Optimistic Locking` แทน คือทำ retry loop ที่ฝั่ง application
- **ออกแบบระบบด้วย `Aggregate Pattern` และเป็น Event-Driven** Aggregate Pattern คือการทำให้ Entity แต่ละตัว เป็น `unit of transaction` หมายความอะไรที่ต้อง update พร้อมกันเป็น transaction เดียว ให้จับมันมาอยู่ใน Entity เดียวกัน ส่วนการ update กับ Entity อื่นนอก Aggregate Boundary ให้ใช้ Event เท่านั้น

**ในส่วนของ Domain ไม่ควรมีโค้ด library ของ Database หรืออะไรมาปนทั้งนั้น, Domain ควรจะเป็น code Golang เพียว ๆ**

# ประโยชน์
ทำ test ส่วนของ logic ง่าย, อ่านรู้เรื่อง (กว่า SQL), debug ง่าย, แก้ไขง่าย

โค้ดหลักไม่ขึ้นกับยี่ห้อของ Database ทำให้สามารถเปลี่ยน Database ในอนาคตได้ง่ายกว่า

# ข้อเสีย
