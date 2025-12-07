# 🎬 Movie Rental System

ระบบจัดการเช่าภาพยนตร์ออนไลน์ พัฒนาด้วย PHP และ MySQL

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![PHP](https://img.shields.io/badge/PHP-7.4%2B-777BB4?logo=php)
![MySQL](https://img.shields.io/badge/MySQL-5.7%2B-4479A1?logo=mysql)

## 📋 สารบัญ

- [ภาพรวมโปรเจกต์](#ภาพรวมโปรเจกต์)
- [ฟีเจอร์](#ฟีเจอร์)
- [เทคโนโลยีที่ใช้](#เทคโนโลยีที่ใช้)
- [การติดตั้ง](#การติดตั้ง)
- [การใช้งาน](#การใช้งาน)
- [โครงสร้างโปรเจกต์](#โครงสร้างโปรเจกต์)
- [ภาพหน้าจอ](#ภาพหน้าจอ)
- [การพัฒนาต่อ](#การพัฒนาต่อ)
- [License](#license)

## 🎯 ภาพรวมโปรเจกต์

Movie Rental System เป็นเว็บแอปพลิเคชันสำหรับจัดการระบบเช่าภาพยนตร์ออนไลน์ ออกแบบมาเพื่อให้ลูกค้าสามารถเรียกดู เลือก และเช่าภาพยนตร์ได้อย่างสะดวกสบาย พร้อมระบบจัดการสำหรับผู้ดูแลระบบ

## ✨ ฟีเจอร์

### สำหรับลูกค้า
- 🎥 **เรียกดูภาพยนตร์** - ดูรายการภาพยนตร์พร้อมรายละเอียดและราคา
- 🛒 **ระบบตะกร้า** - เพิ่มหนังที่ต้องการเช่าลงตะกร้า
- 👤 **จัดการบัญชี** - สมัครสมาชิก เข้าสู่ระบบ และจัดการโปรไฟล์
- 📜 **ประวัติการเช่า** - ตรวจสอบประวัติการเช่าภาพยนตร์
- 💰 **ค่าปรับ** - ตรวจสอบและชำระค่าปรับการเช่าล่าช้า
- 🎞️ **ตัวอย่างภาพยนตร์** - ดูตัวอย่างหนังจาก YouTube
- 🎨 **Swiper Slider** - สไลด์โชว์โปสเตอร์หนังแบบสวยงาม

### สำหรับผู้ดูแลระบบ
- ➕ **เพิ่มภาพยนตร์** - เพิ่มภาพยนตร์ใหม่เข้าระบบ
- ✏️ **จัดการภาพยนตร์** - แก้ไขและลบข้อมูลภาพยนตร์
- 👥 **จัดการลูกค้า** - ดูรายการและรายละเอียดลูกค้า
- 📊 **จัดการการเช่า** - เริ่มและสิ้นสุดระยะเวลาการเช่า

## 🛠️ เทคโนโลยีที่ใช้

- **Frontend**
  - HTML5
  - CSS3
  - JavaScript
  - [Swiper.js](https://swiperjs.com/) - สำหรับสไลด์โชว์
  - [Font Awesome](https://fontawesome.com/) - สำหรับไอคอน

- **Backend**
  - PHP 7.4+
  - MySQL 5.7+

- **Server**
  - Apache (XAMPP แนะนำ)

## 📦 การติดตั้ง

### ความต้องการของระบบ

- PHP 7.4 หรือสูงกว่า
- MySQL 5.7 หรือสูงกว่า
- Apache Web Server
- XAMPP หรือ WAMP (แนะนำสำหรับ Windows)

### ขั้นตอนการติดตั้ง

1. **Clone โปรเจกต์**
   ```bash
   git clone https://github.com/yourusername/Project-Datebase-main.git
   cd Project-Datebase-main
   ```

2. **ตั้งค่า Web Server**
   - วางโฟลเดอร์โปรเจกต์ใน `htdocs` (XAMPP) หรือ `www` (WAMP)
   - หรือตั้งค่า Virtual Host ให้ชี้มาที่โฟลเดอร์โปรเจกต์

3. **สร้างฐานข้อมูล**
   - เปิด phpMyAdmin (`http://localhost/phpmyadmin`)
   - สร้างฐานข้อมูลชื่อ `movie_rental`
   - Import ไฟล์ SQL (หากมี) หรือสร้างตารางตามโครงสร้างด้านล่าง

4. **ตั้งค่าการเชื่อมต่อฐานข้อมูล**
   - แก้ไขไฟล์ `db.php` ตามการตั้งค่าของคุณ:
   ```php
   $servername = "localhost";
   $username = "root";
   $password = "";
   $dbname = "movie_rental";
   ```

5. **เริ่มใช้งาน**
   - เปิดเบราว์เซอร์และไปที่ `http://localhost/Project-Datebase-main`

### โครงสร้างฐานข้อมูล

<details>
<summary>คลิกเพื่อดูโครงสร้างฐานข้อมูล</summary>

```sql
-- ตาราง users
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    name VARCHAR(100),
    phone VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- ตาราง movies
CREATE TABLE movies (
    movie_id INT PRIMARY KEY AUTO_INCREMENT,
    movie_name VARCHAR(255) NOT NULL,
    movie_price DECIMAL(10,2) NOT NULL,
    movie_poster VARCHAR(255),
    category VARCHAR(50),
    description TEXT,
    stock INT DEFAULT 0
);

-- ตาราง rentals
CREATE TABLE rentals (
    rental_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    movie_id INT,
    rental_date DATETIME,
    return_date DATETIME,
    status VARCHAR(20),
    start_time DATETIME,
    end_time DATETIME,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (movie_id) REFERENCES movies(movie_id)
);

-- ตาราง fines
CREATE TABLE fines (
    fine_id INT PRIMARY KEY AUTO_INCREMENT,
    rental_id INT,
    fine_amount DECIMAL(10,2),
    damage_type VARCHAR(100),
    paid_status BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (rental_id) REFERENCES rentals(rental_id)
);
```

</details>

## 🚀 การใช้งาน

### สำหรับลูกค้า

1. **สมัครสมาชิก** - คลิกที่ "เข้าสู่ระบบ/สมัครสมาชิก" และกรอกข้อมูล
2. **เข้าสู่ระบบ** - ใช้ Email และรหัสผ่านที่สมัครไว้
3. **เลือกหนัง** - ไปที่ "รายการภาพยนตร์" และเลือกหนังที่ต้องการ
4. **เพิ่มลงตะกร้า** - คลิกเพื่อเพิ่มหนังลงตะกร้า
5. **ยืนยันการเช่า** - ไปที่ตะกร้าและคลิก "ยืนยันการเช่า"
6. **ชำระเงิน** - ทำตามขั้นตอนการชำระเงิน
7. **ติดตามสถานะ** - ตรวจสอบได้ที่ "ประวัติการเช่า"

### สำหรับผู้ดูแลระบบ

1. เข้าสู่ระบบด้วยบัญชี Admin
2. ไปที่หน้า Admin Dashboard
3. จัดการภาพยนตร์และลูกค้าตามต้องการ

## 📁 โครงสร้างโปรเจกต์

```
Project-Datebase-main/
├── icon/                   # ไอคอนและโลโก้
├── photo/                  # รูปภาพโปสเตอร์หนัง
├── db.php                  # การเชื่อมต่อฐานข้อมูล
├── index.php               # หน้าแรก
├── style.css               # ไฟล์ CSS หลัก
│
├── # ระบบสมาชิก
├── login.php               # หน้าเข้าสู่ระบบ
├── login_action.php        # ประมวลผลการเข้าสู่ระบบ
├── register.php            # หน้าสมัครสมาชิก
├── profile.php             # โปรไฟล์สมาชิก
├── logout.php              # ออกจากระบบ
│
├── # ระบบภาพยนตร์
├── movies.php              # รายการภาพยนตร์
├── movie_details.php       # รายละเอียดภาพยนตร์
│
├── # ระบบตะกร้า
├── cart.php                # ตะกร้าหนัง
├── add_to_cart.php         # เพิ่มลงตะกร้า
├── remove_from_cart.php    # ลบออกจากตะกร้า
├── view_cart.php           # ดูตะกร้า
├── checkout.php            # ยืนยันการเช่า
│
├── # ระบบการเช่า
├── rental_history.php      # ประวัติการเช่า
├── start_movie.php         # เริ่มนับเวลาเช่า
├── stop_movie.php          # หยุดนับเวลาเช่า
├── return_movie.php        # คืนหนัง
│
├── # ระบบค่าปรับ
├── fines.php               # แสดงค่าปรับ
├── damage_fee.php          # คำนวณค่าเสียหาย
├── fine_receipt.php        # ใบเสร็จค่าปรับ
│
├── # ระบบ Admin
├── admin.php               # หน้าหลัก Admin
├── index_Admin.php         # Dashboard Admin
├── add_movie.php           # เพิ่มภาพยนตร์
├── manage_movie.php        # จัดการภาพยนตร์
├── save_movie.php          # บันทึกภาพยนตร์
├── delete_movie.php        # ลบภาพยนตร์
├── customer_list.php       # รายการลูกค้า
└── customer_detail.php     # รายละเอียดลูกค้า
```

## 📸 ภาพหน้าจอ

> **หมายเหตุ**: เพิ่มภาพหน้าจอการใช้งานจริงเพื่อให้ผู้อื่นเห็นภาพรวมของระบบ

## 🔮 การพัฒนาต่อ

### ฟีเจอร์ที่กำลังพัฒนา

- [ ] ระบบส่วนลดสำหรับการจองออนไลน์ (ลด 5%)
- [ ] ระบบชำระมัดจำ
- [ ] ปุ่มเปลี่ยนสถานะการยืม
- [ ] ระบบ Log out ที่สมบูรณ์
- [ ] ระบบแจ้งเตือนระยะเวลาการมารับหนัง
- [ ] การเลือกประเภทความเสียหายของแผ่นหนัง

### แผนพัฒนาระยะกลาง

- [ ] ปรับปรุงความปลอดภัย (Password Hashing, SQL Injection Prevention)
- [ ] Responsive Design สำหรับมือถือ
- [ ] ระบบแจ้งเตือนทาง Email
- [ ] ระบบรีวิวและให้คะแนนหนัง

### แผนพัฒนาระยะยาว

- [ ] ระบบแนะนำหนังด้วย AI
- [ ] Dashboard สำหรับสถิติการเช่า
- [ ] ระบบโปรโมชั่นและส่วนลด
- [ ] Mobile Application

## ⚠️ ข้อควรระวัง

- ⚠️ ระบบนี้เป็นโปรเจกต์เพื่อการศึกษา ยังไม่เหมาะสำหรับใช้งานจริงในเชิงพาณิชย์
- 🔒 ยังไม่มีการเข้ารหัสรหัสผ่านอย่างปลอดภัย ควรเพิ่ม `password_hash()` ก่อนใช้งานจริง
- 🛡️ ควรเพิ่มการป้องกัน SQL Injection ด้วย Prepared Statements
- 🔐 ควรเพิ่มการตรวจสอบสิทธิ์สำหรับหน้า Admin

## 🤝 การมีส่วนร่วม

ยินดีรับ Pull Requests! สำหรับการเปลี่ยนแปลงที่สำคัญ กรุณาเปิด Issue ก่อนเพื่อพูดคุยเกี่ยวกับสิ่งที่คุณต้องการเปลี่ยนแปลง

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details

## 👨‍💻 ผู้พัฒนา

- **Your Name** - Initial work

## 🙏 กิตติกรรมประกาศ

- [Swiper.js](https://swiperjs.com/) - Slider Library
- [Font Awesome](https://fontawesome.com/) - Icon Library
- ขอบคุณทุกคนที่มีส่วนร่วมในโปรเจกต์นี้

---

<div align="center">
  <strong>Made with ❤️ for learning purpose</strong>
</div>