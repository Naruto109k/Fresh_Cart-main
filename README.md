# 🛒 Fresh Cart

A modern, full-featured e-commerce web application built with **React** and **Vite**. Fresh Cart allows users to register, log in, browse products by brand, manage their cart, place orders, and add new products — all through a clean, responsive UI.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Screenshots](#screenshots)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [License](#license)

---

## Overview

Fresh Cart is a single-page e-commerce application that connects to a live REST API to fetch products, manage user sessions, and handle orders. It demonstrates real-world React patterns including protected routes, form validation, API integration, and state management.

### What This Project Is

- ✅ A fully functional e-commerce SPA built with React + Vite
- ✅ Demonstrates real-world API integration with Axios
- ✅ Form validation with Formik and Yup
- ✅ Protected routes with user authentication
- ✅ Responsive design with Bootstrap

---

## Screenshots

### Login
![Login Page](./Template/login.png)

### Register
![Register Page](./Template/register.png)

### Products
![Products Page](./Template/products.png)

### Brands
![Brands Page](./Template/brands.png)

### Orders
![Orders Page](./Template/orders.png)

### Add Product
![Add Product Page](./Template/add-product.png)

---

## Features

| Feature | Description |
|---|---|
| **User Authentication** | Register and login with email and password |
| **Form Validation** | Real-time validation using Formik and Yup |
| **Product Browsing** | Browse products with category, price, and rating info |
| **Brand Directory** | View all available brands with logos |
| **Cart Management** | Add products to cart and manage items |
| **Order History** | View all past orders with date and order ID |
| **Add Product** | Submit new products via a dedicated form |
| **Responsive Design** | Works seamlessly on desktop and mobile |
| **Loading States** | Spinners displayed during API calls |

---

## Technologies Used

| Technology | Purpose |
|---|---|
| **React 18** | UI component library |
| **Vite** | Fast build tool and dev server |
| **Axios** | HTTP client for REST API calls |
| **React Router DOM** | Client-side routing and navigation |
| **Formik** | Form state management |
| **Yup** | Schema-based form validation |
| **Bootstrap** | Responsive styling framework |
| **Font Awesome** | Icon library |
| **React Loader Spinner** | Loading indicators during data fetching |

---

## Getting Started

### Prerequisites

- **Node.js** v18 or higher
- **npm** v9 or higher

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Naruto109k/Fresh-Cart.git
   cd Fresh-Cart
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```

4. **Open your browser and navigate to:**
   ```
   http://localhost:5173
   ```

### Build for Production

```bash
npm run build
```

---

## Project Structure

```
Fresh-Cart/
│
├── public/                  # Static assets
├── src/
│   ├── components/          # Reusable UI components
│   ├── pages/               # Page-level components (Login, Register, Home, etc.)
│   ├── context/             # React context providers
│   ├── hooks/               # Custom React hooks
│   └── main.jsx             # App entry point
│
├── Template/                # Design templates and assets
├── index.html               # HTML entry point
├── vite.config.js           # Vite configuration
├── eslint.config.js         # ESLint configuration
└── package.json             # Project dependencies
```

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

*Built with ❤️ by [Nour Yehia](https://github.com/Naruto109k)*
