# sqlite

ใช้ฐานข้อมูลไฟล์เดียว คำสั่งคือ `sqlite3`

```bash
pkg install sqlite
sqlite3 notes.db
```

ในหน้า sqlite

```sql
CREATE TABLE notes (id INTEGER PRIMARY KEY, text TEXT);
INSERT INTO notes (text) VALUES ('ซื้อของ');
SELECT * FROM notes;
.quit
```

คำสั่งที่ขึ้นต้นด้วยจุด เช่น `.quit` เป็นคำสั่งของโปรแกรม sqlite3 ไม่ใช่คำสั่ง SQL
