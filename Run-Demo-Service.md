Download ตัว Demo Service ได้ [ที่นี่](https://github.com/up1/demo-service.git)

![](https://github.com/up1/soa_group6/blob/master/img_wiki/rundemoservice1.png)

แตกไฟล์ จะได้ตามรูป

![](https://github.com/up1/soa_group6/blob/master/img_wiki/rundemoservice2.png)

เปิด command line แล้วเปลี่ยน Directory ไปที่ Folder ตัว demo service จากนั้นเปลี่ยน Directory folder user-service

![](https://github.com/up1/soa_group6/blob/master/img_wiki/rundemoservice3.png)

ทำการ build package โดยใช้ คำสั่ง mvn clean package (หาก build package ครั้งแรก จะทำการ Download สิ่งที่จำเป็นทั้งหมดจาก Server อาจใช้เวลาซักครู่)

![](https://github.com/up1/soa_group6/blob/master/img_wiki/rundemoservice4.png)

Run ตัว demo service โดยจะ Run ไฟล์ .jar ที่อยู่ใน Folder target ซึ่งเกิดจากการ Build Package ในขั้นตอนที่แล้ว โดยพิมพ์คำสั่ง java -jar target/user-service.jar

![](https://github.com/up1/soa_group6/blob/master/img_wiki/rundemoservice5.png)

จากนั้น Service จะเริ่มทำงาน โดยสามารถทดสอบ Service ได้โดยการเข้าไปที่ http://localhost:9001/user แล้วจะได้ผลลัพธ์ตามรูป

![](https://github.com/up1/soa_group6/blob/master/img_wiki/rundemoservice6.png)

***
[กลับหน้าหลัก](Home)

