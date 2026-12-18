# ขั้นตอนการทำงานของ Git

ลำดับที่ใช้บ่อย

```bash
mkdir -p ~/projects/git-basics
cd ~/projects/git-basics
git init
```

แก้ไฟล์ แล้วบันทึก

```bash
git status
git add .
git commit -m "อธิบายว่าแก้อะไร"
git log --oneline
```

- `git status` ดูว่าไฟล์ไหนเปลี่ยน
- `git add` เลือกไฟล์ที่จะบันทึก
- `git commit` บันทึกจุดนั้นลงประวัติ
- `git log --oneline` ดูรายการ commit แบบสั้น

`git init` สร้างโฟลเดอร์ซ่อน `.git` อย่าลบถ้ายังต้องการประวัติ
