# จัดการรีโพระยะไกล

สร้างรีโพว่างบน GitHub ก่อน ถ้าในเครื่องมี commit แล้ว อย่าเพิ่งใส่ README บน GitHub จะได้ไม่ชนกันตอน push

เชื่อมแล้วส่งขึ้นไป

```bash
git branch -M main
git remote add origin https://github.com/ชื่อบัญชี/ชื่อรีโพ.git
git push -u origin main
```

ครั้งต่อไป

```bash
git add .
git commit -m "อธิบายว่าแก้อะไร"
git push
```

ดึงโปรเจกต์จาก GitHub มาที่เครื่อง

```bash
git clone https://github.com/ชื่อบัญชี/ชื่อรีโพ.git
```

ดึงของใหม่จาก GitHub

```bash
git pull
```

GitHub ไม่รับรหัสผ่านบัญชีตอน push ให้ใช้ Personal Access Token แทน อย่าวาง token ในไฟล์ที่ commit หรือในแชท
