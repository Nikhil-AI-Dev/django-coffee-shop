# ☕ Dearborn Coffee Shop – Django Web App

Welcome to the **Dearborn Coffee Shop**!  
A responsive, full-featured Django application for a modern coffee shop, deployed live using **Render**.

---

## 🌐 Live Demo

🔗 **Live App**: [https://coffee-shop-ycs6.onrender.com](https://coffee-shop-ycs6.onrender.com)

---

## 📌 Features

- 🛍️ Browse menu items (drinks, snacks, specials)
- 📦 Place orders and get email confirmation
- 🧾 PDF receipt generation using `xhtml2pdf`
- 🧠 Admin dashboard with revenue stats, order insights, and top-selling products
- 🧮 Category-based filtering, product stock management, and availability scheduling
- 📧 Contact form with email integration
- 🌍 Google Maps location (optional)
- 🗂 Export admin data (PDF/CSV)
- 🎨 Clean, user-friendly UI

---

## 🛠️ Tech Stack

- **Backend**: Django, Python
- **Frontend**: HTML5, CSS3, Bootstrap
- **Database**: SQLite (local), PostgreSQL (Render-ready)
- **Cloud**: Render (Deployment), Cloudinary (Media storage)
- **Email**: Gmail SMTP
- **PDF Generator**: xhtml2pdf
- **Charting**: Chart.js

---

## ⚙️ Setup Locally

1. Clone the repo:
   ```bash
   git clone https://github.com/yourusername/coffee-shop.git
   cd coffee-shop
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```
   On Windows (PowerShell):
   ```powershell
   .venv\Scripts\Activate.ps1
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Set required environment variables (example for local development):
   ```bash
   export DJANGO_SECRET_KEY="change-me"
   export DEBUG=True
   export ALLOWED_HOSTS="127.0.0.1,localhost"
   ```
5. Apply migrations and create a superuser:
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   ```
6. Run the development server:
   ```bash
   python manage.py runserver
   ```

---

## 🚀 Deployment Info (Render)

- Static files via WhiteNoise
- Media via Cloudinary
- Environment variables configured in Render Dashboard

---

## 📸 Screenshots

![Homepage](screenshots/homepage.png)  
![Dashboard](screenshots/dashboard.png)

---

## 📬 Contact

**Nikhil Ganji**  
📧 Email: ganjinikhil35@gmail.com  
🌐 Website: [dearborncoffee.com](https://coffee-shop-ycs6.onrender.com)  
🐙 GitHub: [Nikhil-AI-Dev](https://github.com/Nikhil-AI-Dev)

## License

This project is licensed under the [MIT License](LICENSE).
