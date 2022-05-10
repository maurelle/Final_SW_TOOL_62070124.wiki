# User Flow

<div align='center'><img src='https://sv1.picz.in.th/images/2022/05/10/HTeTrP.png' width='60%'></img></div><br>

1. ผู้ใช้งานต้องเข้ามาลงทะเบียนจองวัคซีนเข็ม 4 จะมาอยู่ที่หน้า  `Home Page`
2. ผู้ใช้งานเข้ามายังหน้า  `Log in OTP Page` ต้องทำการ  log in โดย OTP (หมายเลขโทรศัพท์)  เพื่อเข้าใช้งาน
3. จากนั้นผู้ใช้งานกดเข้าไปยังหน้า  `Register Vaccination appointment Page`  เพื่อทำการกรอกข้อมูลผู้ลงทะเบียนรับวัคซีน  ข้อมูลการติดต่อ  เลือกสถานที่ และเข็มที่ต้องการฉีด วัน-เวลารับวัคซีน

# UI Flow
## Home Page
* เมื่่อผู้ใช้เข้ามายังหน้า  `Home Page`  จะพบกับข้อความประชาสัมพันธ์ของ True  ในการเปิดรับการฉีดวัคซีนโควิท-19
* และมี  button `ลงทะเบียนจองคิว - Register`  เพื่อกดไปยังหน้าที่ต้องการจองคิวฉีดวัคซีน
  
## Log in OTP Page
* เมื่่อผู้ใช้เข้ามายังหน้า  `Log in OTP Page`  ต้องกรอกหมายเลขโทรศัพท์ของเครือข่าย True  และกด button `รับรหัส OTP ทาง SMS` เพื่อรับรหัส  OTP  ทาง  SMS เพื่อยืนยันในการเข้าสู่ระบบ 
* ทำการกรอกรหัส  OTP  ที่ส่งทาง  SMS  แล้วกด button  `เข้าสู่ระบบ`  เพื่อเข้าสู่ระบบ
* จะมีข้อมูลรายละเอียดแสดงคำถามที่พบบ่อย

## Register Vaccination appointment Page
* จะมีฟอร์มในการกรอกข้อมูลผู้ลงทะเบียนรับวัคซีน,  ข้อมูลการติดต่อ,  เลือกสถานที่ และเข็มที่ต้องการฉีด, วัน-เวลารับวัคซีน  และกด button `ทำรายการ`  เพื่อทำการจองวัคซีนเข็มที่ 4

# Project  Management  Tool
> Project  Management  Tool  ที่เลือก  คือ  `ASANA`
> วางแผนและการแตก task [Asana](https://app.asana.com/0/1201703511318745/board)


# Acceptance Test
> [**https://docs.google.com/spreadsheets/d/1DrzDDl_gk4Mh4RM-w8MI612OaUO3hKdxE0LmQdMj6oE/edit#gid=0**](https://docs.google.com/spreadsheets/d/1DrzDDl_gk4Mh4RM-w8MI612OaUO3hKdxE0LmQdMj6oE/edit#gid=0)

# Database
> Database  ที่เลือกใช้ MondoDB เป็น Database ซึ่งมีภาพรวม Database Collection ดังนี้
* vaccine  คือ Collection สำหรับเก็บข้อมูลชนิควัคซีน
* users  คือ Collection สำหรับเก็บข้อมูลผู้ใช้งาน

# Deploy
> ทำการ Deploy  โดยใช้ `Heroku`

