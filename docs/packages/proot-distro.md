# proot-distro

ลง Ubuntu หรือ Linux อื่นไว้ใน Termux โดยไม่ต้องรูทเครื่อง

```bash
pkg install proot-distro
proot-distro install ubuntu
proot-distro login ubuntu
```

ใน Ubuntu ใช้ `apt` แทน `pkg`

```bash
apt update && apt install -y curl ca-certificates
```

ออกจาก Ubuntu กลับ Termux

```bash
exit
```

ไฟล์ใน Termux กับไฟล์ใน Ubuntu เป็นคนละที่ ถ้าหาไฟล์ไม่เจอ ให้เช็กว่าตอนนี้อยู่ฝั่งไหนด้วย `pwd`
