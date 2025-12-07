# 📖 คู่มือการติดตั้ง Movie Rental System

## 📋 สารบัญ
- [ความต้องการของระบบ](#ความต้องการของระบบ)
- [การติดตั้ง XAMPP](#การติดตั้ง-xampp)
- [การตั้งค่าโปรเจกต์](#การตั้งค่าโปรเจกต์)
- [การสร้างฐานข้อมูล](#การสร้างฐานข้อมูล)
- [การทดสอบระบบ](#การทดสอบระบบ)
- [แก้ไขปัญหาที่พบบ่อย](#แก้ไขปัญหาที่พบบ่อย)

---

## ⚙️ ความต้องการของระบบ

### Software ที่จำเป็น
- **PHP**: เวอร์ชัน 7.4 ขึ้นไป
- **MySQL**: เวอร์ชัน 5.7 ขึ้นไป
- **Apache Web Server**: 2.4 ขึ้นไป
- **Web Browser**: Chrome, Firefox, Edge, หรือ Safari เวอร์ชันล่าสุด

### แนะนำ
- **XAMPP**: รวม PHP, MySQL, และ Apache ไว้ในแพ็คเกจเดียว
- **หน่วยความจำ**: อย่างน้อย 2GB RAM
- **พื้นที่**: อย่างน้อย 500MB

---

## 📥 การติดตั้ง XAMPP

### สำหรับ Windows

1. **ดาวน์โหลด XAMPP**
   - ไปที่ [https://www.apachefriends.org](https://www.apachefriends.org)
   - ดาวน์โหลดเวอร์ชันล่าสุดสำหรับ Windows

2. **ติดตั้ง XAMPP**
   - เปิดไฟล์ `.exe` ที่ดาวน์โหลดมา
   - เลือกติดตั้ง Apache, MySQL, PHP, และ phpMyAdmin
   - ติดตั้งที่ตำแหน่ง `C:\xampp` (ค่าเริ่มต้น)

3. **เริ่มใช้งาน XAMPP**
   - เปิด XAMPP Control Panel
   - คลิก "Start" ที่ Apache และ MySQL
   - ตรวจสอบว่าไฟเป็นสีเขียว

### สำหรับ macOS

1. **ดาวน์โหลด XAMPP**
   - ไปที่ [https://www.apachefriends.org](https://www.apachefriends.org)
   - ดาวน์โหลดเวอร์ชันสำหรับ macOS

2. **ติดตั้ง XAMPP**
   - เปิดไฟล์ `.dmg`
   - ลากไอคอน XAMPP ไปที่โฟลเดอร์ Applications
   - เปิด XAMPP จาก Applications

3. **เริ่มใช้งาน**
   - เปิด XAMPP Manager
   - เริ่มต้น Apache และ MySQL

---

## 🚀 การตั้งค่าโปรเจกต์

### 1. Clone หรือดาวน์โหลดโปรเจกต์

**วิธีที่ 1: ใช้ Git**
```bash
cd C:\xampp\htdocs
git clone https://github.com/yourusername/Project-Datebase-main.git
```

**วิธีที่ 2: ดาวน์โหลด ZIP**
- ดาวน์โหลดโปรเจกต์เป็นไฟล์ ZIP จาก GitHub
- แตกไฟล์ไปที่ `C:\xampp\htdocs\`
- เปลี่ยนชื่อโฟลเดอร์เป็น `movie-rental` (ถ้าต้องการ)

### 2. ตรวจสอบโครงสร้างโฟลเดอร์

โครงสร้างควรเป็นดังนี้:
```
C:\xampp\htdocs\Project-Datebase-main\
├── index.php
├── db.php
├── style.css
├── photo/
├── icon/
└── ...
```

---

## 🗄️ การสร้างฐานข้อมูล

### 1. เข้า phpMyAdmin

- เปิดเบราว์เซอร์และไปที่: `http://localhost/phpmyadmin`
- เข้าสู่ระบบด้วย:
  - **Username**: `root`
  - **Password**: *(เว้นว่างไว้)*

### 2. สร้างฐานข้อมูล

1. คลิกแท็บ "Databases" ด้านบน
2. ใส่ชื่อฐานข้อมูล: `movie_rental`
3. เลือก Collation: `utf8mb4_general_ci`
4. คลิก "Create"

### 3. สร้างตาราง

คัดลอกและรันคำสั่ง SQL ต่อไปนี้ใน phpMyAdmin:

```sql
-- สร้างตาราง users
CREATE TABLE `users` (
  `user_id` int(11) NOT NULL AUTO_INCREMENT,
  `email` varchar(255) NOT NULL,
  `password` varchar(255) NOT NULL,
  `name` varchar(100) DEFAULT NULL,
  `phone` varchar(20) DEFAULT NULL,
  `created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`user_id`),
  UNIQUE KEY `email` (`email`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- สร้างตาราง movies
CREATE TABLE `movies` (
  `movie_id` int(11) NOT NULL AUTO_INCREMENT,
  `movie_name` varchar(255) NOT NULL,
  `movie_price` decimal(10,2) NOT NULL,
  `movie_poster` varchar(255) DEFAULT NULL,
  `category` varchar(50) DEFAULT NULL,
  `description` text,
  `stock` int(11) DEFAULT '0',
  PRIMARY KEY (`movie_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- สร้างตาราง rentals
CREATE TABLE `rentals` (
  `rental_id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) DEFAULT NULL,
  `movie_id` int(11) DEFAULT NULL,
  `rental_date` datetime DEFAULT NULL,
  `return_date` datetime DEFAULT NULL,
  `status` varchar(20) DEFAULT NULL,
  `start_time` datetime DEFAULT NULL,
  `end_time` datetime DEFAULT NULL,
  PRIMARY KEY (`rental_id`),
  KEY `user_id` (`user_id`),
  KEY `movie_id` (`movie_id`),
  CONSTRAINT `rentals_ibfk_1` FOREIGN KEY (`user_id`) REFERENCES `users` (`user_id`),
  CONSTRAINT `rentals_ibfk_2` FOREIGN KEY (`movie_id`) REFERENCES `movies` (`movie_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- สร้างตาราง fines
CREATE TABLE `fines` (
  `fine_id` int(11) NOT NULL AUTO_INCREMENT,
  `rental_id` int(11) DEFAULT NULL,
  `fine_amount` decimal(10,2) DEFAULT NULL,
  `damage_type` varchar(100) DEFAULT NULL,
  `paid_status` tinyint(1) DEFAULT '0',
  PRIMARY KEY (`fine_id`),
  KEY `rental_id` (`rental_id`),
  CONSTRAINT `fines_ibfk_1` FOREIGN KEY (`rental_id`) REFERENCES `rentals` (`rental_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 4. เพิ่มข้อมูลตัวอย่าง (Optional)

```sql
-- เพิ่มภาพยนตร์ตัวอย่าง
INSERT INTO `movies` (`movie_name`, `movie_price`, `movie_poster`, `category`, `description`, `stock`) VALUES
('Black Panther', 89.00, 'photo/Blackpanther.jpg', 'Action', 'Marvel Superhero Movie', 5),
('Dune', 89.00, 'photo/dune.jpg', 'Sci-Fi', 'Epic Science Fiction', 3),
('Avengers: Endgame', 99.00, 'photo/Endgame.jpg', 'Action', 'Marvel Avengers Final Battle', 4);

-- สร้าง Admin Account (password: admin123 - ต้องเข้ารหัสก่อนใช้งานจริง)
INSERT INTO `users` (`email`, `password`, `name`, `phone`) VALUES
('admin@movie.com', 'admin123', 'Admin', '0812345678');
```

---

## 🔧 การตั้งค่าการเชื่อมต่อฐานข้อมูล

แก้ไขไฟล์ `db.php`:

```php
<?php
$servername = "localhost";
$username = "root";        // ชื่อผู้ใช้ MySQL
$password = "";            // รหัสผ่าน MySQL (ปกติจะเว้นว่างใน XAMPP)
$dbname = "movie_rental";  // ชื่อฐานข้อมูล

// สร้างการเชื่อมต่อ
$conn = new mysqli($servername, $username, $password, $dbname);

// เช็คการเชื่อมต่อ
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

// ตั้งค่า charset เป็น UTF-8
$conn->set_charset("utf8mb4");
?>
```

---

## ✅ การทดสอบระบบ

### 1. ทดสอบการเข้าถึงเว็บไซต์

1. เปิดเบราว์เซอร์
2. ไปที่: `http://localhost/Project-Datebase-main/index.php`
3. ควรเห็นหน้าแรกของระบบ

### 2. ทดสอบการเชื่อมต่อฐานข้อมูล

สร้างไฟล์ `test_connection.php` ในโฟลเดอร์โปรเจกต์:

```php
<?php
include 'db.php';

if ($conn) {
    echo "✅ เชื่อมต่อฐานข้อมูลสำเร็จ!";
} else {
    echo "❌ ไม่สามารถเชื่อมต่อฐานข้อมูล";
}
?>
```

เปิด: `http://localhost/Project-Datebase-main/test_connection.php`

### 3. ทดสอบฟีเจอร์ต่างๆ

- ✅ ทดสอบสมัครสมาชิก
- ✅ ทดสอบเข้าสู่ระบบ
- ✅ ทดสอบเพิ่มหนังลงตะกร้า
- ✅ ทดสอบยืนยันการเช่า

---

## 🔍 แก้ไขปัญหาที่พบบ่อย

### ปัญหา: Apache ไม่สามารถเริ่มได้

**สาเหตุ**: Port 80 ถูกใช้งานโดยโปรแกรมอื่น (เช่น Skype, IIS)

**แก้ไข**:
1. เปิด XAMPP Control Panel
2. คลิก "Config" ที่ Apache
3. เลือก `httpd.conf`
4. แก้ `Listen 80` เป็น `Listen 8080`
5. บันทึกและรีสตาร์ท Apache
6. เข้าผ่าน `http://localhost:8080` แทน

### ปัญหา: MySQL ไม่สามารถเริ่มได้

**สาเหตุ**: Port 3306 ถูกใช้งาน

**แก้ไข**:
1. หยุดโปรแกรมที่ใช้ Port 3306
2. หรือเปลี่ยน Port ใน `my.ini` (Config > my.ini)
3. แก้ `port=3306` เป็นเลขอื่น เช่น `3307`

### ปัญหา: หน้าเว็บขึ้น 404 Not Found

**แก้ไข**:
- ตรวจสอบว่าโฟลเดอร์อยู่ใน `htdocs`
- ตรวจสอบชื่อโฟลเดอร์และ URL ว่าตรงกันหรือไม่
- ตรวจสอบว่า Apache ทำงานอยู่

### ปัญหา: Cannot connect to database

**แก้ไข**:
1. ตรวจสอบว่า MySQL ทำงานใน XAMPP Control Panel
2. ตรวจสอบข้อมูลใน `db.php` ว่าถูกต้อง
3. ตรวจสอบว่าฐานข้อมูล `movie_rental` ถูกสร้างแล้ว

### ปัญหา: รูปภาพไม่แสดง

**แก้ไข**:
- ตรวจสอบว่าโฟลเดอร์ `photo/` และ `icon/` มีอยู่
- ตรวจสอบชื่อไฟล์รูปภาพว่าตรงกับที่ระบุในโค้ด
- ตรวจสอบ permission ของโฟลเดอร์

---

## 🎓 ขั้นตอนถัดไป

หลังติดตั้งเสร็จแล้ว คุณสามารถ:

1. 📚 อ่านเอกสารเพิ่มเติมใน [README.md](README.md)
2. 🎨 ปรับแต่ง CSS ใน `style.css`
3. 🔐 เพิ่มความปลอดภัยตามที่แนะนำ
4. 🚀 เริ่มพัฒนาฟีเจอร์ใหม่ๆ

---

## 📞 ต้องการความช่วยเหลือ?

หากพบปัญหาในการติดตั้ง กรุณา:
- เปิด Issue ใน GitHub Repository
- ส่ง Email ถึง: your-email@example.com
- ดูเอกสารเพิ่มเติมที่ [Wiki](https://github.com/yourusername/Project-Datebase-main/wiki)

---

<div align="center">
  <strong>Happy Coding! 🚀</strong>
</div>
