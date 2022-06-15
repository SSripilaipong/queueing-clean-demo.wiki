**ออกแบบระบบด้วย `Aggregate Pattern`** คือการออกแบบให้ Entity แต่ละตัว เป็น `unit of transaction` หมายความว่า ถ้าเรามีข้อมูลอะไรที่ต้อง update พร้อมกันเป็น transaction เดียว ให้จับมันมาอยู่ใน Entity เดียวกัน (เรียกว่า Aggregate เดียวกัน)

ส่วนการ update ข้อมูลข้ามไปหา Entity อื่น นอก Aggregate Boundary ที่ไม่ได้ต้องการให้ real-time มาก ให้ trigger ด้วย Event เท่านั้น **(ควรเลือกดี ๆ ว่าอะไรที่จำเป็นต้อง update พร้อมกันจริง ๆ และอะไรที่ delay ได้บ้างก็ไม่เสียหาย)**

**ปัญหาของการนำ Aggregate ไปใช้ในระบบขนาดใหญ่** คือหลาย ๆ ครั้ง เราพบว่ามีหลายอย่างที่ต้อง update พร้อมกันมากเกินไป จน Aggregate เราใหญ่ และเริ่มมีหลายอย่างปนกันมั่วซั่ว แนวทางที่ถูกต้องคือควรนำแนวคิดของ `Domain-Driven Design` (จะเล่าให้ฟังใน session ต่อ ๆ ไป~) มาช่วยวิเคราะห์ และแบ่งระบบออกเป็นส่วนย่อย ๆ (Bounded Context) ที่ focus กับปัญหาเล็ก ๆ ทีละเรื่อง ๆ แล้วค่อยออกแบบ Aggregate ที่ช่วยแก้แต่ละปัญหา แยกกันไป

ไม่ควรนำทุกปัญหามารวมกัน แล้วแก้พร้อมกันทีเดียว ไม่งั้นเราก็จะได้ model ขนาดใหญ่ ที่ดูแลยาก (เรียกว่า `God Entity`; ไม่ใช่เรื่องดี)

# ข้อดี
logic กับ data ที่เกี่ยวข้องกัน อยู่ด้วยกัน (แนวคิดของ OOP) ไม่กระจายไปทั่ว และซ่อนจาก class ภายนอก (สมบัติ Abstraction ของ OOP) ทำให้ maintain/แก้ไข/เข้าใจ ได้ง่าย

# ข้อเสีย
ออกแบบยาก และใช้ effort ในการ implement สูงในครั้งแรก เพราะต้องทำ Messaging Architecture ที่ reliable

# ตัวอย่าง
ในโค้ดใช้ `rabbitmq` เป็น message broker และสร้าง thread เพิ่ม 2 threads thread แรกคือ `outbox` ([/outbox](/SSripilaipong/queueing-clean-demo/tree/main/outbox)) ซึ่งเป็นตัวที่คอยอ่าน events ของ Entity ที่ถูก update จากใน database เอามา publish ไปที่ message broker

thread ที่ 2 คือ `worker` ([/worker](/SSripilaipong/queueing-clean-demo/tree/main/worker)) เป็นตัวที่ subscribe event ต่าง ๆ จาก queue แล้วเอามา trigger ให้เกิด action บน entity อีกตัวได้

![architecture](https://user-images.githubusercontent.com/31329910/173883986-1f7ab7aa-28e8-48a3-b483-ff4f662d9a34.png)

อย่างเช่น Entity `Visit` ในไฟล์ [/domain/clinical_diagnose/internal/visit.go](/SSripilaipong/queueing-clean-demo/tree/main/domain/clinical_diagnose/internal/visit.go) ถือเป็น Aggregate ตัวหนึ่ง

ซึ่งใน method `SubmitAssessment()` จะมีการแนบ event ชื่อ `VisitAssessedEvent` ติดไปด้วย

![Visit SubmitAssessment](https://user-images.githubusercontent.com/31329910/173885367-25ff6b05-29bb-4972-9141-1f9c3c13e459.png)

แล้วเมื่อ Repository save Visit ที่มี event ติดอยู่ ลงใน Database แล้ว ตัว `outbox` ก็จะตรวจเจอ และทำการ publish event นั้นไปที่ message broker ต่อไป (ไฟล์ [/outbox/server.go](/SSripilaipong/queueing-clean-demo/tree/main/outbox/server.go))

![outbox serve](https://user-images.githubusercontent.com/31329910/173885740-b82b90a4-77f3-4594-90cd-e0d7dac9b7b0.png)

แล้ว `worker` ก็จะได้รับ event นั้น (แบบ async) `worker` ก็จะไป trigger usecase อื่น ขึ้นมาทำงาน เพื่อ update Aggregate อีกตัวต่อไป (ไฟล์ [/worker/router.go](/SSripilaipong/queueing-clean-demo/tree/main/worker/router.go))

![worker router](https://user-images.githubusercontent.com/31329910/173886282-a36543e3-e0a6-4627-94c9-9a593a6c52be.png)

