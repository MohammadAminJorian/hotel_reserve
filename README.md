# 🏨 Hotel Reservation System

\<p align="center">
&#x20; \<strong>A modern Django-based hotel reservation platform\</strong>
\</p>

\<p align="center">
&#x20; Room Reservation • Food Management • Phone Verification • Jalali Calendar • Custom Admin Panel
\</p>

\<p align="center">
&#x20; \<a href="[https://github.com/MohammadAminJorian/hotel_reserve](https://github.com/MohammadAminJorian/hotel_reserve)">
&#x20;   \<img src="[https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge\&logo=github)" alt="GitHub">
&#x20; \</a>
&#x20; \<img src="[https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" alt="Python">
&#x20; \<img src="[https://img.shields.io/badge/Django-Framework-092E20?style=for-the-badge&logo=django&logoColor=white](https://img.shields.io/badge/Django-Framework-092E20?style=for-the-badge\&logo=django\&logoColor=white)" alt="Django">
\</p>

---

## 🌟 About The Project

**Hotel Reservation System** is a web application developed with **Python and Django** to manage hotel room reservations and related services.

The project focuses on implementing real-world hotel reservation logic, including reservation date calculations, food quantity management, reservation conflict detection, phone number verification, and a customized Persian administration panel.

---

## ✨ Features

\<table>
\<tr>
\<td width="50%">

### 🛏️ Reservation

- Room reservation
- Reservation date management
- Automatic calculation of reservation duration
- Reservation conflict detection
- Custom reservation validation

\</td>

\<td width="50%">

### 🍽️ Food Management

- Food management for reservations
- Automatic food quantity calculation
- Linking food orders to reservations

\</td>
\</tr>

\<tr>
\<td width="50%">

### 👤 User Management

- Phone number verification
- User management
- Reservation management

\</td>

\<td width="50%">

### 🇮🇷 Persian Support

- Customized Persian admin panel
- Jalali calendar
- Persian date handling
- Right-to-left (RTL) interface support

\</td>
\</tr>
\</table>

---

## 🛠️ Tech Stack

\<p align="center">

\<img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)">

\<img src="[https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white](https://img.shields.io/badge/Django-092E20?style=for-the-badge\&logo=django\&logoColor=white)">

\<img src="[https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge\&logo=bootstrap\&logoColor=white)">

\<img src="[https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge\&logo=tailwindcss\&logoColor=white)">

\<img src="[https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge\&logo=html5\&logoColor=white)">

\<img src="[https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge\&logo=css3\&logoColor=white)">

\<img src="[https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=black)">

\</p>

---

# 📸 Screenshots

\<p align="center">
&#x20; \<img src="img.png" width="90%" alt="Hotel Reservation">
\</p>

\<p align="center">
&#x20; \<img src="img_2.png" width="90%" alt="Reservation Management">
\</p>

\<p align="center">
&#x20; \<img src="img_3.png" width="90%" alt="Food Reservation">
\</p>

\<p align="center">
&#x20; \<img src="img_4.png" width="90%" alt="Admin Panel">
\</p>

---

# 🚀 Getting Started

Follow the steps below to set up and run the project locally.

### 1️⃣ Clone the repository

```bash
git clone https://github.com/MohammadAminJorian/hotel_reserve.git
cd hotel
```

### 2️⃣ Create a virtual environment

```bash
python -m venv env
```

### 3️⃣ Activate the virtual environment

**Windows**

```bash
env\Scripts\activate
```

**Linux / macOS**

```bash
source env/bin/activate
```

### 4️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 5️⃣ Apply database migrations

```bash
python manage.py migrate
```

### 6️⃣ Create an administrator account

```bash
python manage.py createsuperuser
```

### 7️⃣ Run the development server

```bash
python manage.py runserver
```

Open your browser and visit:

```text
http://127.0.0.1:8000/
```

---

# ⚙️ Project Structure

```text
hotel_reserve/
│
├── hotel/
│   ├── hotel/
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── ...
│   │
│   ├── ...
│   │
│   ├── manage.py
│   └── requirements.txt
│
├── img.png
├── img_2.png
├── img_3.png
├── img_4.png
│
└── README.md
```

---

# 🧠 What I Implemented

This project goes beyond a basic Django CRUD application by implementing custom business logic for hotel reservation management.

### 📅 Reservation Logic

The system handles:

- Reservation duration
- Reservation date calculations
- Available reservation dates
- Invalid reservation dates
- Reservation conflicts

### 🍽️ Food Calculation

Food quantities are calculated based on reservation details and the number of reservation days.

### 📱 Phone Verification

A phone number verification process is implemented to validate users during the application workflow.

### 🇮🇷 Persian Administration

The administration panel has been customized for Persian-speaking users and includes Jalali calendar support.

---

# 🔮 Future Improvements

Possible future improvements include:

- 💳 Online payment integration
- 📧 Email notifications
- 📱 SMS notifications
- 🏨 Advanced room availability management
- 📊 Reservation analytics dashboard
- 👥 Role-based access control
- 🐳 Docker support
- ☁️ Production deployment

---

# 👨‍💻 Developer

\<p align="center">

\<strong>Mohammad Amin Jorian\</strong>

\<br>\<br>

\<a href="[https://github.com/MohammadAminJorian](https://github.com/MohammadAminJorian)">   \<img src="[https://img.shields.io/badge/GitHub-MohammadAminJorian-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-MohammadAminJorian-181717?style=for-the-badge\&logo=github)" alt="GitHub"> \</a>

\<a href="[https://mohammadaminjorian.github.io/Portfolio/](https://mohammadaminjorian.github.io/Portfolio/)">   \<img src="[https://img.shields.io/badge/Portfolio-Visit%20My%20Portfolio-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white](https://img.shields.io/badge/Portfolio-Visit%20My%20Portfolio-0A66C2?style=for-the-badge\&logo=googlechrome\&logoColor=white)" alt="Portfolio"> \</a>

\</p>

---

## ⭐ Support

If you find this project useful or interesting, consider giving it a ⭐ on GitHub.

---

\<p align="center">
&#x20; Built with Python & Django
\</p>

\<br>
\<br>

# 🇮🇷 سامانه رزرو هتل

\<p align="center">
&#x20; \<strong>یک پلتفرم مدرن مبتنی بر Django برای مدیریت رزرو اتاق‌های هتل\</strong>
\</p>

\<p align="center">
&#x20; رزرو اتاق • مدیریت غذا • تأیید شماره تلفن • تقویم جلالی • پنل مدیریت سفارشی
\</p>

\<p align="center">
&#x20; \<a href="[https://github.com/MohammadAminJorian/hotel_reserve](https://github.com/MohammadAminJorian/hotel_reserve)">
&#x20;   \<img src="[https://img.shields.io/badge/GitHub-مخزن%20پروژه-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-مخزن%20پروژه-181717?style=for-the-badge\&logo=github)" alt="GitHub">
&#x20; \</a>
&#x20; \<img src="[https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" alt="Python">
&#x20; \<img src="[https://img.shields.io/badge/Django-Framework-092E20?style=for-the-badge&logo=django&logoColor=white](https://img.shields.io/badge/Django-Framework-092E20?style=for-the-badge\&logo=django\&logoColor=white)" alt="Django">
\</p>

---

## 🌟 درباره پروژه

**سامانه رزرو هتل** یک وب‌اپلیکیشن توسعه‌یافته با **Python و Django** برای مدیریت رزرو اتاق‌های هتل و خدمات مرتبط با آن است.

تمرکز اصلی این پروژه بر پیاده‌سازی منطق واقعی رزرو هتل است؛ از جمله محاسبه مدت زمان اقامت، محاسبه تعداد غذا، تشخیص تداخل رزروها، تأیید شماره تلفن کاربران و ایجاد یک پنل مدیریت فارسی و سفارشی.

---

## ✨ امکانات پروژه

\<table>
\<tr>
\<td width="50%">

### 🛏️ سیستم رزرو

- رزرو اتاق
- مدیریت تاریخ‌های رزرو
- محاسبه خودکار مدت زمان رزرو
- تشخیص تداخل رزروها
- اعتبارسنجی اختصاصی اطلاعات رزرو

\</td>

\<td width="50%">

### 🍽️ مدیریت غذا

- مدیریت غذای رزروها
- محاسبه خودکار تعداد غذا
- اتصال سفارش‌های غذا به رزروها

\</td>
\</tr>

\<tr>
\<td width="50%">

### 👤 مدیریت کاربران

- تأیید شماره تلفن کاربران
- مدیریت کاربران
- مدیریت رزروها

\</td>

\<td width="50%">

### 🇮🇷 پشتیبانی فارسی

- پنل مدیریت فارسی و سفارشی
- تقویم جلالی
- مدیریت تاریخ‌های فارسی
- پشتیبانی از رابط کاربری راست‌چین (RTL)

\</td>
\</tr>
\</table>

---

## 🛠️ تکنولوژی‌های استفاده‌شده

\<p align="center">

\<img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)">

\<img src="[https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white](https://img.shields.io/badge/Django-092E20?style=for-the-badge\&logo=django\&logoColor=white)">

\<img src="[https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge\&logo=bootstrap\&logoColor=white)">

\<img src="[https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge\&logo=tailwindcss\&logoColor=white)">

\<img src="[https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge\&logo=html5\&logoColor=white)">

\<img src="[https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge\&logo=css3\&logoColor=white)">

\<img src="[https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=black)">

\</p>

---

# 📸 تصاویر پروژه

\<p align="center">
&#x20; \<img src="img.png" width="90%" alt="Hotel Reservation">
\</p>

\<p align="center">
&#x20; \<img src="img_2.png" width="90%" alt="Reservation Management">
\</p>

\<p align="center">
&#x20; \<img src="img_3.png" width="90%" alt="Food Reservation">
\</p>

\<p align="center">
&#x20; \<img src="img_4.png" width="90%" alt="Admin Panel">
\</p>

---

# 🚀 نصب و اجرای پروژه

برای نصب و اجرای پروژه به‌صورت محلی، مراحل زیر را دنبال کنید.

### 1️⃣ کلون کردن مخزن پروژه

```bash
git clone https://github.com/MohammadAminJorian/hotel_reserve.git
cd hotel
```

### 2️⃣ ساخت محیط مجازی

```bash
python -m venv env
```

### 3️⃣ فعال‌سازی محیط مجازی

**Windows**

```bash
env\Scripts\activate
```

**Linux / macOS**

```bash
source env/bin/activate
```

### 4️⃣ نصب وابستگی‌ها

```bash
pip install -r requirements.txt
```

### 5️⃣ اجرای Migrationهای پایگاه داده

```bash
python manage.py migrate
```

### 6️⃣ ساخت حساب کاربری مدیر

```bash
python manage.py createsuperuser
```

### 7️⃣ اجرای سرور توسعه

```bash
python manage.py runserver
```

سپس مرورگر خود را باز کرده و به آدرس زیر مراجعه کنید:

```text
http://127.0.0.1:8000/
```

---

# ⚙️ ساختار پروژه

```text
hotel_reserve/
│
├── hotel/
│   ├── hotel/
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── ...
│   │
│   ├── ...
│   │
│   ├── manage.py
│   └── requirements.txt
│
├── img.png
├── img_2.png
├── img_3.png
├── img_4.png
│
└── README.md
```

---

# 🧠 بخش‌هایی که پیاده‌سازی شده‌اند

این پروژه فراتر از یک CRUD ساده با Django است و شامل منطق اختصاصی برای مدیریت فرآیند رزرو هتل می‌شود.

### 📅 منطق رزرو

سیستم موارد زیر را مدیریت می‌کند:

- مدت زمان اقامت
- محاسبه تاریخ‌های رزرو
- تاریخ‌های قابل رزرو
- تاریخ‌های نامعتبر
- تشخیص تداخل رزروها

### 🍽️ محاسبه غذا

تعداد غذاها بر اساس اطلاعات رزرو و تعداد روزهای اقامت محاسبه می‌شود.

### 📱 تأیید شماره تلفن

فرآیند تأیید شماره تلفن برای اعتبارسنجی کاربران در جریان استفاده از سامانه پیاده‌سازی شده است.

### 🇮🇷 پنل مدیریت فارسی

پنل مدیریت پروژه برای کاربران فارسی‌زبان سفارشی‌سازی شده و از تقویم جلالی نیز پشتیبانی می‌کند.

---

# 🔮 امکانات قابل توسعه

برخی از قابلیت‌هایی که می‌توان در آینده به پروژه اضافه کرد:

- 💳 اتصال به درگاه پرداخت آنلاین
- 📧 ارسال اعلان و ایمیل
- 📱 ارسال پیامک
- 🏨 سیستم پیشرفته مدیریت ظرفیت اتاق‌ها
- 📊 داشبورد آمار و تحلیل رزروها
- 👥 مدیریت نقش‌ها و سطوح دسترسی کاربران
- 🐳 پشتیبانی از Docker
- ☁️ استقرار در محیط Production

---

# 👨‍💻 توسعه‌دهنده

\<p align="center">

\<strong>Mohammad Amin Jorian\</strong>

\<br>\<br>

\<a href="[https://github.com/MohammadAminJorian](https://github.com/MohammadAminJorian)">   \<img src="[https://img.shields.io/badge/GitHub-MohammadAminJorian-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-MohammadAminJorian-181717?style=for-the-badge\&logo=github)" alt="GitHub"> \</a>

\<a href="[https://mohammadaminjorian.github.io/Portfolio/](https://mohammadaminjorian.github.io/Portfolio/)">   \<img src="[https://img.shields.io/badge/Portfolio-مشاهده%20Portfolio-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white](https://img.shields.io/badge/Portfolio-مشاهده%20Portfolio-0A66C2?style=for-the-badge\&logo=googlechrome\&logoColor=white)" alt="Portfolio"> \</a>

\</p>

---

## ⭐ حمایت از پروژه

اگر این پروژه برای شما جالب یا کاربردی بود، می‌توانید با ثبت یک ⭐ در GitHub از آن حمایت کنید.

---

\<p align="center">
&#x20; ساخته‌شده با Python و Django
\</p>
