# วิธีการรัน Service ผ่าน Intelij มี 2 แบบ ดังนี้

*ต้องมีการสร้าง Database ไว้ก่อน ในที่นี้ใช้ชื่อ demo และตั้งค่า sql Connection ใหม่ตามที่อยู่ของ Database ที่เราสร้าง*

### แบบที่ 1 พิมพ์คำสั่ง command line เอง
1. Download หรือ clone project มาก่อน
2. เปิด project ด้วย Intelij
3. พิมพ์ คำสั่ง `mvn clean package` ใน command line ของ Intelij
4. เปิด service ด้วยการพิมพ์คำสั่ง `java -jar ./target/user-service.jar`
5. ทดลองเข้า service ด้วยการเข้า browser แล้วไปที่ http://localhost:9001/user

### แบบที่ 2 ตั้งค่า การรัน Service เอาไว้
1. Download หรือ clone project มาก่อน
2. เปิด project ด้วย Intelij
3. ไปที่ปุ่มที่มี Select Run / Debug Configuration แล้ว กดเลือก Edit Configuration <br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/runassignment2_1.png)
4. กดไปที่เครื่องหมาย + แล้วเลือก JAR Application <br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/runassignment2_2.png)
5. ตั้งค่า Directory ของ Path to JAR(ที่อยู่ของไฟล์ jar เมื่อสั่ง clean install) และ Working Directory (ที่อยู่ของไฟล์ project)
![](https://github.com/up1/soa_group6/blob/master/img_wiki/runassignment2_3.png)
6. ตั้งค่า การรันคำสั่ง build ของ Apache Maven โดยกด + จากนั้น พิมพ์คำสั่ง `clean install` แล้วกด OK
![](https://github.com/up1/soa_group6/blob/master/img_wiki/runassignment2_4.png) <br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/runassignment2_5.png) <br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/runassignment2_6.png)
7. กดปุ่ม run เพื่อทำการ build และ เปิด service <br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/runassignment2_7.png)
8. ทดลองเข้า service ด้วยการเข้า browser แล้วไปที่ `http://localhost:9001/user`

***

[กลับหน้าหลัก] (Home)