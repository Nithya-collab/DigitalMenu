Digital Menu Card — Next.js + Firebase

A simple QR-based digital menu system where customers can view the menu online, and admins can manage items securely.

1. Project Overview

This project implements a digital menu card where:

Anyone visiting the QR URL can view the menu (public, read-only).

An Admin can sign in and manage menu items (create / edit / delete).

Firebase Authentication is used for admin login.

Menu data is stored in Cloud Firestore and item images in Firebase Storage.

Built using Next.js for the frontend.

Customers can place orders on the web by entering their name.

Updates to the menu reflect instantly for all users.

2. Features

Public menu page accessible via QR code (no login required)

Admin dashboard protected by Firebase Authentication

Add / Edit / Delete menu items

Upload item images using Firebase Storage

Role-based access (only admins can modify data)

Optional: QR code generation for menu links

Customers can order items through the website

Real-time updates using Firestore

3. Tech Stack

Next.js

Firebase Authentication

Cloud Firestore

Firebase Storage

Optional: Firebase Admin SDK (for custom admin roles)

Recommended packages:

firebase (modular SDK)

qrcode or qrcode.react (for QR generation)

4. Quick Demo Flow

QR code points to:
https://your-domain.com/menu/<locationId>

Customer sees menu items, categories, images, and can place order.

Admin opens:
https://your-domain.com/admin

Admin signs in → can add, edit, or remove items.