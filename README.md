<div align="center">

# 🍔 UrbanEats

### Modern Food Ordering & Restaurant Management System

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)]()
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)]()
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)]()
[![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)]()
[![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)]()

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [User Interface](#-user-interface)
- [Admin Panel](#-admin-panel)
- [Database](#-database)
- [Screenshots](#-screenshots)

---

## 🎯 Overview

**UrbanEats** is a full-featured food ordering and restaurant management web application designed to provide a seamless experience for both customers and administrators. The platform offers an intuitive interface for browsing menus, placing orders, and managing restaurant operations.

### Key Highlights

- 🛒 **Real-time Shopping Cart** - Dynamic cart management with local storage persistence
- 🍕 **Interactive Menu System** - Browse and filter food items with ease
- 👤 **User Authentication** - Secure login and registration system
- ⭐ **Customer Reviews** - Rate and review your dining experience
- 📊 **Admin Dashboard** - Comprehensive management tools for restaurant operations
- 📱 **Responsive Design** - Optimized for all devices and screen sizes

---

## ✨ Features

### Customer Features

| Feature | Description |
|---------|-------------|
| **Browse Menu** | Explore a diverse range of food items with detailed descriptions and pricing |
| **Shopping Cart** | Add, remove, and modify items with real-time price calculations |
| **User Registration** | Create an account to track orders and save preferences |
| **Secure Login** | Protected authentication system for user accounts |
| **Checkout System** | Streamlined order placement with order summary |
| **Review System** | Share feedback and read reviews from other customers |

### Admin Features

| Feature | Description |
|---------|-------------|
| **Dashboard Analytics** | Real-time overview of orders, revenue, and system statistics |
| **Menu Management** | Add, edit, or remove menu items with image uploads |
| **Order Management** | Track and update order status in real-time |
| **Inventory Control** | Monitor stock levels and update availability |

---

## 🛠 Tech Stack

### Frontend
- **HTML5** - Semantic markup and structure
- **CSS3** - Custom styling and animations
- **JavaScript (ES6+)** - Dynamic functionality and interactivity
- **Bootstrap 5.3.2** - Responsive UI framework
- **Font Awesome 6.4.2** - Icon library
- **jQuery** - DOM manipulation and AJAX operations

### Backend
- **PHP** - Server-side processing and logic
- **SQL** - Database queries and management

### Storage
- **LocalStorage** - Client-side cart persistence
- **MySQL/Oracle Database** - Server-side data management

---

## 📁 Project Structure

```
UrbanEats/
│
├── 📄 index.html              # Homepage
├── 📄 menu.html               # Menu browsing page
├── 📄 cart.html               # Shopping cart
├── 📄 checkout.html           # Order checkout
├── 📄 login.html              # User login
├── 📄 register.html           # User registration
├── 📄 reviews.html            # Customer reviews
│
├── 📁 admin/                  # Admin panel
│   ├── index.html             # Admin dashboard
│   ├── menu.html              # Menu management
│   ├── orders.html            # Order management
│   ├── css/
│   │   └── admin.css          # Admin-specific styles
│   └── js/
│       ├── dashboard.js       # Dashboard functionality
│       ├── menu-manager.js    # Menu CRUD operations
│       └── orders-manager.js  # Order processing
│
├── 📁 css/
│   └── style.css              # Main stylesheet
│
├── 📁 js/
│   ├── main.js                # Core JavaScript
│   ├── menu.js                # Menu functionality
│   ├── cart.js                # Cart operations
│   └── reviews.js             # Review system
│
├── 📁 php/
│   └── register.php           # Registration backend
│
├── 📁 images/                 # Image assets
│
└── 📁 SQL Queries/            # Database scripts
    ├── urbaneats-test.sql     # Test data
    └── XE_System1.sql         # Schema definition
```

---

## 🚀 Getting Started

### Prerequisites

- **Web Server** (Apache/Nginx)
- **PHP** 7.4 or higher
- **MySQL** 5.7+ or **Oracle Database**
- Modern web browser (Chrome, Firefox, Safari, Edge)

### Installation

1. **Clone or Download the Project**
   ```bash
   git clone <repository-url>
   cd UrbanEats
   ```

2. **Set Up Database**
   ```bash
   # Import the SQL schema
   mysql -u username -p database_name < "SQL Queries/urbaneats-test.sql"
   ```

3. **Configure PHP Connection**
   - Update database credentials in PHP files
   - Ensure proper file permissions

4. **Start Your Web Server**
   ```bash
   # For local development
   php -S localhost:8000
   ```

5. **Access the Application**
   - Customer Interface: `http://localhost:8000/index.html`
   - Admin Panel: `http://localhost:8000/admin/index.html`

---

## 🎨 User Interface

### Customer Portal

The customer-facing interface provides a modern, intuitive experience:

- **Homepage** - Welcome section with featured items and promotions
- **Menu Page** - Grid-based menu display with category filtering
- **Cart System** - Real-time cart updates with quantity controls
- **Checkout** - Streamlined order placement process
- **Reviews** - Interactive review submission and display

### Navigation

Persistent navigation bar includes:
- 🏠 Home
- 🍽️ Menu
- ⭐ Reviews
- ℹ️ About
- 🛒 Cart (with item count badge)
- 👤 Login/Register

---

## 👨‍💼 Admin Panel

### Dashboard Overview

The admin dashboard provides comprehensive management tools:

```
┌─────────────────────────────────────────┐
│  📊 Dashboard Analytics                 │
├─────────────────────────────────────────┤
│  • Total Orders                         │
│  • Revenue Tracking                     │
│  • Active Menu Items                    │
│  • Customer Statistics                  │
└─────────────────────────────────────────┘
```

### Management Modules

1. **Menu Manager** (`admin/menu.html`)
   - Add new food items
   - Edit existing items
   - Upload product images
   - Manage pricing and availability

2. **Order Management** (`admin/orders.html`)
   - View all orders in real-time
   - Update order status
   - Track order history
   - Generate reports

---

## 💾 Database

### Schema Overview

The application uses a relational database with the following key tables:

- **Users** - Customer account information
- **Menu Items** - Food products and details
- **Orders** - Order records and status
- **Reviews** - Customer feedback and ratings
- **Admin** - Administrative user accounts

### SQL Files

- `urbaneats-test.sql` - Sample data for testing
- `XE_System1.sql` - Complete database schema

---

## 🎬 Screenshots

### Customer Interface

| Page | Description |
|------|-------------|
| Homepage | Landing page with hero section and featured items |
| Menu | Browse all available food items with filtering |
| Cart | Review selected items before checkout |
| Checkout | Complete order with delivery details |

### Admin Interface

| Panel | Description |
|-------|-------------|
| Dashboard | Analytics and key metrics overview |
| Menu Manager | CRUD operations for menu items |
| Orders | Real-time order tracking and management |

---

## 🔒 Security Features

- ✅ Input validation and sanitization
- ✅ SQL injection prevention
- ✅ Secure password handling
- ✅ Session management
- ✅ XSS protection

---

## 📱 Responsive Design

UrbanEats is fully responsive and optimized for:

- 💻 Desktop (1920px and above)
- 💻 Laptop (1366px - 1919px)
- 📱 Tablet (768px - 1365px)
- 📱 Mobile (320px - 767px)

---

## 🎯 Future Enhancements

- [ ] Payment gateway integration
- [ ] Real-time order tracking with notifications
- [ ] Mobile app development
- [ ] Advanced analytics and reporting
- [ ] Multi-language support
- [ ] Social media integration
- [ ] Email notifications
- [ ] Loyalty program

---

## 📄 License

This project is developed as part of an academic coursework for HNDSE 1st Semester, DM 2.

---

<div align="center">

### Made with ❤️ for food lovers

**UrbanEats** - Bringing delicious food to your doorstep

</div>
