# termux-101

คู่มือพื้นฐาน Termux สำหรับมือถือ Android

Termux คือแอปเทอร์มินัล Linux บน Android ใช้พิมพ์คำสั่งเพื่อจัดการไฟล์ ลงโปรแกรม เขียนโค้ด และรันสคริปต์ได้โดยไม่ต้องรูทเครื่อง

แนะนำให้ติดตั้งจาก F-Droid ไม่ใช่เวอร์ชันเก่าบน Play Store เพราะเวอร์ชัน Play Store ไม่ได้รับการอัปเดตแล้ว

วิธีใช้คู่มือนี้: พิมพ์คำสั่งทีละบรรทัด แล้วกด Enter ข้อความที่ขึ้นต้นด้วย `#` เป็นคำอธิบาย ไม่ต้องพิมพ์

---

## บทที่ 1 เริ่มต้นใช้งาน

เปิดแอป Termux แล้วลองคำสั่งนี้ก่อน

```bash
pwd          # ดูว่าตอนนี้อยู่โฟลเดอร์ไหน
ls           # ดูรายชื่อไฟล์และโฟลเดอร์
whoami       # ดูชื่อผู้ใช้
```

โฟลเดอร์หลักเรียกว่า home เขียนย่อว่า `~` ปกติจะอยู่ที่ `/data/data/com.termux/files/home`

อัปเดตแพ็กเกจครั้งแรกหลังติดตั้ง

```bash
pkg update && pkg upgrade
```

ถ้าระหว่างอัปเกรดถามเรื่องไฟล์ตั้งค่า ให้ตอบตามค่าเริ่มต้นได้ หรืออ่านข้อความก่อนตัดสินใจ

---

## บทที่ 2 เดินทางในโฟลเดอร์

```bash
cd ชื่อโฟลเดอร์    # เข้าไปในโฟลเดอร์
cd ..              # ย้อนกลับหนึ่งชั้น
cd ~               # กลับไปโฟลเดอร์หลัก
cd /               # ไปที่รากของระบบไฟล์
```

ดูรายละเอียดเพิ่ม

```bash
ls -l      # แสดงรายละเอียด เช่น สิทธิ์ ขนาด วันที่
ls -a      # แสดงไฟล์ที่ซ่อน ซึ่งขึ้นต้นด้วยจุด
ls -la     # ทั้งสองอย่างพร้อมกัน
```

---

## บทที่ 3 สร้าง ดู และจัดการไฟล์

```bash
mkdir ชื่อโฟลเดอร์          # สร้างโฟลเดอร์
mkdir -p a/b/c              # สร้างโฟลเดอร์ซ้อนกันทีเดียว
touch ชื่อไฟล์              # สร้างไฟล์เปล่า
cat ชื่อไฟล์                # แสดงเนื้อหาทั้งไฟล์
head ชื่อไฟล์               # ดูส่วนต้นของไฟล์
tail ชื่อไฟล์               # ดูส่วนท้ายของไฟล์
cp ต้นทาง ปลายทาง           # คัดลอกไฟล์
cp -r โฟลเดอร์ต้นทาง ปลายทาง # คัดลอกทั้งโฟลเดอร์
mv ต้นทาง ปลายทาง           # ย้าย หรือเปลี่ยนชื่อ
rm ชื่อไฟล์                 # ลบไฟล์ กู้คืนไม่ได้
rm -r ชื่อโฟลเดอร์          # ลบทั้งโฟลเดอร์ กู้คืนไม่ได้
```

ก่อนใช้ `rm` ให้เช็กด้วย `pwd` และ `ls` ว่าอยู่ถูกที่และกำลังจะลบไฟล์ที่ตั้งใจ

ลองทำตามนี้

```bash
mkdir ~/practice
cd ~/practice
touch hello.txt
ls
pwd
```

---

## บทที่ 4 แก้ไขไฟล์ด้วย nano

```bash
nano hello.txt
```

- พิมพ์ข้อความได้ตามปกติ
- บันทึก: กด `Ctrl` แล้ว `O` จากนั้นกด Enter
- ออก: กด `Ctrl` แล้ว `X`
- ค้นหาในไฟล์: กด `Ctrl` แล้ว `W`

บนมือถือ แถบปุ่มเหนือคีย์บอร์ดของ Termux มีปุ่ม `CTRL` ใช้กดค้างแล้วแตะตัวอักษรได้

---

## บทที่ 5 ติดตั้งโปรแกรม

Termux ใช้ `pkg` ติดตั้งโปรแกรม

```bash
pkg update && pkg upgrade
pkg install python git nano curl wget
pkg uninstall ชื่อแพ็กเกจ
pkg list-installed
pkg search ชื่อ
```

โปรแกรมที่ใช้บ่อย

| แพ็กเกจ | ใช้ทำอะไร |
| --- | --- |
| `python` | รันและเขียน Python |
| `git` | จัดการโค้ดและดึงโปรเจกต์จาก GitHub |
| `nano` | แก้ไขไฟล์ในเทอร์มินัล |
| `curl` และ `wget` | ดาวน์โหลดไฟล์จากอินเทอร์เน็ต |
| `openssh` | เชื่อมต่อเครื่องอื่นด้วย SSH |
| `proot-distro` | ลง Linux อื่น เช่น Ubuntu ภายใน Termux |

ตรวจว่าติดตั้งแล้ว

```bash
python --version
git --version
```

---

## บทที่ 6 เข้าถึงไฟล์ในมือถือ

โดยค่าเริ่มต้น Termux เห็นเฉพาะโฟลเดอร์ของตัวเอง ถ้าต้องการเปิดไฟล์ในที่เก็บของเครื่อง ให้ขอสิทธิ์ก่อน

```bash
termux-setup-storage
```

อนุญาตเมื่อระบบถาม จากนั้นจะมีโฟลเดอร์ `~/storage`

```bash
ls ~/storage
ls ~/storage/shared          # ที่เก็บไฟล์หลักของเครื่อง
ls ~/storage/downloads       # โฟลเดอร์ดาวน์โหลด
```

คัดลอกไฟล์จาก Termux ไปยังดาวน์โหลด

```bash
cp ~/practice/hello.txt ~/storage/downloads/
```

คัดลอกไฟล์จากดาวน์โหลดเข้ามาใน Termux

```bash
cp ~/storage/downloads/hello.txt ~/practice/
```

---

## บทที่ 7 รัน Python

```bash
pkg install python
cd ~/practice
nano hello.py
```

ใส่เนื้อหานี้ แล้วบันทึกและออกจาก nano

```python
print("สวัสดีจาก Termux")
```

รันไฟล์

```bash
python hello.py
```

เปิดโหมดพิมพ์คำสั่ง Python ทีละบรรทัด

```bash
python
```

ออกจากโหมดนี้ด้วย `exit()` หรือกด `Ctrl` แล้ว `D`

---

## บทที่ 8 Git เบื้องต้น

ตั้งชื่อและอีเมลครั้งแรกครั้งเดียว

```bash
git config --global user.name "ชื่อของคุณ"
git config --global user.email "อีเมลของคุณ"
```

เริ่มโปรเจกต์ใหม่

```bash
cd ~/practice
git init
git add .
git commit -m "เริ่มโปรเจกต์"
git status
```

ดึงโปรเจกต์จาก GitHub

```bash
git clone https://github.com/ชื่อบัญชี/ชื่อรีโป.git
```

ส่งขึ้น GitHub

```bash
git remote add origin https://github.com/ชื่อบัญชี/ชื่อรีโป.git
git push -u origin main
```

GitHub ไม่รับรหัสผ่านบัญชีตอน push แล้ว ให้ใช้ Personal Access Token แทน และอย่าวาง token ไว้ในไฟล์ที่แชร์หรือในแชท

---

## บทที่ 9 Ubuntu ผ่าน proot-distro

ถ้าต้องการสภาพแวดล้อมแบบ Ubuntu จริง เช่น ใช้ `apt` หรือรันโปรแกรมที่ต้องการ glibc

```bash
pkg install proot-distro
proot-distro install ubuntu
proot-distro login ubuntu
```

เมื่อเข้าแล้ว พรอมต์จะเปลี่ยน และโดยทั่วไปจะเป็นผู้ใช้ `root` ของ Ubuntu ใน proot

```bash
apt update && apt install -y curl ca-certificates
```

ออกจาก Ubuntu กลับ Termux

```bash
exit
```

ไฟล์ใน Termux กับไฟล์ใน Ubuntu เป็นคนละที่กัน ถ้าหาไฟล์ไม่เจอ ให้เช็กว่าตอนนี้อยู่ใน Termux หรืออยู่ใน Ubuntu ด้วย `pwd`

---

## บทที่ 10 Grok Build CLI ใน Ubuntu

ตัว CLI ชื่อ `grok` ติดตั้งใน Ubuntu ที่ลงผ่าน proot ได้ เพราะรองรับ Linux arm64

```bash
proot-distro login ubuntu
apt update && apt install -y curl ca-certificates
curl -fsSL https://x.ai/cli/install.sh | bash
source ~/.bashrc
```

ล็อกอิน เมื่อเปิดเบราว์เซอร์อัตโนมัติไม่ได้

```bash
grok login --device-auth
```

หรือใช้ API key

```bash
export XAI_API_KEY="xai-..."
```

อย่าส่ง API key ให้คนอื่น และอย่าบันทึกลงไฟล์ที่จะอัปโหลดขึ้น GitHub

เริ่มใช้งาน

```bash
cd ~/projects/myproject
grok
```

สั่งทีเดียวจบ โดยไม่เปิดหน้าโต้ตอบ

```bash
grok -p "อธิบายโครงสร้างไฟล์ในโปรเจกต์นี้แบบสั้นๆ"
```

ถ้าคำสั่ง `grok` หาไม่เจอ ให้ออกจาก Ubuntu แล้วเข้าใหม่ หรือรัน `source ~/.bashrc`

---

## บทที่ 11 คำสั่งที่ใช้บ่อยอื่นๆ

```bash
clear          # ล้างหน้าจอ
history        # ดูคำสั่งที่เคยพิมพ์
echo ข้อความ   # แสดงข้อความ
which python   # ดูว่าคำสั่งนี้อยู่ที่ไฟล์ไหน
man ชื่อคำสั่ง # เปิดคู่มือของคำสั่ง ถ้าติดตั้ง man แล้ว
exit           # ออกจากเชลล์ หรือออกจาก Ubuntu
```

ปุ่มลัด

- `Ctrl` แล้ว `C` หยุดคำสั่งที่กำลังรัน
- `Ctrl` แล้ว `L` ล้างหน้าจอ
- ปุ่มลูกศรขึ้น เรียกคำสั่งก่อนหน้า
- `Tab` เติมชื่อไฟล์หรือคำสั่งให้อัตโนมัติ

---

## บทที่ 12 ปัญหาที่พบบ่อย

**ขึ้นว่า command not found**
ยังไม่ได้ติดตั้งโปรแกรมนั้น หรือพิมพ์ชื่อผิด ลอง `pkg install ชื่อแพ็กเกจ` หรือเช็กการสะกด

**ขึ้นว่า Permission denied**
ไฟล์ไม่มีสิทธิ์รัน ถ้าเป็นสคริปต์ให้ลอง `chmod +x ชื่อไฟล์` แล้วรันด้วย `./ชื่อไฟล์`

**ขึ้นว่า No such file or directory**
ชื่อไฟล์ผิด หรืออยู่ผิดโฟลเดอร์ เช็กด้วย `pwd` และ `ls`

**อัปเดตแพ็กเกจไม่ได้**
เช็กอินเทอร์เน็ต แล้วรัน `pkg update` อีกครั้ง ถ้ายังไม่ได้ ลองเปลี่ยน mirror ด้วย `termux-change-repo`

**หาไฟล์ไม่เจอหลังเข้า Ubuntu**
ไฟล์อาจอยู่ในฝั่ง Termux ไม่ได้อยู่ใน Ubuntu ออกด้วย `exit` แล้วค้นใน Termux

---

## แบบฝึกหัด

ทำทีละข้อ

1. รัน `pwd` แล้ว `ls`
2. สร้างโฟลเดอร์ `~/practice` แล้วเข้าไปในนั้น
3. สร้างไฟล์ `hello.txt` ด้วย `touch`
4. เปิด `nano hello.txt` เขียนข้อความ แล้วบันทึก
5. แสดงเนื้อหาด้วย `cat hello.txt`
6. คัดลอกเป็น `hello-copy.txt` ด้วย `cp`
7. ติดตั้ง `python` แล้วสร้าง `hello.py` ที่พิมพ์ข้อความหนึ่งบรรทัด
8. รัน `python hello.py`

ถ้าทำครบแล้ว ถือว่าใช้คำสั่งพื้นฐานของ Termux ได้แล้ว
