# IT Blog - Screenshots Guide

ภาพหน้าจอของแต่ละหน้าในโปรเจค IT Blog พร้อมคำอธิบาย

---

## 📄 หน้าแรก (index.html)

![หน้าแรก IT Blog](images/index.html.png)

### คำอธิบาย
หน้าหลักของเว็บไซต์ IT Blog แสดงบทความล่าสุด

### องค์ประกอบหลัก
| ส่วน | Bootstrap Classes ที่ใช้ |
|------|-------------------------|
| **Navbar** | `navbar`, `navbar-expand-lg`, `navbar-dark`, `bg-dark`, `sticky-top` |
| **Hero Section** | `bg-light`, `py-5`, `container`, `text-center`, `display-4`, `lead` |
| **Blog Cards** | `card`, `shadow-sm`, `h-100`, `card-body`, `card-title`, `card-text` |
| **Grid Layout** | `container`, `row`, `g-4`, `col-md-6`, `col-lg-4` |
| **Footer** | `bg-dark`, `text-white`, `text-center`, `py-4` |

### ฟีเจอร์
- ✅ Responsive Grid (3 คอลัมน์บน Desktop, 2 บน Tablet, 1 บน Mobile)
- ✅ Card shadows และ hover effects
- ✅ Sticky navigation bar

---

## ✍️ หน้าสร้างบทความ (create-blog.html)

![หน้าสร้างบทความ](images/create-blog.html.png)

### คำอธิบาย
ฟอร์มสำหรับสร้างบทความใหม่พร้อม validation

### ฟิลด์ในฟอร์ม
| ฟิลด์ | Type | Validation |
|-------|------|------------|
| ชื่อเรื่องบทความ | `text` | required |
| ชื่อผู้เขียน | `text` | required |
| หมวดหมู่ | `select` | dropdown (HTML, CSS, JavaScript, Bootstrap, Web Design, อื่นๆ) |
| เนื้อหาบทความ | `textarea` | required, minlength="100" |
| รูปภาพประกอบ | `url` | optional |
| ยอมรับการเผยแพร่ | `checkbox` | required |

### Bootstrap Classes ที่ใช้
- **Form**: `form-control`, `form-select`, `form-check`, `form-label`, `form-text`
- **Card Layout**: `card`, `card-header`, `card-body`, `shadow`
- **Buttons**: `btn`, `btn-primary`, `btn-lg`, `btn-outline-secondary`, `d-grid`
- **Validation**: `invalid-feedback`, `was-validated`

---

## 🔐 หน้า Login (login.html)

![หน้า Login](images/login.html.png)

### คำอธิบาย
ฟอร์มเข้าสู่ระบบสำหรับสมาชิก

### ฟิลด์ในฟอร์ม
| ฟิลด์ | Type | Validation |
|-------|------|------------|
| ชื่อผู้ใช้งาน | `text` | required |
| รหัสผ่าน | `password` | required |
| จำฉันไว้ | `checkbox` | optional |

### Bootstrap Classes ที่ใช้
- **Layout**: `container`, `row`, `justify-content-center`, `col-md-5`
- **Card**: `card`, `shadow`, `card-header`, `bg-primary`, `text-white`
- **Form**: `form-control`, `form-check`, `form-check-input`, `form-label`
- **Buttons**: `btn`, `btn-primary`, `btn-secondary`, `w-100`
- **Alert**: `alert`, `alert-info` (สำหรับข้อมูลทดสอบ)

### ฟีเจอร์พิเศษ
- ✅ แสดง Demo credentials ในกล่อง Alert
- ✅ ลิงก์ไปหน้าสมัครสมาชิก

---

## 📝 หน้าสมัครสมาชิก (register.html)

![หน้าสมัครสมาชิก](images/register.html.png)

### คำอธิบาย
ฟอร์มลงทะเบียนสำหรับสมาชิกใหม่

### ฟิลด์ในฟอร์ม
| ฟิลด์ | Type | Validation |
|-------|------|------------|
| ชื่อผู้ใช้งาน | `text` | required |
| อีเมล | `email` | required |
| ชื่อ-นามสกุล | `text` | required |
| รหัสผ่าน | `password` | required, minlength="6" |
| ยืนยันรหัสผ่าน | `password` | required |
| ยอมรับข้อกำหนด | `checkbox` | required |

### Bootstrap Classes ที่ใช้
- **Layout**: `container`, `py-5`, `row`, `justify-content-center`, `col-md-6`
- **Card**: `card`, `shadow`, `card-header`, `card-body`, `p-4`
- **Form**: `form-control`, `form-check`, `form-label`, `invalid-feedback`
- **Buttons**: `btn`, `btn-primary`, `btn-secondary`, `w-100`, `mb-2`

### ฟีเจอร์พิเศษ
- ✅ Password validation (minimum 6 characters)
- ✅ Confirm password matching
- ✅ Terms & conditions checkbox
- ✅ ลิงก์ไปหน้า Login

---

## 🎨 สรุป Bootstrap Components ที่ใช้ในโปรเจค

| Component | หน้าที่ใช้ |
|-----------|-----------|
| Navbar | ทุกหน้า |
| Cards | index, create-blog, login, register |
| Forms | create-blog, login, register |
| Buttons | ทุกหน้า |
| Grid System | index, create-blog |
| Alerts | login |
| Footer | ทุกหน้า |