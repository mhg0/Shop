# فروشگاه اینترنتی با Django

یک فروشگاه اینترنتی کامل مبتنی بر **Django** و **PostgreSQL** با امکانات سبد خرید، سفارش، پرداخت، مدیریت موجودی، کد تخفیف، و REST API. هدف این ریپو شروع سریع از صفر تا استقرار در سرور است.

> اگر قصد دارید اسم پروژه را عوض کنید، در همه فایل‌ها از `myshop` به نام دلخواهتان تغییر دهید.

---

## امکانات

- احراز هویت کاربران (ثبت‌نام/ورود/بازیابی رمز)
- پروفایل کاربر و آدرس‌ها
- کاتالوگ محصولات (دسته‌بندی، ویژگی‌ها، تصاویر، تگ‌ها)
- سبد خرید (کاربران لاگین‌شده و مهمان)
- سفارش و پرداخت (پلاگینی/قابل‌تعویض)
- کد تخفیف و کوپن‌ها
- مدیریت موجودی و وضعیت سفارش
- پنل ادمین سفارشی‌شده
- جستجو و فیلتر (PostgreSQL Trigram/Full-Text)
- API عمومی (Django REST Framework)
- چندزبانه (i18n) و RTL-Friendly
- گزارش‌گیری پایه و وب‌هوک پرداخت
- آماده برای Celery/Redis (پردازش غیربلاکینگ ایمیل/فاکتور)
- Dockerfile و Compose برای توسعه/دیپلوی سریع

---

## تکنولوژی‌ها

- **Backend:** Django 5, Django REST Framework
- **DB:** PostgreSQL 14+
- **Cache/Queue (اختیاری):** Redis + Celery
- **Auth:** Django Allauth (اختیاری) یا auth پیش‌فرض
- **Search:** PostgreSQL Full-Text/Trigram
- **Payments:** درگاه قابل‌تعویض (نمونه: Zarinpal/IDPay/Stripe Sandbox)
- **Infra:** Docker, Gunicorn, Nginx
- **کیفیت کد:** Black, isort, Ruff, Pre-commit, Pytest

---

## پیش‌نیازها

- Python 3.11+
- PostgreSQL 14+
- (اختیاری) Redis 6+
- Node.js (فقط اگر فرانت سفارشی دارید)
- Git

---

## شروع سریع (لوکال، بدون Docker)

```bash
# 1) کلون
git clone https://github.com/<your-username>/myshop.git
cd myshop

# 2) ساخت محیط مجازی و نصب وابستگی‌ها
python -m venv .venv
source .venv/bin/activate  # در ویندوز: .venv\Scripts\activate
pip install -U pip
pip install -r requirements.txt

# 3) تنظیم متغیرها
cp .env.example .env

# 4) اعمال مایگریشن و ساخت سوپریوزر
python manage.py migrate
python manage.py createsuperuser

# 5) جمع‌آوری استاتیک‌ها (در صورت نیاز)
python manage.py collectstatic --noinput

# 6) اجرا
python manage.py runserver
