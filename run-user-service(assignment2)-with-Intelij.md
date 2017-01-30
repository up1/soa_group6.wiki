# วิธีการรัน Service ผ่าน Intelij มี 2 แบบ ดังนี้

*ต้องมีการสร้าง Database ไว้ก่อน ในที่นี้ใช้ชื่อ demo และตั้งค่า sql Connection ใหม่ตามที่อยู่ของ Database ที่เราสร้าง*

### แบบที่ 1 พิมพ์คำสั่ง command line เอง
1. Download หรือ clone project มาก่อน
2. เปิด project ด้วย Intelij
3. พิมพ์ คำสั่ง `mvn clean package` ใน command line ของ Intelij
4. เปิด service ด้วยการพิมพ์คำสั่ง `java -jar ./target/user-service.jar`

### แบบที่ 2 ตั้งค่า การรัน Service เอาไว้
1. Download หรือ clone project มาก่อน
2. เปิด project ด้วย Intelij
3. ไปที่ปุ่มที่มี Select Run / Debug Configuration แล้ว กดเลือก Edit Configuration
4. กดไปที่เครื่องหมาย + แล้วเลือก JAR Application
5. ตั้งค่า Directory ของ Path to JAR(ที่อยู่ของไฟล์ jar เมื่อสั่ง clean install) และ Working Directory (ที่อยู่ของไฟล์ project)
6. ตั้งค่า การรันคำสั่ง build ของ Apache Maven โดยกด + จากนั้น พิมพ์คำสั่ง `clean install` แล้วกด OK