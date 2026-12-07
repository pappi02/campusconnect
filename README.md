# CampusConnect – Campus Marketplace & Delivery Platform

A full-stack marketplace for university campuses. Students buy from campus vendors, vendors manage their shops, and student riders deliver orders, all in one app with live maps, notifications and online payments.

## Features
**Customers**
- Browse products, view details, save favourites, and check out with a cart
- Pay online (Paystack) and track orders on a live map
- Account management, password reset and in-app notifications

**Vendors**
- Dashboard with sales analytics and charts
- Manage products, orders, customers and shop settings

**Delivery riders**
- Apply to deliver, then see available deliveries and accept orders
- Delivery history, schedule, earnings and settings

**Platform**
- REST API with JWT authentication (SimpleJWT) and social/email login (django-allauth)
- Real-time notifications with Django Channels
- Payment webhooks, an admin/analytics module and Postman/cURL collections for testing the API

## Tech stack
**Frontend:** React · Vite · React Router · UnoCSS · Leaflet maps · Chart.js · Axios · Firebase
**Backend:** Python · Django · Django REST Framework · SimpleJWT · django-allauth · Channels · Paystack

## Getting started
**Backend**
```bash
cd backend
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env     # database, PAYSTACK_SECRET_KEY, email settings
python manage.py migrate
python manage.py runserver
```
**Frontend**
```bash
cd frontend
npm install
# create .env with VITE_API_BASE_URL and Firebase keys (see FIREBASE_SETUP.md)
npm run dev
```
API endpoints are documented in `backend/api_endpoints.md`, with a ready-made `postman_collection.json`.

## Project structure
```
backend/
  campus_delivery/  settings, URLs, analytics and payment webhook
  userauth/ users/  authentication and profiles
  products/ orders/ delivery/ payment/ notifications/ core_admin/
frontend/
  src/pages/        customer, vendor and rider screens
```

## Author
**David Baraka Nyongesa** · [Portfolio](https://david-baraka.vercel.app) · daveeybaraka@gmail.com
