1.ติดตั้ง silk (ก่อนนะจ๊ะ) ถ้ายังไม่ได้ติดตั้งทำขั้นตอนนี้ก่อนนะจ๊ะ คลิก [ที่นี่] (https://github.com/up1/soa_group6/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3-set-go-path-%E0%B9%81%E0%B8%A5%E0%B8%B0%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%87-silk) <br>

2.เปิด API (ด้วยนะจ๊ะ) ถ้ายังไม่มี API สามารถใช้ stubby4j ได้ โหลดได้ [ที่นี่](http://search.maven.org/remotecontent?filepath=io/github/azagniotov/stubby4j/5.0.0/stubby4j-5.0.0.jar) <br>
โดยไฟล์ stubby4j จะเป็นไฟล์ .jar จะต้องไฟล์ test.yaml และ response.json ในการ Run API ตัวนี้ด้วย โดยทั้ง 2 ไฟล์จะต้องอยู่ในโฟลเดอร์ของ ที่อยู่ที่ติดตั้ง silk โดยอยู่ในโฟลเดอร์ bin โดยแต่ละไฟล์จะมี code ดังนี้

test.yaml
```
-  request:
      method: GET
      url: /user/1

   response:
      status: 200
      headers:
         content-type: application/json;charset=utf-8
      file: response.json
```

response.json
```
{
	"id": 1, 
	"name": "somkiat1"
}
```

3.ใช้ไฟล์ .md ในการทดสอบ API ร่วมกับ silk ในที่นี้ใช้ไฟล์ชื่อ get_user_by_id.md โดยในไฟล์มี code ดังนี้

get_user_by_id.md
```
# Get user information by ID

This can be run with `silk -silk.url="http://localhost:8882"`

## `GET user/1`

Perform a find user information with id `1`.

===

* `Status: 200`
* `Content-Type: "application/json;charset=utf-8"`
    ```
{
	"id": 1, 
	"name": "somkiat1"
}
    ```
```
ทำการเปิด API โดยการเปิด Command line แล้ว ไปยัง Directory ของ silk,API และ ไฟล์ .md แล้วใช้คำสั่ง `java -jar "stubby4j-5.0.0.jar" -d test.yaml`<br>

![](https://github.com/up1/soa_group6/blob/master/img_wiki/runapi1.png)
![](https://github.com/up1/soa_group6/blob/master/img_wiki/runapi1.png)

4.เปิด Command line อีกหน้าต่างและไป Directory ที่ติดตั้ง silk,API และ ไฟล์ .md พิมพ์คำสั่ง `silk -silk.url="http://localhost:8882/"  get_user_by_id.md` เพื่อทดสอบ<br>
เลข 8882 เป็นเลขที่ set ไว้ตอนรัน Run API stubby4j-5.0.0.jar หากใช้ API อื่นๆเลข port จะเปลี่ยนตามที่ set ไว้ ใน API นั้นๆ <br>
![](https://github.com/up1/soa_group6/blob/master/img_wiki/runapi3.png)

5.หากผลการทดสอบสำเร็จ จะขึ้นดังภาพ
![](https://github.com/up1/soa_group6/blob/master/img_wiki/runapi4.png)


***

[กลับหน้าหลัก](Home)