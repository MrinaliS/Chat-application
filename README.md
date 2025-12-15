# Real-Time Chat Application (Full-Stack MERN)

## Overview

A full-stack real-time chat application built using the MERN stack. The application supports secure user authentication, one-on-one real-time messaging, online/offline user presence, unread message notifications, and media sharing. It is designed with scalability and security in mind and deployed for public use.

---

## Tech Stack

### Frontend

* React (Vite)
* Tailwind CSS
* Axios

### Backend

* Node.js
* Express.js
* MongoDB
* Socket.io
* JWT (JSON Web Tokens)
* Bcrypt
* Cloudinary

### Deployment

* Vercel

---

## Features

* User authentication with JWT and password hashing using Bcrypt
* Real-time one-to-one messaging using Socket.io
* Online and offline user presence indicators
* Unread message notifications
* Media and image uploads via Cloudinary
* Responsive UI built with Tailwind CSS
* Secure API communication using protected routes

---

## Installation & Setup

### Prerequisites

* Node.js (v18 or later recommended)
* MongoDB (local or cloud instance)
* Cloudinary account

---

### Clone the Repository

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

---

### Backend Setup

```bash
cd server
npm install
```

Create a `.env` file in the `server` directory and add:

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Run the backend server:

```bash
npm run dev
```

---

### Frontend Setup

```bash
cd client
npm install
npm run dev
```

The application will be available at:

```
http://localhost:5173
```

---

## Deployment

* Frontend and backend are deployed on **Vercel**
* Environment variables are securely managed via Vercel dashboard

---

## Project Structure

```
chat-application/
│
├── client/        # React frontend
├── server/        # Node.js backend
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   ├── middleware/
│   └── index.js
│
├── README.md
└── .gitignore
```

---

## Security Considerations

* Passwords are hashed using Bcrypt
* JWT-based authentication for protected routes
* Sensitive credentials are stored in environment variables

---

## Future Enhancements

* Group chat support
* Message search and filtering
* Read receipts
* Typing indicators
* Push notifications

---

## Author

**Mrinali Sahu**

---

## License

This project is for educational and portfolio purposes.
