# ♻️ Recycle Network

A full-stack e-waste marketplace connecting buyers and sellers of recyclable materials (metal, paper, e-waste, etc.). Users can sign up, list or browse items, manage a cart, check out, and pay online — with automated email notifications along the way.

## Features

- 🔐 User authentication with JWT + hashed passwords (bcrypt)
- 🛒 Separate buyer and seller cart/checkout flows
- 💳 Payments via Razorpay
- 📧 Automated email notifications (Nodemailer)
- 👤 Profile management with selectable avatars
- 📍 Saved delivery addresses (add/edit/delete)
- 💬 Feedback collection system
- 🧮 Built-in recycling value calculator

## Tech Stack

**Backend:** Node.js, Express, MongoDB (Mongoose), JWT, bcrypt.js, Razorpay, Nodemailer
**Frontend:** HTML, CSS, vanilla JavaScript

## Getting Started

### Prerequisites
- Node.js (v16+)
- MongoDB running locally or a connection URI (e.g. MongoDB Atlas)
- A Razorpay account (test keys work fine for development)
- A Gmail account with an [App Password](https://support.google.com/accounts/answer/185833) for sending emails

### Setup

```bash
# Clone the repo
git clone <your-repo-url>
cd recycle-network

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# then fill in .env with your own values
```

### Run

```bash
npm start        # production
npm run dev       # development, with nodemon auto-reload
```

The app will be available at `http://localhost:5100` (or whatever `PORT` you set in `.env`).

## Project Structure

```
recycle-network/
├── server.js          # Express server & API routes
├── package.json
├── .env.example        # Template for required environment variables
└── allfiles/           # Frontend (HTML/CSS/JS) + static assets
```

## Notes

This project was built as a hands-on exercise in full-stack development — authentication, payment integration, and multi-role (buyer/seller) flows in a single app.
