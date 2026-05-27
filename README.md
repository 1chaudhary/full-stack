# ResistGuard – AMR Surveillance Platform

A MERN stack web application for Antimicrobial Resistance (AMR) surveillance. Lab technicians enter culture & susceptibility data, the system auto-classifies resistance using **CLSI M100** breakpoints, and researchers get real-time analytics dashboards.

## Features

- **CLSI M100 auto-classification** — S / I / R interpretation for 8 organisms × 19 antibiotics
- **Phenotype detection** — MDR, ESBL, MRSA, Carbapenem-resistant
- **Real-time dashboard** — Live stats, charts (Recharts), resistance trends
- **JWT authentication** — Role-based access (technician / researcher)

## Tech Stack

- **Frontend:** React 18, Vite, React Router, Recharts, Axios
- **Backend:** Node.js, Express, Mongoose, JWT, bcrypt
- **Database:** MongoDB

## Quick Start

### 1. Install

```bash
npm run install:all
```

### 2. Configure

Copy `backend/.env.example` → `backend/.env`:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/resistguard
JWT_SECRET=your-secret-key
CLIENT_URL=http://localhost:5173
```

### 3. Seed demo data

```bash
npm run seed
```

### 4. Run

```bash
# Terminal 1 — API
npm run dev:backend

# Terminal 2 — Frontend
npm run dev:frontend
```

Open **http://localhost:5173**

### Demo Accounts

| Role | Email | Password |
|------|-------|----------|
| Technician | `technician@resistguard.com` | `demo1234` |
| Researcher | `researcher@resistguard.com` | `demo1234` |

## Project Structure

```
resistguard/
├── backend/
│   ├── server.js             # Express app + all routes + auth middleware
│   ├── models/User.js        # User schema (bcrypt hashed passwords)
│   ├── models/Culture.js     # Culture + antibiotic results schema
│   ├── services/clsiM100.js  # CLSI M100 breakpoint engine
│   └── seed/seedData.js      # Demo data seeder
├── frontend/
│   └── src/
│       ├── App.jsx            # Router + protected routes
│       ├── api/client.js      # Axios client + API functions
│       ├── context/AuthContext.jsx
│       ├── components/Layout.jsx
│       └── pages/             # Login, Dashboard, Analytics, Cultures, Entry
└── package.json
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/login` | Authenticate |
| POST | `/api/auth/register` | Register user |
| GET | `/api/cultures` | List cultures (paginated) |
| POST | `/api/cultures` | Create culture (technician) |
| GET | `/api/cultures/reference` | Organisms & specimen types |
| GET | `/api/analytics/overview` | Dashboard summary |
| GET | `/api/analytics/resistance-by-antibiotic` | ABX resistance rates |
| GET | `/api/analytics/live-stats` | Real-time counters |

## License

MIT
