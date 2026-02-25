# LeetCode Clone (Full Stack)

A full-stack LeetCode clone built using modern web technologies.  
The platform allows users to solve coding problems, execute code securely, and enhance learning with AI-assisted features.

---

## 🚀 Features

- User authentication using JWT
- Secure session handling with Redis
- Online code execution using Judge0 API
- AI-assisted solution explanation and guidance (Gemini API)
- Problem creation and management
- Image upload support via Cloudinary
- Clean and responsive UI
- Scalable backend architecture

---

## 🛠 Tech Stack

**Frontend**
- React.js
- HTML, CSS

**Backend**
- Node.js
- Express.js

**Database**
- MongoDB
- Redis

**APIs & Services**
- Judge0 API (code execution)
- Gemini API (AI assistance)
- Cloudinary (media storage)
- JWT (authentication)

---

## 📁 Project Structure
```
Leetcode/
│
├── backend/
│ ├── config/
│ │ ├── db.js
│ │ ├── redis.js
│ │ ├── cloudinary.js
│ │
│ ├── controllers/
│ │ ├── authController.js
│ │ ├── problemController.js
│ │ ├── submissionController.js
│ │ ├── aiController.js
│ │
│ ├── middleware/
│ │ ├── authMiddleware.js
│ │
│ ├── models/
│ │ ├── User.js
│ │ ├── Problem.js
│ │ ├── Submission.js
│ │
│ ├── routes/
│ │ ├── authRoutes.js
│ │ ├── problemRoutes.js
│ │ ├── submissionRoutes.js
│ │ ├── aiRoutes.js
│ │
│ ├── services/
│ │ ├── judge0Service.js
│ │ ├── geminiService.js
│ │
│ ├── server.js
│ └── package.json
│
├── frontend/
│ ├── public/
│ ├── src/
│ │ ├── components/
│ │ ├── pages/
│ │ ├── services/
│ │ ├── context/
│ │ ├── App.js
│ │ └── index.js
│ └── package.json
│
└── README.md
```

## 🔐 Environment Variables

Create a `.env` file in the backend directory and add:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string

JWT_KEY=your_jwt_secret
REDIS_PASS=your_redis_password
JUDGE0_KEY=your_judge0_api_key
GEMINI_KEY=your_gemini_api_key

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```
## ▶️ Run the Project

### Backend
```
cd backend
npm install
npm start
```
### Frontend
```
cd frontend
npm install
npm start
```

---

## 🎯 Project Objective

This project demonstrates full-stack development by building a coding platform similar to LeetCode, integrating secure authentication, real-time code execution, caching, cloud media handling, and AI-powered learning assistance.

---

