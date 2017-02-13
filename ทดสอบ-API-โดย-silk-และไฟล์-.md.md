1.ติดตั้ง silk (ก่อนนะจ๊ะ) ถ้ายังไม่ได้ติดตั้งทำขั้นตอนนี้ก่อนนะจ๊ะ คลิก [ที่นี่] (https://github.com/up1/soa_group6/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3-set-go-path-%E0%B9%81%E0%B8%A5%E0%B8%B0%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%87-silk) <br>

2.เปิด API (ด้วยนะจ๊ะ) ถ้ายังไม่มี API สามารถ clone ได้จาก [ที่นี่](https://github.com/up1/soa_group1https://github.com/up1/soa_group6) จากนั้นทำการ Build Project และ Run API <br>
3.ใช้ไฟล์ .md ในการทดสอบ API ร่วมกับ silk ในที่นี้ใช้ไฟล์ชื่อ get_user_by_id.md (ใน repositories ได้มีการอัพไฟล์ testcase ทั้ง fail และ pass เรียบร้อย) โดยในไฟล์มี code ดังนี้

get_user_by_id.md
```
# Get user information by ID

This can be run with `silk -silk.url="http://localhost:9001/"`

## `GET user?page=1`

Perform a find user information with id `1`.

===

* `Status: 200`
* `Content-Type: "application/json;charset=UTF-8"`
    ```
{"id":3,"firstname":"f3","lastname":"l3"}
    ```
```
4.เปิด Command line อีกหน้าต่างและไป Directory ที่ติดตั้ง silk และไฟล์ .md พิมพ์คำสั่ง `silk -silk.url=http://localhost:9001/  get_user_by_id.md` เพื่อทดสอบ<br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/runapi1.png) <br>
5.หากผลการทดสอบสำเร็จ จะขึ้นดังภาพ <br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/runapi2.png) <br>


***

[กลับหน้าหลัก](Home)