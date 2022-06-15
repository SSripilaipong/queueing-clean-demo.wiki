Domain model ที่เราใช้ในการคำนวณในส่วนของ Domain ไม่ควรจะเป็น object ตัวเดียวกับที่ใช้ save ลง Database; ใช้ **DTOs** คั่นเช่นกัน

และเราไม่ควรพึ่งพาเครื่องมือของ Database (เช่น SQL) ให้ทำการคำนวณที่เกี่ยวข้องกับ Business logic มากเกินไป (ไม่ทำเลย, ถ้าเป็นไปได้)

**ในส่วนของ Domain ไม่ควรมีโค้ด library ของ Database หรืออะไรมาปนทั้งนั้น, Domain ควรจะเป็น code Golang เพียว ๆ**

# เทคนิคที่มีประโยชน์
- **พยายามใช้ pattern `read-modify-write` ถ้าเป็นไปได้** คือ read ข้อมูลออกจาก Database มาแก้บน application แล้ว save กลับลงไป
- `Optimistic Locking/Pessimistic Locking` ในการทำ `read-modify-write` จะต้องใช้ Lock เพื่อป้องกัน concurrent request เซฟข้อมูลทับกัน SQL Database ใช้ `Pessimistic Locking` ง่าย (ก็คือ transaction ธรรมดา) ส่วน NoSQL บางตัวอาจจะต้องใช้ `Optimistic Locking` แทน คือทำ retry loop ที่ฝั่ง application

# ข้อดี
ทำ test ส่วนของ logic ง่าย, อ่านรู้เรื่อง (กว่า Business logic in SQL), debug ง่าย, แก้ไขง่าย

โค้ดหลักไม่ขึ้นกับยี่ห้อของ Database ทำให้สามารถเปลี่ยน Database ในอนาคตได้ง่ายกว่า

# ข้อเสีย
เหมือนข้อก่อนหน้า คือเพิ่มงานดูแลการแปลง Domain models ไปเป็น DTOs และแปลงกลับ

# ตัวอย่าง
