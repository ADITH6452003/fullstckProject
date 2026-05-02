# EduClass — Simplified Google Classroom Clone

## Tech Stack
- **Frontend**: React + Vite + Tailwind CSS → deployed on **Vercel**
- **Backend**: Node.js + Express → deployed on **Render**
- **Database**: MongoDB Atlas (Mongoose)
- **Auth**: JWT + bcrypt

---

## Project Structure
```
fsd1/
├── client/          # React frontend (Vercel)
├── server/          # Express backend (Render)
├── render.yaml      # Render one-click config
└── README.md
```

---

## Local Development

### 1. Backend
```bash
cd server
npm install
# edit .env with your values
node index.js
# runs at http://localhost:5000
```

### 2. Frontend
```bash
cd client
npm install
# .env already set to http://localhost:5000/api
npm run dev
# runs at http://localhost:5173
```

---

## Deployment

### Backend → Render

1. Go to https://render.com → New → Web Service
2. Connect your GitHub repo
3. Set these values:
   - **Root Directory**: `server`
   - **Build Command**: `npm install`
   - **Start Command**: `node index.js`
4. Add Environment Variables in Render dashboard:
   ```
   MONGO_URI=mongodb+srv://...
   JWT_SECRET=any_long_random_string
   CLIENT_URL=https://your-app.vercel.app
   ```
5. Deploy — copy the Render URL (e.g. `https://educlass-backend.onrender.com`)

---

### Frontend → Vercel

1. Go to https://vercel.com → New Project
2. Connect your GitHub repo
3. Set these values:
   - **Root Directory**: `client`
   - **Framework Preset**: Vite
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
4. Add Environment Variable in Vercel dashboard:
   ```
   VITE_API_URL=https://your-render-backend.onrender.com/api
   ```
5. Deploy

---

### Final Step — Update CORS on Render

After Vercel gives you a URL, go back to Render → Environment Variables and update:
```
CLIENT_URL=https://your-actual-vercel-url.vercel.app
```
Then redeploy the backend.

---

## Environment Variables Reference

### server/.env (local)
```env
MONGO_URI=mongodb+srv://<user>:<pass>@cluster0.sjqo6gz.mongodb.net/classroom?retryWrites=true&w=majority&appName=Cluster0
JWT_SECRET=your_super_secret_jwt_key
PORT=5000
CLIENT_URL=http://localhost:5173
```

### client/.env (local)
```env
VITE_API_URL=http://localhost:5000/api
```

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
