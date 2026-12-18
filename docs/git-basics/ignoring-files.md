# ไม่ให้ Git ติดตามบางไฟล์

ไฟล์ที่ไม่ควรขึ้น GitHub เช่น รหัสผ่าน หรือไฟล์ที่สร้างตอนรัน ให้ใส่ชื่อไว้ใน `.gitignore`

```bash
nano .gitignore
```

ตัวอย่างเนื้อหา

```text
.env
*.log
```

แล้วบันทึก

```bash
git add .gitignore
git commit -m "เพิ่ม .gitignore"
```

ไฟล์ที่ถูก ignore จะไม่ถูก `git add .` เลือกไปด้วย
