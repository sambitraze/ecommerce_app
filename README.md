📦 E-Commerce App

Flutter + Directus + PostgreSQL + JWT Authentication

🚀 Overview

This is a full-stack E-Commerce mobile application built with:

Flutter (Frontend)

Directus (Headless CMS) (Backend)

PostgreSQL (Database)

JWT Authentication

The app supports:

User Login (JWT based)

First Login & Last Login tracking

Auto-login (token persistence)

Dynamic Product Fetching

Category Filtering

API-based Search

Secure Role-based Permissions

Image handling from Directus Assets

🏗 Architecture
Flutter App
   ↓
Directus REST API
   ↓
PostgreSQL Database

Authentication Flow:

Login → Receive JWT → Store Securely → 
Attach Bearer Token → Access Protected APIs
🛠 Tech Stack
Layer	Technology
Frontend	Flutter
Backend	Directus
Database	PostgreSQL
Auth	JWT
Storage	flutter_secure_storage
⚙️ Directus Setup
1️⃣ Install Directus
npx create-directus-project ecommerce
cd ecommerce
npx directus start
2️⃣ Database Configuration (.env)
DB_CLIENT=pg
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=ecommerce_directus
DB_USER=postgres
DB_PASSWORD=yourpassword

Server runs at:

http://0.0.0.0:8055

Admin Panel:

http://localhost:8055/admin
🗄 Database Schema
👤 directus_users (Extended)

Added custom fields:

Field	Type
first_login_at	datetime
last_login_at	datetime
🗂 Categories Collection
Field	Type
id	integer
name	string
is_active	boolean
📦 Products Collection
Field	Type
id	integer
name	string
description	text
price	decimal
discount_price	decimal
stock	integer
rating	decimal
image	File (UUID relation)
category	Many-to-One → categories
is_active	boolean
🔐 Role & Permissions (Customer Role)
Products

Read: Enabled

Filter:

{
  "is_active": {
    "_eq": true
  }
}
Categories

Read: Enabled

directus_users

Read:

{
  "id": {
    "_eq": "$CURRENT_USER"
  }
}

Update:

{
  "id": {
    "_eq": "$CURRENT_USER"
  }
}
🔑 Authentication Flow
1️⃣ Login
POST /auth/login

Response:

access_token
2️⃣ Store Token

Stored securely using:

flutter_secure_storage
3️⃣ Attach Token

All protected APIs use:

Authorization: Bearer <token>
4️⃣ Login Metadata Logic

After login:

GET /users/me

If first_login_at == null:

PATCH /users/me
{
  first_login_at: now,
  last_login_at: now
}

Else:

PATCH /users/me
{
  last_login_at: now
}
📡 APIs Used
Method	Endpoint
POST	/auth/login
GET	/users/me
PATCH	/users/me
GET	/items/products
GET	/items/categories
🔍 Features Implemented
✅ User Authentication (JWT)
✅ Auto Login (Token Persistence)
✅ First & Last Login Tracking
✅ Dynamic Product Fetching
✅ Category Filtering
✅ API-based Search
✅ Secure Asset Loading
✅ Logout with Token Clear
📱 Flutter Setup
flutter clean
flutter pub get
flutter run

Base URL for Android Emulator:

http://10.0.2.2:8055
🎥 Demo Flow (For Evaluation)

Start Directus

Login user

first_login_at updates

Logout

Login again → last_login_at updates

Add new product in Directus → appears in app

Filter by category

Search product

Restart app → Auto login works

🧠 Security Notes

JWT stored securely

Role-based access enforced

API filters restrict inactive products

User can only modify own profile

📌 Future Improvements

Cart System

Order Management

Payment Integration

Admin Dashboard

Pagination

Price Filtering

👨‍💻 Author

Aman Deep
B.Tech CSE (Full Stack & DevOps)
Dehradun, India

✅ Project Status

✔ Backend Integrated
✔ Authentication Complete
✔ Role Security Applied
✔ Production-ready API Usage
