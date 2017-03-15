# ***Google Cloud Platform***
### วันนี้จะมานำเสนอการใช้งาน Google Cloud Platform

สมัครให้เรียบร้อยก่อน [คลิ้ก](https://cloud.google.com/)

คลิ๊กไปที่ สร้าง
![](https://github.com/up1/soa_group6/blob/master/img_wiki/google%20cloud/01.JPG)

กำหนดชื่อให้เรียบร้อย <br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/google%20cloud/02.JPG)

ติ๊กอนุญาติ http แล้วกดสร้าง รอเวลาซักครู่นึง <br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/google%20cloud/02-5.JPG)

กดที่ SSH เพื่อต่อไปยัง VM ที่สร้างขึ้น<br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/google%20cloud/03.JPG)

ใส่คำสั่งตามนี้ <br>
โหลดตัวติดตั้งจาก เว็บ xampp <br>
`wget https://www.apachefriends.org/xampp-files/7.0.15/xampp-linux-x64-7.0.15-0-installer.run`<br>
ทำให้ Execute ได้ <br>
`sudo chmod +x xampp-linux-x64-7.0.15-0-installer.run`<br>
ทำการ Execute กด y,enterไปเรื่อยๆ <br>
`sudo ./xampp-linux-x64-7.0.15-0-installer.run`<br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/google%20cloud/04.JPG) <br>
สั่ง Start xampp <br>
`sudo /opt/lampp/lampp start`<br>
ลองเข้าด้วย public IP ที่ได้มา
![](https://github.com/up1/soa_group6/blob/master/img_wiki/google%20cloud/05.JPG) <br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/google%20cloud/06.JPG) <br>