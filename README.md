# 🎁 Chinese Auction: Angular Client

> The front end of an online **Chinese auction (raffle)** platform: buyers browse gifts and buy tickets; admins manage gifts, donors, purchasers and run the lottery.

## ✨ Features
**For buyers**
- 🎁 Gift catalog with images and details
- 🛒 Shopping basket for raffle tickets
- 🔐 Registration and login

**For admins**
- ➕ Add, edit and delete gifts
- 🤝 Manage donors
- 👥 View purchasers per gift
- 🎰 Run the lottery and see the winners
- 💰 Total revenue report

## 🏗️ Structure
```
src/app/
├── components/     # gift-list, basket, donors, purchasers, add-gift, admin-navbar, auth/login & register
├── service/        # auth, gift, donor, lottery, purchasers, user (HTTP services)
├── models/         # Gift, Donor, Lottery, Purchasers, User, TotalRevenueDTO
└── app.routes.ts   # client-side routing
```
- **Standalone components** and Angular Router
- **Service layer** separating HTTP logic from the UI
- **Typed models** shared across the app
- **PrimeNG** components for tables, dialogs and forms

## 🔌 Back end
Works against a REST API for gifts, donors, purchases and the lottery.
The same domain is also implemented as a full microservices system: **[docker_project_AI](https://github.com/leahlevovitz/docker_project_AI)**.

## 🚀 Run locally
```bash
npm install
ng serve
```
Open **http://localhost:4200**.

## 💡 What I learned
- Keeping all HTTP calls in services and the domain types in `models/` keeps components focused on the UI, and made it clear what the back end has to provide when I later rebuilt it as microservices.
- Admin and buyer flows share the same data but need different screens and permissions, so routing and roles have to be planned before the components.

---
👩‍💻 Built by **Leah Levovitz** · [GitHub](https://github.com/leahlevovitz)
