# Bootstrap 5 Tutorial - คู่มือการใช้งาน Bootstrap

## 📌 Bootstrap คืออะไร?

Bootstrap เป็น CSS Framework ยอดนิยมสำหรับพัฒนาเว็บไซต์ที่ Responsive และสวยงาม โดยไม่ต้องเขียน CSS เองทั้งหมด

---

## 🚀 การติดตั้ง Bootstrap

### วิธีที่ 1: ใช้ CDN (แนะนำสำหรับผู้เริ่มต้น)

เพิ่มโค้ดนี้ใน `<head>`:
```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
```

เพิ่มโค้ดนี้ก่อนปิด `</body>`:
```html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
```

### วิธีที่ 2: ติดตั้งผ่าน npm
```bash
npm install bootstrap
```

---

## 📐 ระบบ Grid System

Bootstrap ใช้ระบบ Grid 12 คอลัมน์ สำหรับจัดวาง Layout

### โครงสร้างพื้นฐาน
```html
<div class="container">
  <div class="row">
    <div class="col-md-6">คอลัมน์ซ้าย (50%)</div>
    <div class="col-md-6">คอลัมน์ขวา (50%)</div>
  </div>
</div>
```

### Breakpoints
| Class | ขนาดหน้าจอ |
|-------|-----------|
| `col-` | < 576px (Extra small) |
| `col-sm-` | ≥ 576px (Small) |
| `col-md-` | ≥ 768px (Medium) |
| `col-lg-` | ≥ 992px (Large) |
| `col-xl-` | ≥ 1200px (Extra large) |

### ตัวอย่าง Responsive Grid
```html
<div class="row">
  <div class="col-12 col-md-6 col-lg-4">
    <!-- มือถือ: 100%, แท็บเล็ต: 50%, คอมพิวเตอร์: 33.33% -->
  </div>
</div>
```

---

## 🎨 Typography & Colors

### หัวข้อ
```html
<h1 class="display-1">Display 1</h1>
<p class="lead">ข้อความเน้น (Lead paragraph)</p>
<p class="text-muted">ข้อความสีจาง</p>
```

### สีพื้นหลังและข้อความ
```html
<!-- สีพื้นหลัง -->
<div class="bg-primary text-white">Primary</div>
<div class="bg-secondary">Secondary</div>
<div class="bg-success">Success</div>
<div class="bg-danger">Danger</div>
<div class="bg-warning">Warning</div>
<div class="bg-info">Info</div>
<div class="bg-dark text-white">Dark</div>
<div class="bg-light">Light</div>

<!-- สีข้อความ -->
<p class="text-primary">สีน้ำเงิน</p>
<p class="text-danger">สีแดง</p>
<p class="text-success">สีเขียว</p>
```

---

## 🔘 Buttons

```html
<button class="btn btn-primary">Primary</button>
<button class="btn btn-secondary">Secondary</button>
<button class="btn btn-success">Success</button>
<button class="btn btn-danger">Danger</button>
<button class="btn btn-warning">Warning</button>
<button class="btn btn-info">Info</button>
<button class="btn btn-outline-primary">Outline</button>

<!-- ขนาดปุ่ม -->
<button class="btn btn-primary btn-lg">ปุ่มใหญ่</button>
<button class="btn btn-primary btn-sm">ปุ่มเล็ก</button>
```

---

## 📝 Forms

### Input พื้นฐาน
```html
<div class="mb-3">
  <label for="email" class="form-label">อีเมล</label>
  <input type="email" class="form-control" id="email" placeholder="กรอกอีเมล">
</div>
```

### Select Dropdown
```html
<select class="form-select">
  <option selected>เลือก...</option>
  <option value="1">ตัวเลือก 1</option>
  <option value="2">ตัวเลือก 2</option>
</select>
```

### Textarea
```html
<textarea class="form-control" rows="3" placeholder="กรอกข้อความ"></textarea>
```

### Checkbox และ Radio
```html
<!-- Checkbox -->
<div class="form-check">
  <input class="form-check-input" type="checkbox" id="check1">
  <label class="form-check-label" for="check1">ยอมรับเงื่อนไข</label>
</div>

<!-- Radio -->
<div class="form-check">
  <input class="form-check-input" type="radio" name="gender" id="male">
  <label class="form-check-label" for="male">ชาย</label>
</div>
```

### Helper Text
```html
<input type="text" class="form-control">
<div class="form-text">ข้อความช่วยเหลือ</div>
<!-- หรือใช้ -->
<small class="text-muted">ข้อความช่วยเหลือ</small>
```

---

## 🃏 Cards

```html
<div class="card" style="width: 18rem;">
  <img src="image.jpg" class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">หัวข้อ Card</h5>
    <p class="card-text">เนื้อหาใน Card</p>
    <a href="#" class="btn btn-primary">ปุ่ม</a>
  </div>
</div>
```

---

## 🧭 Navbar

```html
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
  <div class="container">
    <a class="navbar-brand" href="#">Logo</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarNav">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item">
          <a class="nav-link active" href="#">หน้าแรก</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="#">เกี่ยวกับ</a>
        </li>
      </ul>
    </div>
  </div>
</nav>
```

---

## 📏 Spacing (Margin & Padding)

### รูปแบบ: `{property}{sides}-{size}`

**Property:**
- `m` = margin
- `p` = padding

**Sides:**
- `t` = top, `b` = bottom, `s` = start (left), `e` = end (right)
- `x` = left & right, `y` = top & bottom
- ไม่ใส่ = ทุกด้าน

**Size:** 0, 1, 2, 3, 4, 5, auto

### ตัวอย่าง
```html
<div class="mt-3">margin-top: 1rem</div>
<div class="mb-4">margin-bottom: 1.5rem</div>
<div class="px-5">padding-left & right: 3rem</div>
<div class="py-2">padding-top & bottom: 0.5rem</div>
<div class="mx-auto">จัดกึ่งกลางแนวนอน</div>
```

---

## 🔧 Utility Classes ที่ใช้บ่อย

### Display
```html
<div class="d-none">ซ่อน</div>
<div class="d-block">แสดงแบบ block</div>
<div class="d-flex">แสดงแบบ flex</div>
<div class="d-none d-md-block">ซ่อนบนมือถือ, แสดงบน tablet+</div>
```

### Flexbox
```html
<div class="d-flex justify-content-center">จัดกึ่งกลาง</div>
<div class="d-flex justify-content-between">กระจายซ้าย-ขวา</div>
<div class="d-flex align-items-center">จัดกึ่งกลางแนวตั้ง</div>
```

### Text Alignment
```html
<p class="text-start">ชิดซ้าย</p>
<p class="text-center">กึ่งกลาง</p>
<p class="text-end">ชิดขวา</p>
```

### Border & Shadow
```html
<div class="border">มีขอบ</div>
<div class="border-0">ไม่มีขอบ</div>
<div class="rounded">มุมโค้ง</div>
<div class="rounded-circle">วงกลม</div>
<div class="shadow">เงา</div>
<div class="shadow-sm">เงาเบา</div>
<div class="shadow-lg">เงาเข้ม</div>
```

---

## ✅ Form Validation

```html
<form class="needs-validation" novalidate>
  <div class="mb-3">
    <label class="form-label">ชื่อ</label>
    <input type="text" class="form-control" required>
    <div class="invalid-feedback">กรุณากรอกชื่อ</div>
  </div>
  <button type="submit" class="btn btn-primary">ส่ง</button>
</form>

<script>
  // JavaScript สำหรับ validation
  (function () {
    'use strict';
    var forms = document.querySelectorAll('.needs-validation');
    Array.prototype.slice.call(forms).forEach(function (form) {
      form.addEventListener('submit', function (event) {
        if (!form.checkValidity()) {
          event.preventDefault();
          event.stopPropagation();
        }
        form.classList.add('was-validated');
      }, false);
    });
  })();
</script>
```

---

## 📚 เรียนรู้เพิ่มเติม

- [Bootstrap Official Docs](https://getbootstrap.com/docs/5.3/)
- [Bootstrap Icons](https://icons.getbootstrap.com/)
- [Bootstrap Examples](https://getbootstrap.com/docs/5.3/examples/)
