# Safi Store - Premium E-Commerce Website

A complete, scalable, and responsive e-commerce web application built using Next.js (App Router), React, Tailwind CSS, and Firebase (Authentication, Firestore, Storage).

---

## Features

- **Storefront Home:** Hero slider, product highlight grids, categories navigation, and premium micro-interactions.
- **Catalog & Filtering:** Interactive shop page with real-time category selection, price range filters, search, and sorting.
- **Product Details:** Tabbed descriptions, multiple image galleries, rating indicators, low-stock warnings, and related items.
- **Shopping Cart:** Quantity adjustments, automatic line calculations, tax estimation, and dynamic shipping calculations.
- **Simulated Checkout:** Card authorization simulation, shipping addresses gathering, and stock decrement checks.
- **Authentication:** Credentials signup/signin with Firebase Auth, profile updating, and route protection.
- **Admin Dashboard:** Real-time revenue trackers, total sales, product CRUD control, stock levels, and order status updates.

---

## Setup & Run Instructions

### 1. Clone & Set Environment Keys
Make sure you have created your `.env.local` file. We have created a template `.env.example` as a guideline.

Your `.env.local` contains:
```env
NEXT_PUBLIC_FIREBASE_API_KEY=AIzaSyDqDVIXo50D7rtTploSCyGWQG0kbiszsmw
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=safistore-v3.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=safistore-v3
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=safistore-v3.firebasestorage.app
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=734794260459
NEXT_PUBLIC_FIREBASE_APP_ID=1:734794260459:web:f8ce2666973ee2e47c83ae
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=G-27GFC2K4NY
```

### 2. Install Dependencies
If you need to install packages again, run:
```bash
npm install
```

### 3. Run Development Server
To launch the website locally:
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

### 4. Database Seeding (Self-Service)
When you first load the home page:
1. If your Firestore database is empty, a banner with a **"Seed Mock Products"** button will appear in the Hero section.
2. Clicking it will automatically seed 7 beautiful premium items (watches, bags, furniture, electronics, etc.) into your Firestore `products` and `categories` collections.

---

## Creating the Initial Admin User

To gain access to the **Admin Dashboard** (`/admin`):
1. Navigate to the storefront and click **Sign In** (or go to `/register`).
2. Register a new customer account with your email and password.
3. Open your [Firebase Console](https://console.firebase.google.com/).
4. Navigate to **Firestore Database** -> **users** collection.
5. Find the document matching your user's UID (which was generated upon registration).
6. Edit or Add the field:
   - **Field:** `role`
   - **Type:** `string`
   - **Value:** `admin`
7. Click Save. Now, when you navigate to `/admin` or click the **Admin Panel** link in the navigation header, you will have complete admin access!
