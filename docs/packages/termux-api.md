# termux-api

ใช้ความสามารถของเครื่อง เช่น แจ้งเตือน คลิปบอร์ด และแบตเตอรี่

ต้องติดตั้งสองอย่าง

1. แพ็กเกจ `termux-api` ใน Termux
2. แอป Termux:API บนเครื่อง โดยติดตั้งจากแหล่งเดียวกับ Termux เช่น F-Droid

```bash
pkg install termux-api
```

ตัวอย่าง

```bash
termux-battery-status
termux-clipboard-get
termux-clipboard-set "ข้อความ"
termux-notification --title "Termux" --content "เสร็จแล้ว"
```

ถ้าคำสั่งใช้ไม่ได้ ให้เช็กว่าติดตั้งแอป Termux:API แล้ว และอนุญาตสิทธิ์ที่ระบบถาม
