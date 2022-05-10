# User Flow

![pic1](https://github.com/Cheesykung/final_sdtp/blob/master/pic1.jpg)

## กลุ่มผู้ใช้
เป็นผู้ใช้งานทั่วไป ที่สามารถเข้าถึงเว็บไซต์ได้

## หน้ารายละเอียด
เป็นหน้าแสดงรายละเียดในการเข้าสมัครลงทะเบียน รวมทั้งเรื่องคุณสมบัติของผู้สมัคร

## หน้าลงทะเบียน
เป็นหน้าที่ใช้สำหรับลงทะเบียนเข้ารับวัคซีน โดยใช้เบอร์โทรศัพท์ของผู้สมัคร

![pic2](https://github.com/Cheesykung/final_sdtp/blob/master/pic2.jpg)

# frontend
ในการพัฒนาฝั่งหน้าบ้านจะถูกพัฒนาโดยใช้

## Vue.js
แบ่งออกเป็น 2 หน้าคือหน้า detailScreen และ registorScreen

![pic3](https://github.com/Cheesykung/final_sdtp/blob/master/pic3.jpg)

# backend
ใช้ express.js ในการพัฒนา REST API โดยมี API 1 ตัว นั่นคือ
## API ใช้สำหรับการลงทะเบียน
ใช้สำหรับติดต่อกับฐานข้อมูลโดยสั่งให้เก็บข้อมูลเบอร์โทรศัพท์ลงในฐานข้อมูล

`endpoint: "/registor/:number"`
รับ parameters ตัวแปร `number` ผ่านทาง URL โดยจะเป็นตัวเลขเบอร์โทรศัทพ์ของผู้สมัคร

# การแตกงาน
Trello: [[สามารถกดดูการแตกงานได้ที่นี่](https://trello.com/b/H9fDHdwZ/final-sdtp)]

# Acceptance Testing
| Case No | Case Name | Input | Expected Result | Test Result |
| :-----------: | :-----------: | :-----------: | :-----------: | :-----------: |
| 1 | ใส่เบอร์โทรศัพท์ปกติ | { phone: "0834256451" } | { "200": "Data Create" }  | PASS |
| 2 | ใส่เบอร์โทรศัพท์ผิดปกติ 1 | { phone: "xxxxxxxxxx" } | { "400": "Invalid Parameter" }  | FAIL |
| 3 | ใส่เบอร์โทรศัพท์ผิดปกติ 2 | { phone: "xxx" } | { "400": "Invalid Parameter" }  | FAIL |
| 4 | ใส่เบอร์โทรศัพท์ผิดปกติ 3 | { phone: "" } | { "404": "Can not Get" }  | PASS |
| 5 | ใส่เบอร์โทรศัพท์ผิดปกติ 4 | { phone: "@'a123xzc" } | { "400": "Invalid Parameter" }  | FAIL |


