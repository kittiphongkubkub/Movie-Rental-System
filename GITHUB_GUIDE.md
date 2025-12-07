# 🎯 ขั้นตอนการอัปโหลดโปรเจกต์ลง GitHub

## เตรียมความพร้อม

ก่อนอัปโหลด ตรวจสอบว่าคุณมี:
- ✅ บัญชี GitHub ([สมัครที่นี่](https://github.com/signup))
- ✅ Git ติดตั้งในเครื่อง ([ดาวน์โหลด](https://git-scm.com/downloads))

---

## 📝 ขั้นตอนที่ 1: ตั้งค่า Git (ครั้งแรกเท่านั้น)

เปิด Command Prompt หรือ Terminal และรันคำสั่ง:

```bash
git config --global user.name "ชื่อของคุณ"
git config --global user.email "email@example.com"
```

---

## 🌐 ขั้นตอนที่ 2: สร้าง Repository บน GitHub

1. เข้า [GitHub](https://github.com)
2. คลิกปุ่ม **"New"** หรือ **"+"** → **"New repository"**
3. กรอกข้อมูล:
   - **Repository name**: `movie-rental-system` (หรือชื่อที่ต้องการ)
   - **Description**: "ระบบจัดการเช่าภาพยนตร์ออนไลน์"
   - เลือก **Public** หรือ **Private**
   - ⚠️ **อย่าติ๊ก** "Initialize this repository with a README"
4. คลิก **"Create repository"**

---

## 💻 ขั้นตอนที่ 3: เตรียมโปรเจกต์ในเครื่อง

### 1. เปิด Command Prompt หรือ Terminal

```bash
# ไปที่โฟลเดอร์โปรเจกต์
cd c:\github\Project-Datebase-main
```

### 2. ตรวจสอบไฟล์ที่มี

```bash
dir  # สำหรับ Windows
# หรือ
ls   # สำหรับ Mac/Linux
```

คุณควรเห็น:
- ✅ README.md
- ✅ .gitignore
- ✅ LICENSE
- ✅ INSTALLATION.md
- ✅ ไฟล์ PHP ทั้งหมด

---

## 🚀 ขั้นตอนที่ 4: อัปโหลดโปรเจกต์

### วิธีที่ 1: ใช้ Command Line (แนะนำ)

```bash
# 1. สร้าง Git repository ในโฟลเดอร์
git init

# 2. เพิ่มไฟล์ทั้งหมดเข้า Git
git add .

# 3. Commit ไฟล์
git commit -m "Initial commit: Movie Rental System"

# 4. เชื่อมต่อกับ GitHub repository
# แทนที่ YOUR-USERNAME ด้วยชื่อผู้ใช้ GitHub ของคุณ
git remote add origin https://github.com/YOUR-USERNAME/movie-rental-system.git

# 5. เปลี่ยนชื่อ branch เป็น main (ถ้าจำเป็น)
git branch -M main

# 6. อัปโหลดไฟล์
git push -u origin main
```

**หมายเหตุ**: ถ้า Git ขอ username และ password:
- **Username**: ชื่อผู้ใช้ GitHub ของคุณ
- **Password**: ใช้ **Personal Access Token** แทน (ดูวิธีสร้างด้านล่าง)

---

### วิธีที่ 2: ใช้ GitHub Desktop

1. ดาวน์โหลด [GitHub Desktop](https://desktop.github.com/)
2. เข้าสู่ระบบด้วยบัญชี GitHub
3. คลิก **File** → **Add local repository**
4. เลือกโฟลเดอร์ `Project-Datebase-main`
5. คลิก **Publish repository**
6. ตั้งชื่อและคำอธิบาย
7. คลิก **Publish**

---

## 🔑 การสร้าง Personal Access Token

หาก Git ขอ password:

1. ไปที่ GitHub → **Settings** → **Developer settings**
2. คลิก **Personal access tokens** → **Tokens (classic)**
3. คลิก **Generate new token** → **Generate new token (classic)**
4. ตั้งชื่อ Note: "Movie Rental System"
5. เลือก Expiration: **90 days** หรือตามต้องการ
6. เลือก scope: **repo** (ติ๊กทั้งหมดใน repo)
7. คลิก **Generate token**
8. **คัดลอก token** (จะแสดงครั้งเดียว!)
9. ใช้ token นี้แทน password เมื่อ Git ถาม

---

## ✅ ตรวจสอบว่าอัปโหลดสำเร็จ

1. ไปที่ `https://github.com/YOUR-USERNAME/movie-rental-system`
2. ควรเห็น:
   - ✅ ไฟล์ทั้งหมดของโปรเจกต์
   - ✅ README.md แสดงเป็นหน้าแรก
   - ✅ License แสดงที่ด้านบนขวา

---

## 🔄 การอัปเดตโปรเจกต์ในอนาคต

เมื่อมีการแก้ไขโค้ด:

```bash
# 1. เช็คไฟล์ที่เปลี่ยนแปลง
git status

# 2. เพิ่มไฟล์ที่แก้ไข
git add .

# 3. Commit พร้อมข้อความอธิบาย
git commit -m "อธิบายการเปลี่ยนแปลง เช่น: เพิ่มระบบส่วนลด"

# 4. อัปโหลด
git push
```

---

## 📊 เพิ่ม GitHub Pages (ถ้าต้องการ)

หากต้องการให้คนอื่นเข้าดูเว็บได้:

1. ไปที่ Repository → **Settings**
2. เลือก **Pages** ในเมนูด้านซ้าย
3. ที่ **Source** เลือก **main branch**
4. คลิก **Save**
5. เว็บจะเข้าได้ที่: `https://YOUR-USERNAME.github.io/movie-rental-system`

⚠️ **หมายเหตุ**: GitHub Pages เหมาะสำหรับ HTML/CSS/JS เท่านั้น ไม่รองรับ PHP

---

## 🎨 ปรับแต่ง README ให้สวยงาม

### เพิ่มภาพหน้าจอ

1. สร้างโฟลเดอร์ `screenshots` ในโปรเจกต์
2. เพิ่มภาพหน้าจอการใช้งาน
3. แก้ไข README.md:

```markdown
## 📸 ภาพหน้าจอ

### หน้าแรก
![Home Page](screenshots/home.png)

### รายการภาพยนตร์
![Movies](screenshots/movies.png)
```

4. อัปโหลด:
```bash
git add screenshots/
git add README.md
git commit -m "เพิ่มภาพหน้าจอ"
git push
```

### เพิ่ม Badges

เพิ่มที่ด้านบนของ README.md:

```markdown
![PHP](https://img.shields.io/badge/PHP-7.4+-777BB4?logo=php)
![MySQL](https://img.shields.io/badge/MySQL-5.7+-4479A1?logo=mysql)
![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Stars](https://img.shields.io/github/stars/YOUR-USERNAME/movie-rental-system)
```

---

## ⚠️ สิ่งที่ต้องระวัง

### ❌ อย่าอัปโหลดไฟล์เหล่านี้:
- `db.php` ที่มีรหัสผ่านจริง
- ไฟล์ configuration ที่มีข้อมูลส่วนตัว
- โฟลเดอร์ `vendor/` หรือ `node_modules/`

### ✅ ควรทำ:
- ใช้ `.env` สำหรับข้อมูลลับ
- เพิ่ม `.env` ใน `.gitignore`
- สร้าง `.env.example` เป็นตัวอย่าง

---

## 🆘 แก้ไขปัญหาที่พบบ่อย

### ปัญหา: "Permission denied"

**แก้ไข**:
```bash
# บน Windows: เปิด Command Prompt แบบ Administrator
# บน Mac/Linux:
sudo git push
```

### ปัญหา: "Fatal: not a git repository"

**แก้ไข**:
```bash
# ตรวจสอบว่าอยู่ในโฟลเดอร์ที่ถูกต้อง
cd c:\github\Project-Datebase-main

# ถ้ายังไม่ได้ init
git init
```

### ปัญหา: "Failed to push some refs"

**แก้ไข**:
```bash
# ดึงข้อมูลล่าสุดจาก GitHub ก่อน
git pull origin main --allow-unrelated-histories

# แล้ว push ใหม่
git push origin main
```

---

## 📚 ทรัพยากรเพิ่มเติม

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [Markdown Guide](https://www.markdownguide.org/)

---

## ✨ เคล็ดลับสุดท้าย

1. **Commit บ่อยๆ**: อย่ารอให้แก้ไขเยอะจึงค่อย commit
2. **ข้อความ Commit ที่ดี**: อธิบายชัดเจนว่าแก้ไขอะไร
3. **ใช้ .gitignore**: ป้องกันไฟล์ไม่จำเป็นถูก upload
4. **README ที่ดี**: ช่วยให้คนอื่นเข้าใจโปรเจกต์

---

<div align="center">
  <strong>สำเร็จแล้ว! โปรเจกต์ของคุณอยู่บน GitHub แล้ว 🎉</strong>
</div>
