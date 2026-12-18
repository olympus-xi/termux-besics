# GitHub CLI (`gh`) แบบเจาะลึก

`gh` ใช้สั่งงาน GitHub จากเทอร์มินัล เช่น ดูรีโพ สร้างรีโพ และดู pull request

อย่าสับสนกับ `git` เพราะ `git` จัดการประวัติในเครื่อง ส่วน `gh` คุยกับ GitHub

## ติดตั้ง

บน Termux

```bash
pkg install gh
gh --version
```

บน Ubuntu ใน `proot-distro` ใช้ `apt` ถ้ามีแพ็กเกจ หรือทำตามวิธีติดตั้งของ GitHub CLI

## เข้าสู่ระบบ

```bash
gh auth login
gh auth status
```

เลือก GitHub.com แล้วทำตามขั้นตอน บนมือถือมักใช้รหัสที่นำไปเปิดในเบราว์เซอร์

อย่าวาง token ในแชทหรือในไฟล์ที่ commit

ออกจากระบบ

```bash
gh auth logout
```

## ดูรีโพ

```bash
gh repo list
gh repo view ชื่อบัญชี/ชื่อรีโพ
gh repo view olympus-xi/termux-besics
```

เปิดหน้ารีโพในเบราว์เซอร์

```bash
gh repo view olympus-xi/termux-besics --web
```

## สร้างรีโพ

สร้างรีโพว่าง

```bash
gh repo create termux-besics --public
```

สร้างจากโฟลเดอร์ที่มี commit แล้ว และ push ขึ้นไป

```bash
gh repo create ชื่อรีโพ --public --source=. --remote=origin --push
```

ชื่อรีโพบน GitHub ใช้ช่องว่างไม่ได้ ถ้าต้องการชื่อแบบมีช่องว่าง ให้ใช้ขีดกลางแทน เช่น `termux-besics`

## clone

```bash
gh repo clone ชื่อบัญชี/ชื่อรีโพ
```

## pull request

ดูรายการ

```bash
gh pr list
gh pr view เลข
gh pr status
```

สร้าง pull request จาก branch ปัจจุบัน

```bash
gh pr create --title "ชื่อ" --body "รายละเอียด"
```

ต้อง push branch ขึ้น GitHub ก่อน และต้องมีสิทธิ์ในรีโพนั้น

## issue

```bash
gh issue list
gh issue view เลข
gh issue create --title "ชื่อ" --body "รายละเอียด"
```

## คำสั่งช่วยเหลือ

```bash
gh help
gh repo --help
gh pr --help
```

## แบบฝึก

1. `gh auth status` เพื่อดูว่าล็อกอินบัญชีไหน
2. `gh repo view olympus-xi/termux-besics`
3. `gh repo list` แล้วหารีโพ termux-besics
