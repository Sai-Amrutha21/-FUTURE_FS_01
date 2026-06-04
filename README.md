# 🚀 Valisetti Sai Amrutha — Developer Portfolio

A full-stack personal portfolio website with a dynamic projects section, a blog, and a working contact form — built with HTML/CSS/JavaScript on the frontend and Node.js + Express + MongoDB on the backend.

---

## 📁 Project Structure

```
portfolio/
├── index.html        # Frontend — all sections, JS fetch logic, contact form
├── server.js         # Backend — Express API (projects, blog, contact)
├── package.json      # Node.js dependencies
├── .env              # Environment variables (not committed to git)
└── README.md
```

---

## ✨ Features

### Frontend (`index.html`)
- **Hero** — intro with animated code card
- **Skills** — categorised tech stack (Frontend, Backend, Database, DevOps)
- **Projects** — dynamically loaded from the API with skeleton loading; falls back to static cards if the server is offline
- **Blog** — posts fetched from the API; each card opens a full reading modal
- **Contact Form** — submits to the backend via `POST /api/contact`; shows inline success/error feedback
- **Responsive** — mobile-friendly with a hamburger nav menu
- **Fade-in animations** — scroll-triggered via Intersection Observer

### Backend (`server.js`)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/projects` | List all projects (sorted by order, then date) |
| GET | `/api/projects/:id` | Get a single project |
| POST | `/api/projects` | Create a project |
| PUT | `/api/projects/:id` | Update a project |
| DELETE | `/api/projects/:id` | Delete a project |
| POST | `/api/contact` | Save a contact form submission |
| GET | `/api/contact` | List all messages (admin) |
| GET | `/api/blog` | List all published blog posts |
| GET | `/api/blog/:slug` | Get a single post by slug |
| POST | `/api/blog` | Create a blog post |
| PUT | `/api/blog/:id` | Update a blog post |
| DELETE | `/api/blog/:id` | Delete a blog post |
| GET | `/api/health` | Health check |

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3, JavaScript (Vanilla) |
| Backend | Node.js, Express.js |
| Database | MongoDB (via Mongoose) |
| Fonts | Syne, DM Mono (Google Fonts) |
| Deployment | Vercel (frontend) / Render or Railway (backend) |

---

## ⚙️ Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) v18+
- A [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) cluster (or local MongoDB)

### 1. Clone the repository

```bash
git clone https://github.com/your-username/portfolio.git
cd portfolio
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up environment variables

Create a `.env` file in the project root:

```env
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/portfolio
PORT=5000
```

> ⚠️ Never commit your `.env` file. Add it to `.gitignore`.

### 4. Start the backend server

```bash
node server.js
# or with auto-reload:
npx nodemon server.js
```

The API will be available at `http://localhost:5000`.

### 5. Open the frontend

Open `index.html` directly in your browser, or serve it with a simple static server:

```bash
npx serve .
```

> Make sure the `API` constant at the top of the `<script>` in `index.html` points to your server:
> ```js
> const API = 'http://localhost:5000/api'; // development
> ```

---

## 🌐 Deployment

### Backend (Render / Railway)
1. Push your code to GitHub
2. Create a new Web Service on [Render](https://render.com) or [Railway](https://railway.app)
3. Set the `MONGO_URI` and `PORT` environment variables in the dashboard
4. Set the start command to `node server.js`

### Frontend (Vercel / Netlify)
1. Update the `API` constant in `index.html` to your deployed backend URL:
   ```js
   const API = 'https://your-backend.onrender.com/api';
   ```
2. Deploy the `index.html` file to [Vercel](https://vercel.com) or [Netlify](https://netlify.com)

---

## 📝 Adding Content

### Add a project via API

```bash
curl -X POST http://localhost:5000/api/projects \
  -H "Content-Type: application/json" \
  -d '{
    "title": "My New Project",
    "description": "A cool thing I built.",
    "stack": ["React", "Node.js", "MongoDB"],
    "githubUrl": "https://github.com/you/project",
    "liveUrl": "https://project.vercel.app",
    "featured": true,
    "order": 1
  }'
```

### Publish a blog post via API

```bash
curl -X POST http://localhost:5000/api/blog \
  -H "Content-Type: application/json" \
  -d '{
    "title": "What I learned this week",
    "slug": "what-i-learned-this-week",
    "excerpt": "A short summary shown on the card.",
    "content": "The full post content goes here...",
    "tags": ["Learning", "Node.js"],
    "published": true
  }'
```

---

## 🔒 .gitignore

Make sure your `.gitignore` includes:

```
node_modules/
.env
```

---

## 📬 Contact

**Valisetti Sai Amrutha**
- Email: valisettiamrutha@gmail.com
- LinkedIn: [linkedin.com/in/valisetti-sai-amrutha](https://www.linkedin.com/in/valisetti-sai-amrutha)

---

© 2026 Valisetti Sai Amrutha. Built with ❤️ and lots of `console.log()`.
