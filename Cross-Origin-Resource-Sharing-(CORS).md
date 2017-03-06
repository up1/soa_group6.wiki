Cross Origin Resource Sharing (CORS) คือเป็นสิ่งที่ทำให้ web page สามารถเข้าถึงข้อมูลซึ่งอยู่คนละ Domain กันได้
โดยจะแสดงตัวอย่างผลจากการใช้ CORS ดังนี้

1.เปิด project user-service (ถ้ายังไม่มีสามารถ Download ได้ [ที่นี่](https://github.com/up1/demo-service)) แล้วสร้าง folder ชื่อ public โดยใน folder จะมีไฟล์ index.html และ hello.js ซึ่งแต่ละไฟล์จะมี code ดังนี้ <br>

index.html
```
<!DOCTYPE html>
<html>
	<head>
	    <title>Hello CORS</title>
	    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js"></script>
	    <script src="hello.js"></script>
	</head>
<body>
	<div>
	    <p class="firstname">The firstname is </p>
	    <p class="lastname">The lastname is </p>
	</div>
</body>
</html>
```

hello.js
```
$(document).ready(function() {
    $.ajax({
        url: "http://localhost:9001/user?id=1"
    }).then(function(data, status, jqxhr) {
       $('.firstname').append(data.firstname);
       $('.lastname').append(data.lastname);
       console.log(jqxhr);
    });
});
```
2.ทำการเปิด service โดยใช้คำสั่ง `java -jar <ที่อยู่ของไฟล์ .jar>` ในที่นี่คือ `java -jar ./target/user-service.jar` <br><br>
3.เปิด web application โดยใช้คำสั่ง `mvn spring-boot:run -Dserver.port=<port ที่ได้ตั้งไว้>` ในที่นี่ตั้งไว้ 9000 ดังนั้นคำสั่งคือ `mvn spring-boot:run -Dserver.port=9000` <br><br>
4.เปิด browser แล้วพิมพ์ localhost:9000 จะพบว่ายังทำงานไม่ได้ จะเป็นดังภาพนี้ <br><br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/cors1.png)<br><br>
5.เปิด หน้าต่างโหมดผู้พัฒนา ในที่นี้ใช้ google chrome กด f12 จะพบว่ามีข้อความแจ้งเตือนดังภาพนี้ <br><br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/cors2.png)<br><br>
สาเหตุที่เกิดการแจ้งเตือนในลักษณะนี้เพราะว่าตัว web ไม่สามารถเข้าถึงตัว service ที่อยู่คนละ domain กันได้ ดังนั้นวิธีแก้ปัญหาจะอยู่ในข้อถัดไป<br><br>
6.ไปยัง project user-service เปิดไฟล์ UserController.java แล้วเพิ่ม code `@CrossOrigin(origins = "*")` ที่บรรทัดก่อนจะเข้า function 
class โดย code เหล่านี้จะสามารถทำให้เข้าถึง service ที่อยู่ต่าง domain ได้<br><br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/cors3.png)<br><br>
7.จากนั้นลอง restart service ใหม่อีกรอบแล้วพิมพ์ localhost:9000 อีกครั้ง<br><br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/cors4.png)<br><br>
จากภาพพบว่าเว็บทำงานได้ปกติและถูกต้อง และเมื่อลองเปิด หน้าต่างโหมดผู้พัฒนา จะมีผลลัพธ์เป็นดังภาพ<br><br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/cors5.png)<br><br>


***

[กลับหน้าหลัก](Home)
