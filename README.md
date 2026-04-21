# EduClass — Simplified Google Classroom Clone

## Tech Stack
- **Frontend**: React + Vite + Tailwind CSS
- **Backend**: Node.js + Express
- **Database**: MongoDB Atlas (Mongoose)
- **Auth**: JWT + bcrypt

---

## Project Structure
```
fsd1/
├── client/          # React frontend
└── server/          # Express backend
```

---

## Setup Instructions

### 1. MongoDB Atlas
1. Go to [https://cloud.mongodb.com](https://cloud.mongodb.com) and create a free cluster
2. Create a database user and whitelist your IP (or use `0.0.0.0/0` for dev)
3. Copy the connection string (looks like `mongodb+srv://...`)

---

### 2. Backend Setup

```bash
cd server
```

Edit `.env` with your real values:
```env
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/classroom?retryWrites=true&w=majority
JWT_SECRET=any_long_random_string_here
PORT=5000
```

Install and run:
```bash
npm install
node index.js
```

Server runs at: `http://localhost:5000`

---

### 3. Frontend Setup

```bash
cd client
```

`.env` is already configured:
```env
VITE_API_URL=http://localhost:5000/api
```

Install and run:
```bash
npm install
npm run dev
```

Frontend runs at: `http://localhost:5173`

---

## Features

| Feature | Teacher | Student |
|---|---|---|
| Register / Login | ✅ | ✅ |
| Create Class | ✅ | ❌ |
| Join Class via Code | ❌ | ✅ |
| View Classes | ✅ | ✅ |
| Create Posts (Assignment/Material) | ✅ | ❌ |
| Delete Posts | ✅ | ❌ |
| View Posts | ✅ | ✅ |
| View Enrolled Students | ✅ | ✅ |

---

## API Reference

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/auth/register` | No | Register user |
| POST | `/api/auth/login` | No | Login user |
| GET | `/api/classes` | Yes | Get my classes |
| POST | `/api/classes` | Teacher | Create class |
| GET | `/api/classes/:id` | Yes | Get class details |
| POST | `/api/classes/join` | Student | Join via code |
| GET | `/api/posts/:classId` | Yes | Get posts |
| POST | `/api/posts/:classId` | Teacher | Create post |
| DELETE | `/api/posts/:classId/:postId` | Teacher | Delete post |
