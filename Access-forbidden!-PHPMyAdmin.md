ลองเข้า Browser ไปที่ `http://[publicip]/phpmyadmin`ก็จะติดตามนี้ <br> 
![](https://github.com/up1/soa_group6/blob/master/img_wiki/google%20cloud/07.JPG)

ให้เข้าไปที่ SSH แบบครั้งที่แล้ว พิมพ์คำสั่งตามนี้ <br>
***
แก้ใขไฟล์<br>
`sudo nano /opt/lampp/etc/extra/httpd-xampp.conf`<br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/google%20cloud/08.JPG)<br>
เพิ่มคำสั่งว่า <br>
```
#
# New XAMPP security concept
#
<LocationMatch "^/(?i:(?:xampp|security|licenses|phpmyadmin|webalizer|server-status|server-info))">
    # Require local
    Require all granted
ErrorDocument 403 /error/XAMPP_FORBIDDEN.html.var
</LocationMatch>
```
ทำการsave แล้วrestart xampp <br>
`sudo /opt/lampp/lampp restart` <br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/google%20cloud/09.JPG)