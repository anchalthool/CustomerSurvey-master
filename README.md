# Customer Sentiment Analysis Web App

A full-stack web application for secure collection, management, and analysis of customer and employee survey responses. The system supports authentication, OTP-based email verification, survey distribution, and structured response storage, enabling clean data pipelines for analytics and experimentation.

---

## 🚀 Overview

This project implements an end-to-end survey and data collection platform designed to capture structured feedback in a secure and scalable manner. It includes:

* User registration and login with OTP-based email verification
* REST APIs for managing surveys, users, and responses
* Persistent storage of structured data in MongoDB
* React-based frontend for survey submission and authentication

The system can be extended for analytics dashboards, A/B testing workflows, or ML training pipelines.

---

## 🏗️ Architecture

**Frontend**

* React UI for login, verification, survey display, and submission

**Backend**

* Node.js + Express REST API
* Handles authentication, OTP workflows, survey management, and response ingestion

**Database (MongoDB)**

* `users` – registered users
* `customers` – customer metadata
* `EmployeeQuestion` – survey questionnaires
* `answers` – survey responses
* `Otp` – OTP records for verification

**Email Service**

* Nodemailer for sending OTP verification emails

---

## 🔁 Application Flow

1. User registers and logs in
2. System sends OTP to email for verification
3. Verified user accesses assigned surveys
4. User submits responses through the frontend
5. Backend validates and stores responses in MongoDB
6. Data is available for analytics, reporting, or ML pipelines

---

## 🛠️ Tech Stack

* **Backend:** Node.js, Express, REST APIs
* **Frontend:** React, JavaScript, CSS
* **Database:** MongoDB
* **Email & Auth:** Nodemailer, OTP verification
* **Utilities:** Axios, CORS

---

## 📦 Setup Instructions

### Prerequisites

* Node.js (v16 or higher)
* MongoDB (local instance or MongoDB Atlas)

---

### Backend Setup

```bash
cd backend
npm install
node main.js
```

Server runs on:

```
http://localhost:8000
```

---

### Frontend Setup

```bash
cd customersurvey
npm install
npm start
```

Frontend runs on:

```
http://localhost:3000
```

---

## 🔐 Key Features

* Secure authentication with OTP-based email verification
* Survey creation and management via REST APIs
* Structured response storage for clean downstream analytics
* Modular backend design for easy extension

---

## 📊 Use Cases

* Customer satisfaction and product feedback collection
* Employee engagement and internal surveys
* Data ingestion layer for analytics and experimentation
* Training dataset generation for NLP or sentiment analysis

---



