1. Download ตัว Demo Service ได้ [ที่นี่](https://github.com/up1/demo-service.git) 
2. แตกไฟล์ จะได้ตามรูป
3. เปิด command line แล้วเปลี่ยน Directory ไปที่ Folder ตัว demo service โดยเข้าไปใน folder user-service
4. ทำการ build package โดยใช้ คำสั่ง mvn clean package
หาก build package ครั้งแรก จะทำการ Download Library ทั้งหมดจาก Server อาจใช้เวลาซักครู่
6. Run ตัว demo service โดยจะ Run ไฟล์ .jar ที่อยู่ใน Folder target ซึ่งเกิดจากการ Build Package ในขั้นตอนที่แล้ว โดยพิมพ์คำสั่ง java -jar target/user-service.jar
7. จากนั้น Service ก็จะเริ่มทำงาน โดยสามารถทดสอบ Service ได้โดยการเข้าไปที่ http://localhost:9001/user แล้วจะได้ผลลัพธ์ตามรูป


