# Python บน Termux แบบเจาะลึก

## ติดตั้งและตรวจเวอร์ชัน

```bash
pkg install python
python --version
```

ใน Termux คำสั่งมักเป็น `python` ส่วนใน Ubuntu ที่เข้าผ่าน `proot-distro` มักเป็น `python3`

```bash
which python
```

## รันแบบพิมพ์ทีละบรรทัด

```bash
python
```

```python
print("สวัสดี")
2 + 3
```

ออกด้วย `exit()` หรือ `Ctrl+D`

## รันจากไฟล์

```bash
nano hello.py
```

```python
name = input("ชื่อ: ")
print("สวัสดี", name)
```

```bash
python hello.py
```

## พื้นฐานที่ใช้บ่อย

```python
age = 22                 # ตัวแปร
price = 15.5
ok = True

if age >= 18:
    print("ผู้ใหญ่")
else:
    print("ยังไม่ถึง 18")

for i in range(1, 6):
    print(i)

items = ["ชา", "กาแฟ"]
items.append("น้ำ")
for item in items:
    print(item)
```

ฟังก์ชัน

```python
def add(a, b):
    return a + b

print(add(2, 3))
```

## อ่านและเขียนไฟล์

```python
with open("note.txt", "w", encoding="utf-8") as f:
    f.write("บันทึกจาก Python\n")

with open("note.txt", "a", encoding="utf-8") as f:
    f.write("บรรทัดต่อท้าย\n")

with open("note.txt", "r", encoding="utf-8") as f:
    print(f.read())
```

- `"w"` เขียนใหม่ ทับของเดิม
- `"a"` ต่อท้าย
- `"r"` อ่าน

## รับค่าจากตอนรัน

```python
import sys

print("จำนวนค่า:", len(sys.argv) - 1)
print("ค่าทั้งหมด:", sys.argv[1:])
```

```bash
python args.py ชา กาแฟ
```

`sys.argv[0]` คือชื่อไฟล์ ค่าที่ผู้ใช้พิมพ์ต่อท้ายเริ่มที่ `sys.argv[1]`

## แพ็กเกจ

```bash
python -m pip install --upgrade pip
python -m pip install ชื่อแพ็กเกจ
python -m pip list
```

ติดตั้งเฉพาะแพ็กเกจที่ต้องการ และอย่าใส่รหัสหรือ API key ลงในไฟล์ที่จะ commit

## ข้อผิดพลาดที่พบบ่อย

- `SyntaxError` มักลืม `:` ท้าย `if`, `for`, หรือ `def` หรือวงเล็บไม่ครบ
- `IndentationError` ย่อหน้าไม่ตรง ใช้ช่องว่าง 4 ช่องให้เท่ากัน
- `NameError` ใช้ชื่อตัวแปรที่ยังไม่ได้สร้าง หรือพิมพ์ชื่อผิด
- `FileNotFoundError` ไม่มีไฟล์นั้น หรืออยู่ผิดโฟลเดอร์ เช็กด้วย `pwd` และ `ls`

## แบบฝึก

1. เขียนไฟล์ที่รับชื่อแล้วทักทาย
2. เขียนลูปพิมพ์เลข 1 ถึง 5
3. เขียนไฟล์ที่บันทึกข้อความลง `note.txt` แล้วอ่านกลับมาแสดง
4. รันไฟล์พร้อมค่าต่อท้าย แล้วพิมพ์ค่านั้นออกมา
