# O'quv Markazi Boshqaruv Tizimi

Bu Flask asosidagi veb-ilova bo'lib, o'quv markazlarini boshqarish uchun mo'ljallangan. Admin, mentor va talabalar uchun alohida dashboardlar, guruhlar, fanlar, dars jadvallari va ariza tizimi mavjud.

## Asosiy Funksiyalar

- **Foydalanuvchi turlari**: Admin, Mentor, Talaba
- **Ro'yxatdan o'tish va kirish tizimi** (parol xavfsizligi bilan)
- **Admin paneli**:
  - Fan, guruh, mentor va talabalarni boshqarish
  - Talabalarning guruhga arizalarini ko'rib chiqish
  - Dars jadvallarini yaratish va bekor qilish
- **Mentor paneli**:
  - O'z profilini tahrirlash
  - O'z guruhlarini ko'rish
- **Talaba paneli**:
  - Guruhga ariza yuborish (maksimal 5 marta)
  - O'z arizalarini kuzatish
  - Guruh jadvalini ko'rish
- **Dars jadvali**:
  - Haftalik kunlar bo'yicha
  - Bir nechta kun uchun bir vaqtda yaratish imkoniyati

## Texnologiyalar

- **Backend**: Python + Flask
- **Ma'lumotlar bazasi**: SQLite (SQLAlchemy ORM)
- **Template Engine**: Jinja2
- **Xavfsizlik**: Parolni hash qilish (`werkzeug.security`)
- **Sessiya boshqaruvi**: Flask `session`

---

## O'rnatish va Ishga tushirish

### 1. Talablar

```bash
pip install flask flask-sqlalchemy werkzeug
```

### 2. Loyihani klonlash

```bash
git clone https://github.com/username/oquv-markaz.git
cd oquv-markaz
```

### 3. Ma'lumotlar bazasini yaratish

```bash
flask init_db
```

> Bu buyruq ma'lumotlar bazasini yaratadi va standart admin foydalanuvchisini qo'shadi:
> - **Username**: `admin123`
> - **Parol**: `admin`

### 4. Ilovani ishga tushirish

```bash
python app.py
```

Ilova `http://127.0.0.1:5000` manzilida ishlaydi.

---

## Foydalanuvchi turlari va kirish

| Rol       | Username (namuna) | Parol (namuna) | Kirish manzili       |
|-----------|-------------------|----------------|------------------------|
| Admin     | `admin123`        | `admin`        | `/admin/dashboard`     |
| Mentor    | Ro'yxatdan o'tkaziladi | - | `/mentor/dashboard`    |
| Talaba    | Ro'yxatdan o'tkaziladi | - | `/talaba/dashboard`    |

---

## Ma'lumotlar Bazasi Modellari

| Model           | Tavsif |
|-----------------|--------|
| `User`          | Barcha foydalanuvchilar (admin, mentor, talaba) |
| `Talaba`        | Talaba profili |
| `Mentor`        | Mentor profili |
| `Fan`           | O'qitiladigan fanlar |
| `Guruh`         | O'quv guruhlari |
| `GuruhAriza`    | Talabaning guruhga arizasi |
| `DarsJadvali`   | Dars vaqtlari va xonalari |

---

## Admin Funksiyalari

- Fan qo'shish/tahrirlash/o'chirish
- Guruh yaratish va boshqarish
- Talaba/mentor qo'shish (ro'yxatdan o'tkazish orqali)
- Arizalarni qabul qilish yoki rad etish
- Dars jadvalini yaratish (juft/toq/barcha kunlar uchun)

---

## Talaba Funksiyalari

- Guruhga ariza yuborish (maks 5 marta)
- Ariza holatini kuzatish
- Guruh jadvalini ko'rish
- Shaxsiy ma'lumotlarni tahrirlash

---

## Mentor Funksiyalari

- O'z profilini to'ldirish
- O'z guruhlarini ko'rish
- Talabalar ro'yxatini ko'rish

---

## Dars Jadvali Yaratish

Admin guruh uchun jadval qo'shishi mumkin:
- Bitta yoki bir nechta kun
- Juft/toq kunlar
- Barcha kunlar uchun bir marta bosish

---

## Xavfsizlik

- Parollar `generate_password_hash` bilan saqlanadi
- Har bir sahifa uchun rolga qarab ruxsat (`@admin_required`, `@mentor_required`)
- Sessiya orqali autentifikatsiya

---

## Foydali Buyruqlar

```bash
# Ma'lumotlar bazasini qayta yaratish
flask init_db

# Ilovani debug rejimida ishga tushirish
python app.py
```

---

## Template Fayllari (kerak bo'ladi)

> **Eslatma**: Ushbu loyiha faqat backend kodini o'z ichiga oladi. Quyidagi HTML fayllarni `templates/` papkasiga qo'yish kerak:

```
templates/
├── index.html
├── login.html
├── register.html
├── admin_dashboard.html
├── fanlar_list.html
├── fan_form.html
├── guruhlar_list.html
├── guruh_form.html
├── talabalar_list.html
├── talaba_detail.html
├── mentorlar_list.html
├── mentor_detail.html
├── arizalar_list.html
├── ariza_detail.html
├── ariza_rad.html
├── mentor_dashboard.html
├── mentor_profile.html
├── mentor_profile_edit.html
├── guruh_detail.html
├── talaba_dashboard.html
├── talaba_profile.html
├── talaba_profile_edit.html
├── guruhga_yozilish.html
├── dars_jadvali.html
├── jadval_form.html
└── layouts/ (ixtiyoriy)
```

---

## Muallif

Loyiha talaba va o'quv markazlarni boshqarish uchun yaratilgan.

> **Parolni ishlab chiqarishda o'zgartiring!**  
> `app.config['SECRET_KEY'] = 'your-secret-key-here-change-in-production'`

---


**Muvaffaqiyatli ishlatishni tilayman!**  
Agar savollar bo'lsa – bemalol yozing.
