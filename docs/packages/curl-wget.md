# curl และ wget

ดาวน์โหลดไฟล์จากอินเทอร์เน็ต

```bash
pkg install curl wget
```

`curl` แสดงผลบนหน้าจอ หรือบันทึกเป็นไฟล์

```bash
curl https://example.com
curl -L -o ชื่อไฟล์ https://example.com/file.txt
```

- `-L` ตามการเปลี่ยนที่อยู่ของลิงก์
- `-o` บันทึกเป็นชื่อไฟล์ที่กำหนด

`wget` บันทึกไฟล์เป็นค่าเริ่มต้น

```bash
wget https://example.com/file.txt
wget -O ชื่อไฟล์ https://example.com/file.txt
```

อย่ารันสคริปต์จากอินเทอร์เน็ตทันทีถ้ายังไม่ได้อ่านเนื้อหา
