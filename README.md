# LuxeEstate - Premium Real Estate Platform

[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen?style=for-the-badge&logo=vercel)](https://luxe-estate-real-estate-website-fro.vercel.app/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github)](https://github.com/Mathiyarasan2102/LuxeEstate-RealEstate-Website.git)

**LuxeEstate** is a modern, full-stack real estate marketplace designed to connect buyers, sellers, and agents seamlessly. Built with high performance and user experience in mind, this platform features a sophisticated design, robust property management tools, and role-based access control.

> **Note:** This project was developed as a comprehensive **Internship Capstone Project**, demonstrating mastery of full-stack web development, state management, and scalable architecture.

---

## 📸 Screenshots

![LuxeEstate Home](frontend/public/screenshots/home_preview.png)

| Property Listings | Property Details |
| ----------------- | ---------------- |
| ![Listings](frontend/public/screenshots/listings.png) | ![Details](frontend/public/screenshots/details.png) |

---

## 🚀 Features

-   **Authentication & Authorization**
    -   Secure JWT-based authentication.
    -   Google OAuth integration.
    -   **Role-Based Access Control (RBAC):** Distinct dashboards for Buyers, Agents, and Admins.

-   **User Experience (UX)**
    -   Responsive, mobile-first design using **Tailwind CSS**.
    -   Smooth animations with **Framer Motion**.
    -   Real-time notifications (Bell icon with updates).

-   **Property Management**
    -   Advanced search and filtering (Price, Type, Location).
    -   Image galleries with lightboxes.
    -   Agent upload portal with status tracking (Pending/Approved).

-   **Interaction**
    -   Inquiry system for properties.
    -   Wishlist/Favorites functionality for buyers.

---

## 🛠️ Tech Stack

### Frontend
-   **Framework:** [React](https://reactjs.org/) (Vite)
-   **State Management:** [Redux Toolkit](https://redux-toolkit.js.org/) & RTK Query
-   **Styling:** [Tailwind CSS](https://tailwindcss.com/)
-   **Animations:** Framer Motion
-   **Icons:** Lucide React

### Backend
-   **Runtime:** [Node.js](https://nodejs.org/)
-   **Framework:** [Express.js](https://expressjs.com/)
-   **Database:** [MongoDB](https://www.mongodb.com/) (Mongoose)
-   **Authentication:** JWT & Google Auth Library
-   **Image Storage:** Cloudinary

---

## 🏁 Getting Started

Follow these steps to set up the project locally.

### 1. Clone the Repository
```bash
git clone https://github.com/Mathiyarasan2102/LuxeEstate-RealEstate-Website.git
cd LuxeEstate-RealEstate-Website
```

### 2. Backend Setup
Navigate to the backend folder and install dependencies:
```bash
cd backend
npm install
```

Create a `.env` file in the `backend/` directory:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_ACCESS_SECRET=your_access_secret
JWT_REFRESH_SECRET=your_refresh_secret
GOOGLE_CLIENT_ID=your_google_client_id
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
CLIENT_URL=http://localhost:5173
```

Start the server:
```bash
npm run dev
```

### 3. Frontend Setup
Open a new terminal tab. Navigate to the frontend folder and install dependencies:
```bash
cd frontend
npm install
```

Create a `.env` file in the `frontend/` directory:
```env
VITE_API_URL=http://localhost:5000
VITE_GOOGLE_CLIENT_ID=your_google_client_id (same as backend)
```

Start the React Client:
```bash
npm run dev
```

### 4. Seed Data (Optional)
To populate the database with sample users and properties:
```bash
cd backend
node scripts/seed.js
```

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

<p align="center">
  Developed with ❤️ by <a href="https://github.com/Mathiyarasan2102">Mathiyarasan P</a>
</p>
