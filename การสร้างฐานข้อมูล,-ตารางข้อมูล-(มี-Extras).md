# วิธีนี้เป็นการสร้างฐานข้อมูล โดยใช้ *command line* <br>

1. เปิด MySQL Server หรือ เปิด command line แล้วเรียกใช้งาน mysql (แต่ต้อง set path ก่อน ตรงนี้ขอข้ามครับ)
2. ให้เข้าไปที่ Directory ของ MySQL
3. ทำการ Log in เข้า Database โดยพิมพ์คำสั่ง `mysql -u<username> -p<password>` เช่น `mysql -uroot -p123456` <br>
หากมี port ให้เติม -port<เลขport> เช่น `mysql -uroot -p123456 - port3307`
4. สร้าง Database โดยพิมพ์คำสั่ง `CREATE DATABASE <ชื่อ Database>;` เช่น `CREATE DATABASE demo;`
5. เลือกใช้ Database ที่เราต้องการ โดยพิมพ์คำสั่ง `USE <ชื่อ Database>;` เช่น `USE demo;`
6. โชว์ Database ที่มีอยู่ในเครื่อง โดยพิมพ์คำสั่ง `SHOW DATABASES;`

# วิธีการสร้างตารางข้อมูล โดยใช้ *command line*
1. เปิด MySQL Server หรือ เปิด command line แล้วเรียกใช้งาน mysql (แต่ต้อง set path ก่อน ตรงนี้ขอข้ามอีกเหมือนกันครับ)
2. ให้เข้าไปที่ Directory ของ MySQL
3. ทำการ Log in เข้า Database โดยพิมพ์คำสั่ง `mysql -u<username> -p<password>` เช่น `mysql -uroot -p123456` <br>
หากมี port ให้เติม -port<เลขport> เช่น `mysql -uroot -p123456 - port3307`
4. เลือกใช้ Database ที่เราต้องการ หากยังไม่ได้เลือกหรือมีการเตือนจากระบบว่ายังไม่ได้เลือก Database ที่จะใช้งาน โดยพิมพ์คำสั่ง `USE <ชื่อ Database>;` เช่น `USE demo;`
5. พิมพ์คำสั่ง 
```
CREATE TABLE <ชื่อ table>
(
    <ชื่อ column> <ชนิดตัวแปร>(ความยาวตัวแปร) <คุณสมบัติของ column>,
    ...
    ...
    PRIMARY KEY (ชื่อ column)
);
```
เช่น
```
CREATE TABLE USERS
(
    id int(11) NOT NULL AUTO_INCREMENT,
    firstname varchar(100) NOT NULL,
    lastname varchar(100) NOT NULL,
    PRIMARY KEY (id)
);
```

***
# Extras
เนื่องจาก ใน assignment นี้ จะมีไฟล์ชื่อ schema.sql ซึ่งระบบใน assignment นี้ จะมีการสร้าง table ใหม่ตลอดๆเวลา โดยหากพบว่าในเครื่องมี table ชื่อ USERS แล้วจะทำการลบ table นั้นออกไปแล้วสร้าง table USERS ใหม่อีกครั้ง โดยทุกครั้งในการสร้าง table ใหม่จะมีการใส่ข้อมูลใหม่ตลอด โดยใช้ `INSERT INTO <ชื่อ table> values(<ค่าที่จะเพิ่ม>);` โดยจะเห็นใน code ต่อไปนี้

schema.sql
```
DROP TABLE IF EXISTS USERS;

CREATE TABLE USERS
(
    id int(11) NOT NULL AUTO_INCREMENT,
    firstname varchar(100) NOT NULL,
    lastname varchar(100) NOT NULL,
    PRIMARY KEY (id)
);

INSERT INTO demo.users values(1,'Suchaj','Jongprasit');
INSERT INTO demo.users values(2,'f2','l2');
INSERT INTO demo.users values(3,'f3','l3');
INSERT INTO demo.users values(4,'f4','l4');
INSERT INTO demo.users values(5,'f5','l5');
INSERT INTO demo.users values(6,'f6','l6');
INSERT INTO demo.users values(7,'f7','l7');
INSERT INTO demo.users values(8,'f8','l8');
INSERT INTO demo.users values(9,'f9','l9');
INSERT INTO demo.users values(10,'f10','l10');
INSERT INTO demo.users values(11,'f11','l11');
INSERT INTO demo.users values(12,'f12','l12');
INSERT INTO demo.users values(13,'f13','l13');
INSERT INTO demo.users values(14,'f14','l14');
INSERT INTO demo.users values(15,'f15','l15');
INSERT INTO demo.users values(16,'f16','l16');
INSERT INTO demo.users values(17,'f17','l17');
```
***
เนื่องจาก assignment นี้ ทางกลุ่มได้มีการทำ service แสดงตารางแยกออกต่างหาก ซึ่งทำให้ในไฟล์ UserController.java ต้องมีการเพิ่ม
```
@CrossOrigin
@Controller
```
เพื่อให้สามารถติดต่อกับ ไฟล์ .js ได้
***
[กลับหน้าหลัก](Home)