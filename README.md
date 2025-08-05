
# 📦 Bizlinker – Website & Mobile App

Bizlinker is a full-stack platform built to help users explore, review, and engage with local businesses, services, and events. It includes a web interface (React + Laravel) and a mobile app (React Native).

---

## 🛠️ Project Overview

- Website: [https://getbizlinker.site](https://getbizlinker.site)  
- Mobile App: React Native + Expo (APK or emulator)  
- Backend: Laravel 11 (PHP) with MySQL  
- Purpose: Real-world MVP for freelance, university, and open source use

---

## 🧩 Key Features

### 🌐 Website (ReactJS)
- Multi-step business, service & event applications
- Ratings & reviews
- Newsletter, FAQ, instructor onboarding
- Responsive UI with Tailwind CSS
- Admin-ready layout

### 📱 Mobile App (React Native)
- Business, event, and service browsing
- Review submission system
- Profile management
- React Native navigation + custom components

### 🔐 Backend (Laravel)
- Secure REST API
- Authentication
- File/image upload
- Role-based routing (user, business owner)

---

## 🔧 Tech Stack

| Layer        | Tech Used |
|--------------|-----------|
| Frontend Web | ReactJS + TailwindCSS |
| Mobile App   | React Native + Expo |
| Backend API  | Laravel 11 (PHP) |
| Database     | MySQL |
| Storage      | Local (uploads folder) |
| Hosting      | Vercel (Frontend), cPanel/VPS for Backend |

---

## 📁 Folder Structure

```
Bizlinker/
├── client/               # ReactJS frontend
│   ├── src/
│   ├── assets/
│   └── pages/
├── app/                  # React Native app
│   ├── components/
│   ├── screens/
│   └── api/
├── server/               # Laravel backend
│   ├── routes/
│   ├── app/
│   └── public/uploads/
└── README.md
```

---

## ⚙️ Installation

### ✅ Web App (ReactJS)
```bash
cd client
npm install
npm run dev
```

### ✅ Mobile App (React Native)
```bash
cd app
npm install
npx expo start
```
> Use Expo Go or Android Studio/iOS Simulator

### ✅ Backend (Laravel)
```bash
cd server
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

---

---

---

## 🤝 Contribution

1. Fork the repository
2. Create your branch: `git checkout -b feature/my-feature`
3. Commit: `git commit -m "Add feature"`
4. Push: `git push origin feature/my-feature`
5. Open a Pull Request

---
## 📝 License

This project is licensed under the **MIT License**.

```
MIT License

Copyright (c) 2025 Mohammed Nouaim EL Aakil 


```
