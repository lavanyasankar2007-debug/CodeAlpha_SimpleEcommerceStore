
# LAVENCART 🛍️
### Your World of Wonderful Finds

LAVENCART is a Django-based e-commerce web application that provides users with a convenient online shopping experience. It includes product browsing, category filtering, search, cart management, wishlist, user authentication, and order tracking.

## ✨ Features

- **User Authentication:** User registration, login, and logout.
- **Product Catalogue:** Browse products across multiple categories.
- **Search & Filter:** Search products and filter by category.
- **Shopping Cart:** Add products, update quantities, and remove items.
- **Wishlist:** Save and manage favourite products.
- **Checkout:** Enter delivery details and place orders.
- **Stock Management:** Automatically update product stock after successful orders.
- **My Account:** View and update profile information.
- **My Orders:** View order history and order details.
- **Product API Integration:** Import sample product data from DummyJSON.

## 🛠️ Technologies Used

- Python
- Django
- HTML
- CSS
- SQLite
- Requests
- DummyJSON API
- Git & GitHub

## 📂 Project Structure

```text
CodeAlpha_SimpleEcommerceStore/
│
├── ecommerce/
├── core/
├── catalog/
├── cart/
├── wishlist/
├── orders/
├── templates/
├── manage.py
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/lavanyasankar2007-debug/CodeAlpha_SimpleEcommerceStore.git
cd CodeAlpha_SimpleEcommerceStore
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the virtual environment

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Apply database migrations

```bash
python manage.py migrate
```

### 6. Run the development server

```bash
python manage.py runserver
```

Open the following URL in your browser:

http://127.0.0.1:8000/

## 🔗 API Integration

LAVENCART uses the DummyJSON Products API to import sample product information, including product names, descriptions, prices, categories, and images.

API: https://dummyjson.com/products

Imported prices are converted to INR using a demonstration conversion rate.

## 🔐 Security

- Django authentication for user accounts.
- CSRF protection for POST forms.
- Login protection for account and order pages.
- Users can access only their own order details.
- Server-side cart quantity and stock validation.

## 👩‍💻 Project Information

**Project Name:** LAVENCART  
**Internship:** CodeAlpha Full Stack Development Internship  
**Project Type:** E-Commerce Web Application  
**Status:** Development completed; tested locally.

---

*LAVENCART – Your World of Wonderful Finds.*
