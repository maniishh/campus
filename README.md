# 🧭 Campus Compass

> A student-only hyperlocal discovery and community platform for college campuses.

**Built with:** MongoDB · Express.js · React (Vite) · Node.js · Tailwind CSS

---

## 📸 What is Campus Compass?

Campus Compass is a hyperlocal discovery app built *by students, for students*. It's not a generic maps or food app — it's designed specifically around:

- **Budget-conscious student life** (₹50–₹200 price filters)
- **Campus-specific needs** (late-night open, good for study, wifi, exam fuel)
- **Peer-driven trust** (verified student reviews, no paid placements)
- **College-bound communities** (each college has its own feed, trending, and reviews)

---

## ✨ Key Features

### 🏫 College-Based Ecosystem
- Students select their college on signup
- All content (places, reviews, posts) is college-scoped
- Trending is per-college, not global

### 🏷️ Smart Student Tags
Every place has tags like:
`₹50–100` · `Good for Study` · `WiFi Available` · `Late Night Open` · `Group Hangout` · `Exam Fuel` · `Power Outlets`

### 📣 Campus Feed (Community Hub)
- Post questions ("Best chai near gate?")
- Share tips, recommendations, alerts, events
- Link places to posts and replies
- Upvote + accept answers
- Anonymous posting option

### 🛡️ Trust System
- One review per user per place (enforced at DB level)
- Anonymous posting support
- Student Verified badge
- Report/flag system for places & reviews
- Helpful votes on reviews

### 🔍 Discovery System
- Filter by: budget, category, tags, rating
- Sort by: Trending, Top Rated, Most Reviewed, Newest
- Geospatial nearby search
- Full-text search
- Trending algorithm (based on weekly views + reviews + rating)

---

## 🗂️ Project Structure

```
campus-compass/
├── server/                     # Express.js API
│   ├── src/
│   │   ├── config/db.js        # MongoDB connection
│   │   ├── models/             # Mongoose schemas
│   │   │   ├── User.js
│   │   │   ├── College.js
│   │   │   ├── Place.js        # Geospatial + tags
│   │   │   ├── Review.js       # Duplicate prevention
│   │   │   ├── Post.js         # College feed posts
│   │   │   └── Comment.js
│   │   ├── controllers/        # Business logic
│   │   ├── routes/             # API routes
│   │   ├── middleware/         # Auth, validation, rate limit, error handler
│   │   └── seed/               # Sample data seeder
│   ├── server.js
│   └── package.json
│
└── client/                     # React + Vite frontend
    ├── src/
    │   ├── components/
    │   │   ├── layout/         # Navbar, Footer
    │   │   ├── auth/           # ProtectedRoute
    │   │   ├── place/          # PlaceCard, skeletons
    │   │   ├── review/         # ReviewCard, ReviewForm
    │   │   └── feed/           # PostCard, CreatePostForm, CommentSection
    │   ├── context/            # Auth, Toast, Theme contexts
    │   ├── pages/              # All page components
    │   ├── services/api.js     # Axios API client
    │   └── index.css           # Design system (CSS vars + components)
    └── package.json
```

---

## 🚀 Local Setup

### Prerequisites
- Node.js v18+
- MongoDB (local) or MongoDB Atlas URI

### 1. Clone & Install

```bash
git clone <repo-url>
cd campus-compass

# Install server dependencies
cd server && npm install

# Install client dependencies
cd ../client && npm install
```

### 2. Configure Environment

```bash
# Server
cd server
cp .env.example .env
# Edit .env — set your MONGODB_URI and JWT_SECRET
```

```bash
# Client (optional — proxy is configured in vite.config.js)
cd client
cp .env.example .env
```

### 3. Seed Database (Recommended)

```bash
cd server
npm run seed
```

This creates:
- 5 colleges (IIT Delhi, DU, JNU, Mumbai Univ, Anna Univ)
- 3 test users + 1 admin
- 5 sample places (IIT Delhi)
- Reviews and feed posts

**Test credentials:**
| Role    | Email                | Password      |
|---------|----------------------|---------------|
| Admin   | admin@campuscompass.in | Admin@123   |
| Student | arjun@iitd.ac.in     | Student@123   |
| Student | priya@iitd.ac.in     | Student@123   |

### 4. Run the App

**Terminal 1 — Backend:**
```bash
cd server
npm run dev
# API running at http://localhost:5000
```

**Terminal 2 — Frontend:**
```bash
cd client
npm run dev
# App running at http://localhost:5173
```

---

## 📡 API Reference

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new student |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/me` | Get current user |
| PUT | `/api/auth/profile` | Update profile |
| POST | `/api/auth/bookmark/:placeId` | Toggle bookmark |

### Places
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/places` | List places (filter, sort, search) |
| GET | `/api/places/:id` | Place details |
| GET | `/api/places/nearby` | Geo-proximity search |
| GET | `/api/places/trending/:collegeId` | Trending places |
| POST | `/api/places` | Add new place |
| DELETE | `/api/places/:id` | Remove place |
| POST | `/api/places/:id/report` | Report place |

### Reviews
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/reviews/place/:placeId` | Get reviews for place |
| POST | `/api/reviews/place/:placeId` | Create review (1 per user per place) |
| DELETE | `/api/reviews/:id` | Delete review |
| POST | `/api/reviews/:id/helpful` | Toggle helpful vote |

### Posts (Feed)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/posts/:collegeId` | Get college feed |
| POST | `/api/posts` | Create post |
| POST | `/api/posts/:id/upvote` | Toggle upvote |
| POST | `/api/posts/:postId/comments` | Add comment/reply |
| POST | `/api/posts/comments/:id/accept` | Accept as answer |

### Colleges
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/colleges` | List all colleges |
| GET | `/api/colleges/:id/stats` | College statistics |

---

## 🗄️ Database Schema Highlights

### Place (Geospatial + Trending)
```js
location: { type: 'Point', coordinates: [lng, lat] }  // 2dsphere index
tags: ['cheap-eats-50-100', 'wifi-available', ...]
trendingScore: Number  // Computed: weeklyViews + weeklyReviews + rating
```

### Review (Duplicate Prevention)
```js
// Compound unique index prevents duplicate reviews
{ user: 1, place: 1 }, { unique: true }
```

### Post + Comment (College Feed)
```js
linkedPlaces: [ObjectId]  // Places referenced in posts/replies
isAnonymous: Boolean      // Anonymous posting support
isAccepted: Boolean       // Accepted answer (like StackOverflow)
```

---

## 🎨 Design System

The UI uses a custom design system built on Tailwind CSS:

- **Typography:** Syne (display) + DM Sans (body)
- **Colors:** Primary (orange) + Campus (indigo/purple)
- **CSS Variables:** Light/dark mode via `--color-bg`, `--color-surface`, etc.
- **Components:** `.card`, `.btn-primary`, `.badge`, `.tag`, `.skeleton`, `.input`
- **Animations:** `animate-fade-in`, `animate-slide-up`, `animate-scale-in`, `animate-shimmer`

---

## 🔒 Security

- JWT authentication (7-day tokens)
- Password hashing with bcrypt (12 rounds)
- Rate limiting: 200 req/15min general, 10 req/15min auth
- Input validation via `express-validator`
- Helmet.js security headers
- CORS restricted to client origin
- Role-based access (student / admin)

---

## 🚢 Deployment

### Backend (Railway / Render)
```bash
# Set these environment variables:
MONGODB_URI=mongodb+srv://...
JWT_SECRET=<your-secret>
NODE_ENV=production
CLIENT_URL=https://your-frontend.vercel.app
```

### Frontend (Vercel)
```bash
# Build command:
npm run build

# Set env variable:
VITE_API_URL=https://your-backend.railway.app/api
```

---

## 🧠 Intelligent Features

### Trending Algorithm
```
trendingScore = (weeklyReviews × 10 + weeklyViews × 1 + rating × 5) × (1 + recencyFactor)
```
Recency factor decays over 30 days to ensure fresh content stays relevant.

### Geospatial Queries
Places use MongoDB's `2dsphere` index for `$near` queries. Default radius: 2km for nearby, 5km for search.

### Anonymous Posting
Users can post reviews, feed posts, and comments anonymously. Identity is preserved in DB but masked in API responses.

---

## 📝 License

MIT — Free for students, forever.

---

*Built for the student who just wants to know where the best chai is before their 8am exam. 🍵*
#   c a m p u s  
 