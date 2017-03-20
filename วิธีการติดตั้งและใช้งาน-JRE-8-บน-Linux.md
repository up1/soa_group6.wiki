ดาวน์โหลด JRE 8 จากเว็บ Oracle ด้วยคำสั่ง `wget --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u121-b13/e9e7ea248e2c4826b92b3f075a80e441/jre-8u121-linux-x64.tar.gz`

![](https://github.com/up1/soa_group6/blob/master/img_wiki/setup-jre8/setup-jre8-1.png)

เมื่อดาวน์โหลดเสร็จแล้ว ลองเช็คไฟล์ว่ามีอยู่หรือไม่

![](https://github.com/up1/soa_group6/blob/master/img_wiki/setup-jre8/setup-jre8-2.png)

สร้าง directory เพื่อแตกไฟล์ โดยใช้คำสั่ง `sudo mkdir /path/to/dir`

![](https://github.com/up1/soa_group6/blob/master/img_wiki/setup-jre8/setup-jre8-3.png)

ทำการแตกไฟล์ โดยใช้คำสั่ง `sudo tar -zxf file -C /path/to/dir`

![](https://github.com/up1/soa_group6/blob/master/img_wiki/setup-jre8/setup-jre8-4.png)

ทำการ set path เพื่อเรียกใช้ Java โดยใช้คำสั่ง `export PATH=$PATH:{jre_path}` แล้วทำการเช็ค path ดูว่าถูกต้องหรือไม่ ถ้ามี path ที่เราใส่เพิ่มขึ้นมา ถือว่าโอเคแล้ว พร้อมรันได้

![](https://github.com/up1/soa_group6/blob/master/img_wiki/setup-jre8/setup-jre8-5.png)

ลองเช็คดูว่า Java เป็นเวอร์ชันอะไร โดยใช้คำสั่ง `java -version`

![](https://github.com/up1/soa_group6/blob/master/img_wiki/setup-jre8/setup-jre8-6.png)

AND LET'S RUN!!