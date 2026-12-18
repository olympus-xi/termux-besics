# Git Basics

คู่มือ Git พื้นฐาน สำหรับใช้บน Termux

Git ใช้บันทึกประวัติการแก้ไขไฟล์ และส่งโปรเจกต์ขึ้น GitHub

พิมพ์คำสั่งทีละบรรทัด แล้วกด Enter บรรทัดที่ขึ้นต้นด้วย `#` เป็นคำอธิบาย ไม่ต้องพิมพ์

## 1. ติดตั้งและตั้งค่าครั้งแรก

```bash
pkg install git
git --version
```

ตั้งชื่อและอีเมลที่ใช้ตอน commit ครั้งเดียว

```bash
git config --global user.name "ชื่อของคุณ"
git config --global user.email "อีเมลของคุณ"
git config --global --list
```

## 2. เริ่มโปรเจกต์ใหม่

```bash
mkdir -p ~/projects/git-basics
cd ~/projects/git-basics
git init
git status
```

`git init` สร้างโฟลเดอร์ซ่อน `.git` ซึ่งเก็บประวัติของโปรเจกต์ อย่าลบโฟลเดอร์นี้ถ้ายังต้องการประวัติ

## 3. บันทึกการเปลี่ยนแปลง

```bash
echo "# Git Basics" > README.md
git status
git add README.md
git commit -m "เพิ่ม README"
git log --oneline
```

- `git status` ดูว่าไฟล์ไหนเปลี่ยน
- `git add` เลือกไฟล์ที่จะบันทึก
- `git commit` บันทึกจุดนั้นไว้ในประวัติ
- `git add .` เลือกทุกไฟล์ที่เปลี่ยนในโฟลเดอร์นี้

## 4. สร้างรีโพบน GitHub แล้ว push

สร้างรีโพว่างบน GitHub ก่อน อย่าเพิ่งใส่ README ถ้าในเครื่องมี commit แล้ว จะได้ไม่ชนกันตอน push

เชื่อมรีโพในเครื่องกับ GitHub แล้วส่งขึ้นไป

```bash
git branch -M main
git remote add origin https://github.com/ชื่อบัญชี/ชื่อรีโพ.git
git push -u origin main
```

ครั้งต่อไป ถ้าแก้ไฟล์แล้ว

```bash
git add .
git commit -m "อธิบายว่าแก้อะไร"
git push
```

GitHub ไม่รับรหัสผ่านบัญชีตอน push ให้ใช้ Personal Access Token แทน อย่าวาง token ในไฟล์ที่ commit หรือในแชท

## 5. ดึงโปรเจกต์จาก GitHub

```bash
git clone https://github.com/ชื่อบัญชี/ชื่อรีโพ.git
cd ชื่อรีโพ
```

ดึงของใหม่จาก GitHub มาที่เครื่อง

```bash
git pull
```

## 6. ดูประวัติและความต่าง

```bash
git log --oneline
git diff
git diff --staged
```

- `git diff` ดูสิ่งที่แก้แล้วแต่ยังไม่ได้ `git add`
- `git diff --staged` ดูสิ่งที่ `git add` แล้วแต่ยังไม่ได้ commit

## 7. คำสั่งที่ใช้บ่อย

| คำสั่ง | ความหมาย |
| --- | --- |
| `git init` | เริ่มเก็บประวัติในโฟลเดอร์นี้ |
| `git status` | ดูสถานะไฟล์ |
| `git add .` | เลือกไฟล์ที่จะบันทึก |
| `git commit -m "ข้อความ"` | บันทึกลงประวัติ |
| `git remote -v` | ดูที่อยู่รีโพบน GitHub |
| `git push` | ส่ง commit ขึ้น GitHub |
| `git pull` | ดึงของใหม่จาก GitHub |
| `git clone URL` | คัดลอกรีโพจาก GitHub มาที่เครื่อง |
| `git log --oneline` | ดูรายการ commit แบบสั้น |

## แบบฝึกหัด

1. ติดตั้ง git แล้วตั้งชื่อกับอีเมล
2. สร้างโฟลเดอร์ แล้วรัน `git init`
3. สร้าง `README.md` แล้ว `git add` และ `git commit`
4. สร้างรีโพว่างบน GitHub
5. เชื่อม `origin` แล้ว `git push -u origin main`
6. แก้ README อีกครั้ง แล้ว commit และ push รอบสอง
