# 💊 Online Medicine Shop

![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-MariaDB-4479A1?logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-AJAX-F7DF1E?logo=javascript&logoColor=black)
![XAMPP](https://img.shields.io/badge/Server-XAMPP-FB7A24?logo=xampp&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

A web-based **online medicine shop** built with PHP, MySQL, and JavaScript. The project covers the full shopping lifecycle: customer registration and login, medicine browsing and search, cart and checkout, order tracking, and an admin panel for managing medicines, categories, customers, and purchase requests.

The system is built as **four task modules**, each owned by a different team member and implementing a distinct part of the platform.

---

## 📖 Table of Contents

- [Modules at a Glance](#-modules-at-a-glance)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Module Setup Reference](#-module-setup-reference)
- [Database Design](#-database-design)
- [Project Structure](#-project-structure)
- [Known Limitations & Roadmap](#-known-limitations--roadmap)
- [Team](#-team)
- [License](#-license)

---

## 🧩 Modules at a Glance

| Task | Folder | Focus | Architecture |
|---|---|---|---|
| **Task 1** | `23-54967-3_Task1` | Authentication, profile, medicine & customer lookup | MVC-style (`model` / `view` / `control`), `mysqli` |
| **Task 2** | `23-54379-3_task2` | Admin panel: categories, medicines, customers, orders | MVC with front controller, PDO |
| **Task 3** | `23-54382-3.Task` | Cart management and checkout | MVC-style, `mysqli` |
| **Task 4** | `task4_medicine_shop` | Customer order history, tracking, reorder, invoice | MVC-style, `mysqli` |

---

## ✨ Features

### 🔐 Task 1: Authentication & Customer Management
- Customer **registration** with validation (required fields, minimum 8-character password)
- **Login** with role-based redirect (admin → admin home, customer → customer home)
- **Profile** view and update
- **AJAX medicine search** with category filter (JSON response)
- Admin **customer list** with delete

### 🛠️ Task 2: Admin Panel
- **Dashboard** with record counts, recent customers, and low-stock alerts
- **Category CRUD** with *Liquid / Solid* type
- **Medicine CRUD** with image upload (JPEG/PNG, max 2 MB, MIME-type checked)
- **Live search** (AJAX/JSON) for medicines (by name, category, type), customers, and orders (by status)
- **Customer** details, edit, and delete
- **Purchase request management:** Accept / Reject via AJAX + JSON
- **Accepted order history**
- Security: PDO prepared statements, CSRF tokens, output escaping, PHP + JavaScript validation
- Single entry point routing via `index.php?action=...`

### 🛒 Task 3: Cart & Checkout
- **AJAX cart controls:** increase, decrease, and remove items without a full reload
- **Checkout form** with validation (email, password, shipping address, medicine, quantity)
- **Payment methods:** Credit Card, bKash, Nagad, Cash on Delivery
- Orders are created with a **pending admin approval** status
- **Order confirmation page** with order ID, customer details, and invoice table

### 📦 Task 4: Orders, Tracking & Invoice
- Secure **login** using `password_hash` / `password_verify`
- **Order history** with AJAX search by order ID
- **Order details** with an order-tracking view and payment information
- **Cancel** pending orders
- **Reorder** a previous order (with stock availability check)
- **Printable invoice**
- **Medicine details** page

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | PHP (procedural + OOP, MVC pattern) |
| **Database** | MySQL / MariaDB |
| **DB access** | `mysqli` (Tasks 1, 3, 4) and PDO (Task 2) |
| **Frontend** | HTML5, CSS3, JavaScript |
| **Async requests** | AJAX via `XMLHttpRequest` (Tasks 1, 3, 4) and `fetch` (Task 2), JSON responses |
| **Sessions** | PHP sessions for authentication and order flow |
| **Local server** | XAMPP (Apache + MySQL) |

---

## 🚀 Getting Started

### Prerequisites

- [XAMPP](https://www.apachefriends.org/) (or any Apache + PHP + MySQL stack)
- PHP 8.0 or higher
- A web browser

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/online-medicine-shop-php.git

# 2. Copy the module you want to run into XAMPP's web root
#    (htdocs) and start Apache and MySQL from the XAMPP Control Panel
```

Each module is **independent**, with its own database setup. Follow the steps for the module you want to run below.

### Run a module

1. Start **Apache** and **MySQL** in XAMPP.
2. Open **phpMyAdmin** (`http://localhost/phpmyadmin`) and import the module's SQL file.
3. Copy the module folder into `htdocs`.
4. Open the module's URL in your browser.

> The database connection in each module defaults to `localhost`, user `root`, empty password. Adjust it if your MySQL setup differs.

---

## 📋 Module Setup Reference

| Module | Database | SQL file | Start URL |
|---|---|---|---|
| **Task 1** | `OnlineMedicineShop` | `23-54967-3_Task1/database.sql` | `http://localhost/23-54967-3_Task1/index.php` |
| **Task 2** | `online_medicine_shop` | `23-54379-3_task2/online_medicine_shop.sql` | `http://localhost/23-54379-3_task2/public/index.php` |
| **Task 3** | `OnlineMedicineShop` | *Not included (see [Known Limitations](#-known-limitations--roadmap))* | `http://localhost/23-54382-3.Task/view/registration.php` |
| **Task 4** | `medicine_shop` | `DB.sql` | `http://localhost/task4_medicine_shop/index.php` |

### Task 1 demo accounts

The SQL file seeds sample data for testing:

| Role | Email | Password |
|---|---|---|
| Admin | `admin@gmail.com` | `12345678` |
| Customer | `talha@gmail.com` | `12345678` |

### Task 2 demo mode

Task 2 runs **without login**. `config/auth.php` automatically creates a demo admin session so the admin panel can be demonstrated on its own. Replace it with the real Task 1 authentication when merging the modules.

### Task 4 first-time setup

`DB.sql` creates the tables but **does not include sample data**. To create test users:

1. Open `task4_medicine_shop/hash.php` in your browser to generate password hashes.
2. Insert users with the generated hashes:

```sql
INSERT INTO users (name, email, role, address, password_hash)
VALUES ('<name>', '<email>', 'customer', '<address>', '<generated-hash>');
```

3. Add some rows to `categories` and `medicines`, then log in.

---

## 🗄️ Database Design

Task 2 and Task 4 share a similar relational schema:

| Table | Purpose |
|---|---|
| `users` | Customers and admins (name, email, role, address, phone, password hash) |
| `categories` | Medicine categories (with Liquid / Solid type) |
| `medicines` | Name, price, vendor, category, description, image, stock availability |
| `cart` | Items a user has added to cart (unique per user and medicine) |
| `orders` | Order header: user, total, date, status, shipping address, payment method |
| `order_items` | Line items with quantity and unit price |
| `payments` | One payment record per order, with a unique transaction ID |

Foreign keys use `ON DELETE CASCADE` / `SET NULL` as appropriate, so deleting a user or medicine keeps the data consistent.

---

## 📂 Project Structure

```
online-medicine-shop-php/
└── Medicine Shop/
    ├── DB.sql                          # Task 4 database schema
    │
    ├── 23-54967-3_Task1/               # Authentication & customer management
    │   ├── index.php
    │   ├── database.sql
    │   ├── control/                    # login, registration, profile, search, delete
    │   ├── model/db.php
    │   ├── view/                       # login, register, home, profile, medicines, customers
    │   ├── ajax/myjs.js
    │   └── style/style.css
    │
    ├── 23-54379-3_task2/               # Admin panel (MVC + PDO)
    │   ├── public/                     # Front controller + assets
    │   ├── Control/                    # Category, Medicine, Customer, Order, Dashboard
    │   ├── Model/                      # Category, Medicine, Order, User, Dashboard
    │   ├── View/                       # categories, medicines, customers, orders, history
    │   ├── config/                     # database.php, auth.php
    │   └── online_medicine_shop.sql
    │
    ├── 23-54382-3.Task/                # Cart & checkout
    │   ├── control/                    # cart_action.php, checkout_control.php
    │   ├── model/db.php
    │   ├── view/                       # registration (checkout), submit (confirmation)
    │   ├── css/ and js/
    │
    └── task4_medicine_shop/            # Order history, tracking & invoice
        ├── index.php
        ├── hash.php                    # Password-hash generator for test users
        ├── control/                    # login, order, ajax, medicine
        ├── model/                      # db, order, cart, medicine
        ├── view/                       # login, order_history, order_details, invoice, medicine_details
        ├── css/ and js/
```

---

## 🗺️ Known Limitations & Roadmap

The four modules were developed separately and have **not yet been merged into one application**. Planned improvements:

- [ ] **Merge the modules** into a single app with one shared database and one authentication flow
- [ ] Add the **missing Task 3 SQL schema** (`customer`, `cart`, `orders`, `order_items`, `payments`)
- [ ] Replace string-built SQL queries in Tasks 1, 3, and 4 with **prepared statements** (Task 2 already uses them)
- [ ] **Hash passwords** in Task 1 and Task 3 (Task 4 already uses `password_hash`)
- [ ] Remove Task 2's **login bypass** and enforce real admin authorization
- [ ] Replace Task 3's hardcoded medicine dropdown with data loaded from the database
- [ ] Move database credentials into a shared **configuration file**
- [ ] Add **CSRF protection** and output escaping to Tasks 1, 3, and 4

---

## 👥 Team

| Task | Contributor |
|---|---|
| Task 1: Authentication & Customer Management | `<Name>` |
| Task 2: Admin Panel | `<Name>` |
| Task 3: Cart & Checkout | `<Name>` |
| Task 4: Orders, Tracking & Invoice | `<Name>` |

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.
