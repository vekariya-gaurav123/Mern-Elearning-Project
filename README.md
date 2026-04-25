# 🎓 MERN E-Learning Project

![Hero Image](screenshots/hero.png)

A comprehensive, full-stack E-Learning platform built with the MEAN stack (MongoDB, Express, Angular, Node.js). This platform provides a seamless experience for both students and instructors, featuring course management, secure payments, and interactive learning tools.

---

## ✨ Key Features

- **🔐 Secure Authentication**: User registration and login with JWT and bcrypt password hashing.
- **📚 Course Management**: Browse, search, and view detailed course descriptions.
- **💳 Payment Integration**: Secure course purchases integrated with **Razorpay**.
- **📁 File Uploads**: Support for uploading course materials and profile pictures using **Multer**.
- **📧 Email Notifications**: Automated emails for registration and password recovery via **Nodemailer**.
- **📊 Interactive Dashboard**: Student and admin dashboards with progress tracking using **Chart.js**.
- **🔍 Advanced Search**: Filter courses by category, price, or rating.

---

## 🛠️ Technology Stack

### Frontend
- **Angular 21**: Modern framework for building responsive SPAs.
- **Chart.js**: For visual data representation.
- **Vanilla CSS**: Custom, premium styling for a unique look and feel.

### Backend
- **Node.js & Express**: High-performance server-side environment.
- **MongoDB & Mongoose**: Flexible NoSQL database and elegant object modeling.
- **JWT**: Secure token-based authentication.
- **Razorpay**: Reliable payment gateway integration.

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+)
- MongoDB (Local or Atlas)
- Angular CLI (`npm install -g @angular/cli`)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/vekariya-gaurav123/Mern-Elearning-Project.git
   cd Mern-Elearning-Project
   ```

2. **Server Setup**
   ```bash
   cd Mern-Elearning-main/server
   npm install
   ```
   Create a `.env` file in the `server` directory and add your credentials (refer to `.env.example`).

3. **Frontend Setup**
   ```bash
   cd ../angular-frontend
   npm install
   ```

### Running the Project

1. **Start the Server**
   ```bash
   cd Mern-Elearning-main/server
   npm run dev
   ```

2. **Start the Frontend**
   ```bash
   cd Mern-Elearning-main/angular-frontend
   npm start
   ```
   The application will be available at `http://localhost:4200`.

---

## 📸 Screenshots

*(Add your screenshots here)*

---

## 📝 License

This project is licensed under the ISC License.

---

<p align="center">Made with ❤️ by <a href="https://github.com/vekariya-gaurav123">Gaurav Vekariya</a></p>
