ควรใช้ **DTOs** คั่นระหว่าง Usecase (หรือเรียกว่า Service) ทั้ง parameters ของ Usecase method (หรือเรียกว่า Domain Request) และ return value ของ Usecase method (หรือเรียกว่า Domain Response)

**ในส่วนของ Domain ไม่ควรมีโค้ด library ของ REST API หรืออะไรมาปนทั้งนั้น**

# ข้อดี
ทำให้เราสามารถเปลี่ยน model/algorithm/data structure ข้างในส่วนของ Domain ได้ โดยที่ไม่กระทบกับ REST API

หรือกลับกันคือเราสามารถแก้ request/response/headers ใด ๆ ของ REST API ได้โดยที่ไม่กระทบกับโค้ดของ Domain

# ข้อเสีย

หมายความว่าเราต้องทำตัวที่ใช้แปลงข้อมูลไปกลับระหว่าง request/response กับตัว model ของเราเพิ่มเติม เวลาเราแก้ model/data structure ใน domain เราก็ต้องมาแก้ตัวแปลงนี้

หรือในกรณีที่เราเพิ่ม fields บางอย่างใน domain model พร้อม ๆ กับ REST API response เราก็ต้องเพิ่ม 2 ครั้ง

**ความเห็นส่วนตัว:** เพราะงั้นอาจจะเอาไว้ทำหลังจาก model ต่าง ๆ นิ่งแล้ว ประมาณหนึ่ง

# ตัวอย่าง
อันนี้คือ interface ของ Usecase ในโค้ดตัวอย่าง ที่ [/domain/usecase.go](/SSripilaipong/queueing-clean-demo/tree/main/domain/usecase.go) ทั้ง input และ output เป็น DTOs ทั้งหมด

![usecase interface](https://user-images.githubusercontent.com/31329910/173826727-c6fa6d4a-ce54-4c23-bc8e-92a1c5d75b92.png)

ทำให้ในส่วนของ Domain model ต้องมี method ที่ใช้แปลงไปเป็น Response เช่นใน [/domain/manage_doctor_queue/internal/doctor_queue.go](/SSripilaipong/queueing-clean-demo/tree/main/domain/manage_doctor_queue/internal/doctor_queue.go)

![DoctorQueue ToResponse](https://user-images.githubusercontent.com/31329910/173829943-48586adb-33ea-416e-8718-e683d1fc6ab3.png)

ส่วนใน REST API handler เราก็ต้องทำส่วนที่แปลงจาก HTTP Request ไปเป็น Domain Request เช่นใน [/rest/routes/create_visit/request.go](/SSripilaipong/queueing-clean-demo/tree/main/rest/routes/create_visit/request.go)

![create_visit MakeRequest](https://user-images.githubusercontent.com/31329910/173831144-054ffa91-e492-43c2-bd3f-90a3d289824e.png)