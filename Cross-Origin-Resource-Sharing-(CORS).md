Cross Origin Resource Sharing (CORS) กล่าวสั้นๆเลยก็คือเป็นสิ่งที่ทำให้ web page สามารถเข้าถึงweb page อีก web ซึ่งอยู่คนละ Domain กันได้
โดยจะแสดงตัวอย่างดังนี้

1.เปิด project user-service โดยสร้าง folder ชื่อ public โดยใน folder จะมีไฟล์ index.html และ hello.js ซึ่งแต่ละไฟล์จะมี code ดังนี้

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
2.ทำการเปิด service โดยใช้คำสั่ง `java -jar <ที่อยู่ของไฟล์ .jar>` ในที่นี่คือ `java -jar ./target/user-service.jar`
3.เปิด web application โดยใช้คำสั่ง `mvn spring-boot:run -Dserver.port=<port ที่ได้ตั้งไว้>` ในที่นี่ตั้งไว้ 9000 ดังนั้นคำสั่งคือ `mvn spring-boot:run -Dserver.port=9000`
4.เปิด browser แล้วพิมพ์ localhost:9000 จะเป็นดังภาพนี้
5.เปิด หน้าต่างโหมดผู้พัฒนา ในที่นี้ใช้ google chrome กด f12 จะพบว่ามีข้อความแจ้งเตือนดังภาพนี้

สาเหตุที่เกิดการแจ้งเตือนในลักษณะนี้เพราะว่าตัว web ไม่สามารถเข้าถึงตัว service ที่อยู่คนละ domain กันได้ ดังนั้นวิธีแก้ปัญหาจะอยู่ในข้อถัดไป
6.ไปยัง project user-service เปิดไฟล์ UserController.java แล้วเพิ่ม code `@CrossOrigin @Controller` ที่บรรทัดก่อนจะเข้า function class โดย code เหล่านี้จะสามารถทำให้เข้าถึง service ที่อยู่ต่าง domain ได้
7.จากนั้นลองเปิด service ใหม่อีกรอบและทำขั้นตอนที่ 4 อีกครั้ง จะเกิดผลดังภาพ

จากภาพพบว่าผลลัพธ์บนเว็บเปลี่ยนไปอย่างถูกต้อง และเมื่อลอง เปิด หน้าต่างโหมดผู้พัฒนา จะเป็นดังภาพ


