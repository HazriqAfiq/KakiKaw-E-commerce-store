# KakiKaw E-Commerce Store

**KakiKaw** is a fully functional, responsive e-commerce application designed for a seamless online shopping experience. Whether users are looking for the latest gear or everyday essentials, KakiKaw provides a secure and intuitive platform to browse, cart, and purchase products.

## 🚀 Features

### User Experience

* **Authentication:** Full registration, login, and password recovery functionality (via Django Allauth).
* **Product Browsing:** Filter products by category, price, and rating. Search functionality for quick discovery.
* **Shopping Bag:** Add/remove items and update quantities with real-time price calculations.
* **Secure Checkout:** Integrated with **Stripe** for secure, PCI-compliant credit card processing.
* **User Profiles:** Registered users can save delivery information and view their order history.

### Administrative Tools

* **Product Management:** Full CRUD (Create, Read, Update, Delete) functionality for store owners to manage inventory directly via the UI.
* **Newsletter:** Integration for marketing and user engagement.

## 🛠️ Tech Stack

* **Backend:** Python, Django
* **Frontend:** HTML5, CSS3, JavaScript, Bootstrap 4
* **Database:** PostgreSQL (Production), SQLite (Development)
* **Payments:** Stripe API
* **File Storage:** AWS S3 (Static and Media files)
* **Deployment:** Heroku

## 📦 Installation & Setup

To run this project locally, follow these steps:

### 1. Clone the Repository

```bash
git clone https://github.com/HazriqAfiq/KakiKaw-E-commerce-store.git
cd KakiKaw-E-commerce-store

```

### 2. Set up Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

```

### 3. Install Dependencies

```bash
pip install -r requirements.txt

```

### 4. Environment Variables

Create a `.env` file in the root directory and add your credentials:

```env
DEVELOPMENT=True
SECRET_KEY=your_django_secret_key
STRIPE_PUBLIC_KEY=your_stripe_public_key
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WH_SECRET=your_stripe_webhook_signing_secret
DATABASE_URL=your_postgres_url  # Optional for local SQLite

```

### 5. Initialize Database

```bash
python3 manage.py makemigrations
python3 manage.py migrate

```

### 6. Run the Application

```bash
python3 manage.py runserver

```

Access the site at `http://127.0.0.1:8000/`.

## 🧪 Testing

The project includes automated tests for various applications. Run them using:

```bash
python3 manage.py test

```

## 📸 Screenshots

*(Include images of your Home Page, Product Detail, and Mobile view here to showcase responsiveness)*

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

### 👤 Author

**Hazriq Afiq**

* GitHub: [@HazriqAfiq](https://www.google.com/search?q=https://github.com/HazriqAfiq)
* Project Link: [KakiKaw-E-commerce-store](https://www.google.com/search?q=https://github.com/HazriqAfiq/KakiKaw-E-commerce-store)