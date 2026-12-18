# Git แบบเจาะลึก

หน้านี้ต่อจากพื้นฐานในโฟลเดอร์นี้ เพิ่มการดูประวัติ การย้อนไฟล์ branch และสิ่งที่ไม่ควร commit

## สามที่ที่ไฟล์อยู่

1. โฟลเดอร์ทำงาน คือไฟล์ที่แก้ได้
2. staging คือรายการที่ `git add` เลือกไว้
3. ประวัติ คือจุดที่ `git commit` บันทึกแล้ว

```bash
git status
git diff              # แก้แล้ว แต่ยังไม่ add
git diff --staged     # add แล้ว แต่ยังไม่ commit
```

## ดูประวัติ

```bash
git log --oneline
git log --oneline --graph --all
git show
git show HEAD
```

## เอาไฟล์ออกจาก staging

```bash
git restore --staged ชื่อไฟล์
```

คำสั่งนี้ไม่ลบเนื้อหาที่แก้ในไฟล์ แค่เอาออกจากรายการที่จะ commit

## ทิ้งการแก้ที่ยังไม่ commit

```bash
git restore ชื่อไฟล์
```

การแก้ที่ยังไม่บันทึกจะหาย ใช้เมื่อแน่ใจว่าไม่ต้องการแล้ว

## branch

branch คือสายการแก้ไขที่แยกจากกัน

```bash
git branch
git switch -c ชื่อสาขา
git switch main
```

รวมสาขากลับเข้า `main`

```bash
git switch main
git merge ชื่อสาขา
```

ถ้าไฟล์เดียวกันถูกแก้คนละแบบ Git จะบอกว่า conflict ให้เปิดไฟล์ เลือกเนื้อหาที่ต้องการ ลบเครื่องหมาย `<<<<<<<` `=======` `>>>>>>>` แล้ว

```bash
git add ชื่อไฟล์
git commit
```

## ดูว่าเชื่อม remote ไว้หรือยัง

```bash
git remote -v
```

เปลี่ยนที่อยู่ remote

```bash
git remote set-url origin https://github.com/ชื่อบัญชี/ชื่อรีโพ.git
```

## ไม่ใส่ความลับลง Git

อย่า commit ไฟล์ที่มี token, รหัสผ่าน, หรือ API key ใส่ชื่อไฟล์นั้นใน `.gitignore` ก่อน `git add`

ถ้าเผลอ commit ความลับไปแล้ว การลบใน commit ใหม่ไม่ได้ลบออกจากประวัติเก่า ต้องเปลี่ยนความลับนั้นใหม่

## แบบฝึก

1. แก้ไฟล์ แล้วเทียบ `git diff` กับ `git diff --staged`
2. สร้าง branch ใหม่ แก้ไฟล์ commit แล้วกลับ `main`
3. merge กลับเข้า `main`
4. สร้าง `.gitignore` แล้วเช็กว่า `git status` ไม่แสดงไฟล์ที่ ignore
