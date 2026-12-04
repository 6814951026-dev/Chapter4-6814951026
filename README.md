### 2. วิธีเขียน README.md และการแนบภาพหน้าจอ

ในไฟล์ `README.md` ควรมีเนื้อหาที่กระชับและแสดงภาพผลลัพธ์การทำงานอย่างชัดเจน ตัวอย่างการเขียนโค้ด Markdown:

```markdown
# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- นายสุเชษฐ์ มูลโชติ 681491026 

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   docker-compose up -d
   ```

<img width="1919" height="1079" alt="Screenshot 2026-12-04 114541" src="https://github.com/user-attachments/assets/6c3e4c28-e53f-4de1-b3ba-697ece9c10ab" />

<img width="1919" height="1079" alt="Screenshot 2026-12-04 114555" src="https://github.com/user-attachments/assets/1a906733-8e46-4ce3-87ae-c676380fe543" />

## ผลการทดสอบการทำงาน
### ภาพแสดงสถานะระบบตอนปกติ (Online)
<img width="1919" height="1036" alt="Screenshot 2026-12-04 113636" src="https://github.com/user-attachments/assets/2daf4fc4-e6a5-4c41-b47c-017faa3a3af0" />


### ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
<img width="1919" height="1042" alt="Screenshot 2026-12-04 113759" src="https://github.com/user-attachments/assets/b5580b50-f526-41d9-a5d6-81705e5b7ee4" />
