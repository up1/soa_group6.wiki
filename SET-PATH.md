1. เปิด command line <br>
2. ไป Directory ของ Java หรือ Apache Maven <br>
3. พิมพ์ คำสั่ง <br>

* # สำหรับ Java <br>
`set JAVA_HOME=C:\Program Files\Java\jdk1.8.0_91` <br>
`set PATH=.;%JAVA_HOME%\bin;%PATH%`

* # สำหรับ Apache Maven <br>
`set MAVEN_HOME=C:\apache-maven-3.3.9`<br>
`set PATH=.;%MAVEN_HOME%\bin;%PATH%`

**ทั้งนี้เนื่องจากการ set path แบบนี้เป็นการ set บน temporary (ชั่วคราว) หากปิด command line แล้วการ set path ดังกล่าวจะหายไป ดังนั้นหากจะต้อ'การใช้คำสั่งของ Java หรือ Apache Maven อย่าพึ่งปิด command line จนกว่าจะปิด service**

***
หากยังไม่ได้ติดตั้ง Java คลิก [ที่นี่](วิธีติดตั้ง Java) <br>
หากยังไม่ได้ติดตั้ง Apache Maven คลิก [ที่นี่](วิธีติดตั้ง Apache Maven) <br>
เมื่อติดตั้งและ set path ของ Java และ Apache Maven แล้ว [ทดสอบ](Run Demo Service) ได้เลย

***

[กลับหน้าหลัก](Home)