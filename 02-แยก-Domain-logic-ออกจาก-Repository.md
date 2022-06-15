Domain model ที่เราใช้ในการคำนวณในส่วนของ Domain ไม่ควรจะเป็น object ตัวเดียวกับที่ใช้ save ลง Database; ใช้ **DTOs** คั่นเช่นกัน

และเราไม่ควรพึ่งพาเครื่องมือของ Database (เช่น SQL) ให้ทำการคำนวณที่เกี่ยวข้องกับ Business logic มากเกินไป (ไม่ทำเลย, ถ้าเป็นไปได้)

**ในส่วนของ Domain ไม่ควรมีโค้ด library ของ Database หรืออะไรมาปนทั้งนั้น, Domain ควรจะเป็น code Golang เพียว ๆ**

# เทคนิคที่มีประโยชน์
- **พยายามใช้ pattern `read-modify-write` ถ้าเป็นไปได้** คือ read ข้อมูลออกจาก Database มาแก้บน application แล้ว save กลับลงไป
- `Optimistic Locking/Pessimistic Locking` ในการทำ `read-modify-write` จะต้องใช้ Lock เพื่อป้องกัน concurrent request เซฟข้อมูลทับกัน; SQL Database ใช้ `Pessimistic Locking` ง่าย (ก็คือ transaction ธรรมดา) ส่วน NoSQL บางตัวอาจจะต้องใช้ `Optimistic Locking` แทน คือทำ retry loop ที่ฝั่ง application

# ข้อดี
ทำ test ส่วนของ logic ง่าย, อ่านรู้เรื่อง (กว่า Business logic in SQL), debug ง่าย, แก้ไขง่าย

โค้ดหลักไม่ขึ้นกับยี่ห้อของ Database ทำให้สามารถเปลี่ยน Database ในอนาคตได้ง่ายกว่า

# ข้อเสีย
- เหมือนข้อก่อนหน้า คือเพิ่มงานดูแลการแปลง Domain models ไปเป็น DTOs และแปลงกลับ
- `read-modify-write` ทำงานช้ากว่าการใช้ SQL คำนวณบน Database เลย (แต่ในหลาย ๆ ครั้ง เราอาจจะต้องการ `Maintainability over Performance`...?)
- `read-modify-write` อาจจะทำไม่ได้ ถ้าเราต้องการอัพเดตหลาย Entity พร้อม ๆ กัน ...ดูต่อหัวข้อ `แยก logic ของ Entity ออกจากกัน`

# ตัวอย่าง
ใน Repository ควรจะรับข้อมูล entity ในรูปแบบที่เป็น Representation ซึ่งเป็น DTO เท่านั้น ไม่ใช่ Domain model จริง อย่างเช่น `IDoctorQueueRepo` ในไฟล์ [/domain/manage_doctor_queue/doctor_queue_repo.go](/SSripilaipong/queueing-clean-demo/tree/main/domain/manage_doctor_queue/doctor_queue_repo.go) ที่มี input/output เป็น `DoctorQueueRepr` ซึ่งเป็น Representation DTO แทนที่จะเป็น Domain model คือตัว `DoctorQueue` ของจริง

![IDoctorQueueRepo](https://user-images.githubusercontent.com/31329910/173878915-4194674e-d67d-448e-8eff-fdd07a268641.png)

ซึ่งเราก็ต้องทำ function สำหรับแปลงข้อมูลเหมือนเดิม เช่นใน [/domain/manage_doctor_queue/internal/doctor_queue.go](/SSripilaipong/queueing-clean-demo/tree/main/domain/manage_doctor_queue/internal/doctor_queue.go)

![DoctorQueue ToRepr](https://user-images.githubusercontent.com/31329910/173879582-9492e794-c14b-4381-94c6-8a468a17e212.png)

และเราสามารถทำ pattern `read-modify-write` ให้ usecase เรียกใช้ได้แบบง่าย ๆ เพื่อให้ส่วน Domain ไม่มีโค้ดที่เกี่ยวกับ Database โดยสร้าง method `FindByIdAndUpdate()` ใน Repository แล้วส่ง id กับ update function เข้าไป ซึ่งข้างใน update function จะรับข้อมูลที่เป็น Representation มาคำนวณการ update แล้ว return ออกไปให้ Repository save ทำให้เราสามารถทำการ update โดยใช้โค้ด Golang ธรรมดาได้ อย่างเช่นใน [/domain/manage_doctor_queue/internal/usecase.go](/SSripilaipong/queueing-clean-demo/tree/main/domain/manage_doctor_queue/internal/usecase.go)

![Usecase CallVisit](https://user-images.githubusercontent.com/31329910/173878284-b830d20f-55c8-409d-89e3-0e9d4231615e.png)

พอทำแบบนี้แล้ว Logic ของโค้ดเราจะถูกเขียนในรูปแบบของโค้ดภาษา Golang ปกติ ซึ่งสามารถ maintain ได้ง่าย และอ่านได้ง่าย สามารถใช้ algorithm และ data structure ที่เราเลือกเองได้ ไม่ขึ้นกับข้อจำกัดของ database เช่นใน [/domain/manage_doctor_queue/internal/doctor_queue.go](/SSripilaipong/queueing-clean-demo/tree/main/domain/manage_doctor_queue/internal/doctor_queue.go)

![DoctorQueue CallVisit](https://user-images.githubusercontent.com/31329910/173880172-26f48ccc-d438-4d4d-a304-3f9bc1a59819.png)
