# Game Key Marketplace Implementation Plan

This document outlines the architecture and implementation details for the digital game key marketplace tailored for Russian users.

## Scope and Architecture

The application will be divided into two main parts running locally:
1. **Backend**: A Node.js application using Express and MongoDB (via Mongoose) providing a RESTful API.
2. **Frontend**: A React application built with Vite, utilizing vanilla CSS for a premium dark-themed design and React Router for navigation. 

### Core Technologies
*   **Database**: MongoDB (Local or Atlas)
*   **Backend**: Node.js, Express, Mongoose, JSON Web Tokens (JWT), bcrypt.
*   **Frontend**: React, Vite, React Router DOM, Context API (for cart/auth state).
*   **Styling**: Pure CSS with CSS Variables for a dark theme (`#121212`, `#1e1e1e`, accent colors like Epic/Steam styles).

## File Structure

The workspace will be set up at `C:\Users\User\.gemini\antigravity\scratch\game-key-market`.

```text
game-key-market/
├── backend/
│   ├── models/ (User.js, Game.js, Order.js)
│   ├── routes/ (auth.js, games.js, orders.js)
│   ├── middleware/ (authMiddleware.js, adminMiddleware.js)
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/ (Navbar, GameCard, Cart, etc.)
│   │   ├── pages/ (Catalog, ProductInfo, Login, AdminDashboard, etc.)
│   │   ├── context/ (AuthContext, CartContext)
│   │   ├── App.jsx
│   │   └── index.css
│   ├── package.json
│   └── vite.config.js
└── README.md
```

## Proposed Changes

### Backend APIs
*   **Auth**: 
    *   `POST /api/auth/register`
    *   `POST /api/auth/login` (Returns JWT, includes admin flag if applicable)
*   **Games**:
    *   `GET /api/games` (Supports search/filter query params)
    *   `GET /api/games/:id`
    *   `POST /api/games` (Admin only)
    *   `PUT /api/games/:id` (Admin only)
    *   `DELETE /api/games/:id` (Admin only)
*   **Orders**:
    *   `POST /api/orders` (User only - clears frontend cart and saves simple order record)

### Frontend Components & Pages
*   **Theme**: Dark background (`#0B0B0B`), card background (`#1A1A1A`), primary accent (`#0074E4` - Steam blue or `#313131` with neon highlights).
*   **Language**: Russian strings directly hardcoded in the UI components.
*   **Pages**:
    *   `Каталог` (Catalog / Home)
    *   `Страница Игры` (Game Details)
    *   `Корзина` (Cart & Checkout)
    *   `Вход / Регистрация` (Auth)
    *   `Панель Администратора` (Admin Dashboard)

## User Review Required
> [!IMPORTANT]
> A MongoDB connection is required for this to work. I will assume a standard local MongoDB instance (`mongodb://localhost:27017/game-keys`) or configure it as an environment variable in a `.env` file that the user can set up. 
> 
> No real payment gateways will be implemented, as per the rules. Checkout will be simulated by creating an order record and clearing the user's cart.

## Verification Plan
1. Start backend server (`node server.js`) and start frontend dev server (`npm run dev`).
2. Register an admin account and add game mock data via the Admin Dashboard.
3. Browse the frontend as a normal user/visitor, filter games, and view product pages.
4. Add items to cart and execute a mock checkout.
5. Verify stock levels update accordingly and orders show up in the database.
