# termux-103

คู่มือขั้นถัดจาก `termux-102`

ใช้เมื่อทำแบบฝึกหัดท้าย `termux-102` ได้แล้ว เล่มนี้สอนเขียนสคริปต์ที่ใช้ฟังก์ชัน รับค่าจากตอนสั่งรัน และจัดโปรเจกต์เล็กๆ ของตัวเอง

วิธีใช้: พิมพ์คำสั่งทีละบรรทัด แล้วกด Enter บรรทัดที่ขึ้นต้นด้วย `#` เป็นคำอธิบาย ไม่ต้องพิมพ์

เตรียมโฟลเดอร์

```bash
mkdir -p ~/practice
cd ~/practice
```

---

## บทที่ 1 ค่าที่ส่งตอนรันสคริปต์

สั่งรันพร้อมข้อความต่อท้ายได้

```bash
bash greet.sh สมชาย
```

ในไฟล์สคริปต์

- `$1` คือค่าแรก
- `$2` คือค่าที่สอง
- `$@` คือค่าทั้งหมด
- `$#` คือจำนวนค่าที่ส่งมา

สร้างไฟล์

```bash
nano args.sh
```

```bash
#!/data/data/com.termux/files/usr/bin/bash
echo "ค่าแรกคือ $1"
echo "จำนวนค่าที่ส่งมาคือ $#"
echo "ค่าทั้งหมดคือ $@"
```

```bash
bash args.sh แอปเปิล กล้วย
```

ถ้าไม่ได้ส่งค่า `$1` จะว่าง

---

## บทที่ 2 ฟังก์ชัน

ฟังก์ชันคือชุดคำสั่งที่ตั้งชื่อไว้ แล้วเรียกใช้ซ้ำได้

```bash
nano func.sh
```

```bash
#!/data/data/com.termux/files/usr/bin/bash

say_hello() {
  echo "สวัสดี $1"
}

say_hello "Termux"
say_hello "$1"
```

```bash
bash func.sh เพื่อน
```

`$1` ข้างในฟังก์ชันคือค่าที่ส่งให้ฟังก์ชัน ไม่ใช่ค่าที่ส่งให้สคริปต์ ถ้าเรียก `say_hello "$1"` จึงเป็นการส่งค่าของสคริปต์ต่อไปให้ฟังก์ชัน

---

## บทที่ 3 ผลการทำงานของคำสั่ง

ทุกคำสั่งจบแล้วมีรหัสผล

- `0` คือสำเร็จ
- ค่าอื่นคือไม่สำเร็จ

ดูรหัสของคำสั่งล่าสุด

```bash
ls
echo $?
ls ไม่มีไฟล์นี้
echo $?
```

ใช้ในเงื่อนไขได้

```bash
if ls hello.txt > /dev/null 2>&1; then
  echo "มีไฟล์ hello.txt"
else
  echo "ไม่มีไฟล์ hello.txt"
fi
```

`> /dev/null 2>&1` ซ่อนข้อความบนหน้าจอ เพื่อให้เห็นแค่ผลของ `if`

จบสคริปต์ด้วยรหัสเอง

```bash
exit 0
exit 1
```

---

## บทที่ 4 ตรวจว่าไฟล์มีอยู่หรือไม่

```bash
if [ -f hello.txt ]; then
  echo "มีไฟล์นี้"
fi

if [ -d ~/practice ]; then
  echo "มีโฟลเดอร์นี้"
fi

if [ ! -f note.txt ]; then
  echo "ยังไม่มี note.txt"
fi
```

- `-f` ตรวจว่าเป็นไฟล์
- `-d` ตรวจว่าเป็นโฟลเดอร์
- `!` กลับความหมาย เป็นการตรวจว่าไม่มี

---

## บทที่ 5 เมนูด้วย case

`case` ใช้เลือกทางตามค่าที่รับมา เหมาะกับเมนูตัวเลข

```bash
nano menu.sh
```

```bash
#!/data/data/com.termux/files/usr/bin/bash

echo "1) ดูไฟล์"
echo "2) ดูโฟลเดอร์ปัจจุบัน"
echo "3) ออก"
read choice

case "$choice" in
  1) ls ;;
  2) pwd ;;
  3) echo "ออกแล้ว" ;;
  *) echo "ไม่มีตัวเลือกนี้" ;;
esac
```

```bash
bash menu.sh
```

`*)` คือกรณีที่ไม่ตรงกับข้ออื่น

---

## บทที่ 6 จัดโปรเจกต์เล็กๆ

แยกไฟล์ตามหน้าที่ จะหาง่ายขึ้น

```bash
mkdir -p ~/projects/notes
cd ~/projects/notes
mkdir bin data
touch README.md
```

โครงสร้างที่ได้

```text
notes/
  README.md
  bin/
  data/
```

- `bin/` เก็บสคริปต์
- `data/` เก็บไฟล์ข้อมูล
- `README.md` อธิบายว่าโปรเจกต์ทำอะไร

สร้างสคริปต์จดโน้ต

```bash
nano bin/note.sh
```

```bash
#!/data/data/com.termux/files/usr/bin/bash

DATA="$HOME/projects/notes/data/notes.txt"
mkdir -p "$(dirname "$DATA")"
touch "$DATA"

add_note() {
  if [ -z "$1" ]; then
    echo "ใส่ข้อความโน้ตก่อน เช่น bash bin/note.sh add ซื้อของ"
    exit 1
  fi
  echo "$(date '+%Y-%m-%d %H:%M') $*" >> "$DATA"
  echo "บันทึกแล้ว"
}

list_notes() {
  if [ ! -s "$DATA" ]; then
    echo "ยังไม่มีโน้ต"
    exit 0
  fi
  cat "$DATA"
}

case "$1" in
  add)
    shift
    add_note "$@"
    ;;
  list)
    list_notes
    ;;
  *)
    echo "ใช้แบบนี้"
    echo "  bash bin/note.sh add ข้อความ"
    echo "  bash bin/note.sh list"
    ;;
esac
```

- `shift` เลื่อนค่าทิ้งตัวแรก เหลือข้อความโน้ตใน `$@`
- `-s` ตรวจว่าไฟล์มีข้อมูล ไม่ว่าง
- `$*` รวมข้อความที่เหลือเป็นโน้ตเดียว

รันจากโฟลเดอร์โปรเจกต์

```bash
cd ~/projects/notes
bash bin/note.sh add ซื้อของ
bash bin/note.sh add อ่าน termux-103
bash bin/note.sh list
```

เขียน README สั้นๆ

```bash
nano README.md
```

```markdown
# notes

จดโน้ตสั้นๆ จาก Termux

## วิธีใช้

bash bin/note.sh add ข้อความ
bash bin/note.sh list
```

---

## บทที่ 7 เก็บโปรเจกต์ด้วย Git

```bash
cd ~/projects/notes
git init
git add .
git commit -m "เริ่มโปรเจกต์โน้ต"
git status
```

ถ้ายังไม่ได้ตั้งชื่อ ให้ทำตามบท Git ใน `termux-101` ก่อน

อย่าใส่รหัสผ่านหรือ API key ลงในไฟล์ของโปรเจกต์

---

## แบบฝึกหัด

1. สร้าง `args.sh` แล้วรัน `bash args.sh แอปเปิล กล้วย`
2. สร้าง `func.sh` แล้วรัน `bash func.sh เพื่อน`
3. รัน `ls` แล้วดู `echo $?` จากนั้นลองกับไฟล์ที่ไม่มีอยู่
4. สร้าง `menu.sh` แล้วลองเลือก 1, 2, 3 และเลขที่ไม่มีในเมนู
5. สร้างโปรเจกต์ `~/projects/notes` แล้วเพิ่มโน้ต 2 รายการ จากนั้นดูรายการ
6. เขียน `README.md` และ commit ด้วย Git

เมื่อทำครบ ขั้นต่อไปคือให้สคริปต์วนเมนูซ้ำจนกว่าจะเลือกออก และสำรองไฟล์ข้อมูล
