# Airbnb Clone — Full-Stack Property Booking Platform

**Sapphire IQ | Full Stack Developer Internship Project**

A full-stack accommodation discovery and booking application inspired by Airbnb. Guests can browse listings, view property locations on interactive maps, manage bookings, and submit reviews for eligible stays, while authorized hosts can publish and manage listings. The application is deployed with a React frontend on Vercel, a Node.js/Express API on Render, and a MongoDB Atlas database.

## Live Links

| Resource | URL |
| --- | --- |
| Live Application | https://airbnb-clone-hazel-one-99.vercel.app/ |
| Backend Health Check | https://airbnb-clone-api-mglh.onrender.com/api/health |
| Source Code | https://github.com/KalviinJoshua/airbnb-clone |

> Note: The backend runs on Render's free tier, so the first request after inactivity may experience a cold-start delay.

## Features

### Guest
- Account registration and login using JWT authentication and `bcryptjs` password hashing.
- Browse and search/filter property listings with images, location details, and nightly pricing.
- Interactive property maps powered by Leaflet, OpenStreetMap, and Nominatim geocoding.
- Create bookings with server-calculated totals and sequential overlap validation.
- View, update, and cancel personal bookings from **My Bookings**.
- Read listing reviews and submit reviews for eligible completed stays.
- Responsive layout across desktop and mobile viewports.

### Host
- Role-restricted **Host Dashboard** accessible after server-side host authorization.
- Create, edit, and delete listings owned by the host.

### Backend
- REST API built with Express and Mongoose.
- JWT authentication middleware, host role enforcement, and resource ownership checks.
- Startup environment validation (`validateEnv`), production CORS allowlist, 10 KB JSON payload limit, and error masking in production.
- Database-aware `/api/health` endpoint reporting uptime and MongoDB connection state.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 18, Vite 5, React Router 6, CSS |
| Maps | Leaflet 1.9.4, OpenStreetMap, Nominatim |
| Backend | Node.js, Express 4, REST API |
| Database | MongoDB Atlas, Mongoose 8 |
| Authentication & Security | jsonwebtoken, bcryptjs, cors, dotenv |
| Deployment | Vercel (frontend), Render (backend), MongoDB Atlas (database) |

## System Architecture

```mermaid
flowchart TD
    U[Guest / Host Browser] --> F[React + Vite Frontend<br/>Vercel]
    F -->|HTTPS REST requests| A[Node.js + Express API<br/>Render]
    A -->|Mongoose / TLS| D[(MongoDB Atlas)]
    A --> J[JWT authentication<br/>Role and ownership checks]
    F --> M[Leaflet + OpenStreetMap<br/>Nominatim geocoding]
```

**Booking flow:** An authenticated user selects dates on a listing page, the client sends a `POST /api/bookings` request, the API checks date availability and calculates the total, MongoDB stores the booking, and **My Bookings** displays the updated reservation.

## Project Structure

```text
airbnb-clone/
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   └── App.jsx
│   ├── .env.example
│   ├── package.json
│   └── vercel.json
├── server/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   └── routes/
│   ├── .env.example
│   ├── package.json
│   └── server.js
├── docs/
│   └── screenshots/
└── README.md
```

## API Reference

**Base URL:** `https://airbnb-clone-api-mglh.onrender.com/api`

Protected endpoints require the header `Authorization: Bearer <JWT>`.

| Method | Endpoint | Authentication | Description |
| --- | --- | --- | --- |
| `GET` | `/health` | Public | Returns API uptime and MongoDB connection status (`503` if disconnected) |
| `POST` | `/auth/register` | Public | Register a new user account |
| `POST` | `/auth/login` | Public | Authenticate user and return a JWT |
| `POST` | `/auth/upgrade-to-host` | JWT + Host secret/trusted email | Upgrade an authenticated account to host role |
| `GET` | `/listings` | Public | Retrieve property listings |
| `GET` | `/listings/:id` | Public | Retrieve details for a specific listing |
| `POST` | `/listings` | JWT + Host role | Create a new property listing |
| `PUT` | `/listings/:id` | JWT + Owning host | Update an owned listing |
| `DELETE` | `/listings/:id` | JWT + Owning host | Delete an owned listing |
| `GET` | `/bookings` | JWT | Retrieve bookings for the authenticated user |
| `GET` | `/bookings/:id` | JWT + Authorized user | Retrieve a specific booking |
| `POST` | `/bookings` | JWT | Create a new booking with server-calculated pricing |
| `PUT` | `/bookings/:id` | JWT + Authorized user | Update an existing booking |
| `DELETE` | `/bookings/:id` | JWT + Authorized user | Cancel/delete a booking |
| `GET` | `/reviews/listing/:listingId` | Public | Retrieve reviews for a listing |
| `GET` | `/reviews/:id` | Public | Retrieve a single review by ID |
| `POST` | `/reviews` | JWT + Eligible stay | Submit a review for a completed stay |
| `PUT` | `/reviews/:id` | JWT + Authorized user | Update a review |
| `DELETE` | `/reviews/:id` | JWT + Authorized user | Delete a review |

**Common status codes:** `401` (missing or invalid token), `403` (insufficient permissions), `404` (resource not found), `409` (overlapping booking dates).

## Getting Started

### Prerequisites
- Node.js (v22 recommended; production backend targets `22.16.0`)
- npm
- MongoDB Atlas cluster or local MongoDB instance
- Git

### 1. Clone the repository

```bash
git clone https://github.com/KalviinJoshua/airbnb-clone.git
cd airbnb-clone
```

### 2. Backend setup (`server`)

```bash
cd server
npm install
```

Copy `server/.env.example` to `server/.env`, fill in your values (see [Environment Variables](#environment-variables)), and start the development server:

```bash
npm run dev
```

The API runs on `http://localhost:5000`. Verify it at `http://localhost:5000/api/health`.

### 3. Frontend setup (`client`)

In a second terminal from the repository root:

```bash
cd client
npm install
```

Copy `client/.env.example` to `client/.env`, set `VITE_API_URL=http://localhost:5000/api`, and start the Vite dev server:

```bash
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`). To verify a production build locally:

```bash
npm run build
```

## Environment Variables

Never commit `.env` files or real credentials to version control.

### Backend (`server/.env`)

| Variable | Required | Description | Example |
| --- | --- | --- | --- |
| `PORT` | No | Server port (defaults to `5000`) | `5000` |
| `NODE_ENV` | No | Runtime mode (`development` or `production`) | `development` |
| `CORS_ORIGIN` | In prod | Comma-separated allowed frontend origins (no `*` in production) | `http://localhost:5173` |
| `MONGO_URI` | Yes | MongoDB connection string (`mongodb://` or `mongodb+srv://`) | `mongodb+srv://<user>:<pass>@cluster0.mongodb.net/<db>` |
| `JWT_SECRET` | Yes | Secret key for signing JWTs (32+ characters recommended) | `your_long_random_secret` |
| `JWT_EXPIRES_IN` | No | JWT expiration duration | `7d` |
| `HOST_REGISTRATION_SECRET` | For host elevation | Passcode required to upgrade an account to host | `your_host_passcode` |
| `TRUSTED_HOST_EMAILS` | No | Optional comma-separated list of pre-authorized host emails | `host@example.com` |

### Frontend (`client/.env`)

| Variable | Required | Description | Example |
| --- | --- | --- | --- |
| `VITE_API_URL` | Yes | Base URL of the backend API including `/api` | `http://localhost:5000/api` |

> **Security note:** Variables prefixed with `VITE_` are embedded into the client bundle and exposed to the browser. Never place secrets or database credentials in `client/.env`.

## Deployment

- **Frontend (Vercel):** Root directory set to `client`, framework preset **Vite**, build command `npm run build`, output directory `dist`. `VITE_API_URL` is set to `https://airbnb-clone-api-mglh.onrender.com/api`. `client/vercel.json` rewrites all routes to `/index.html` for client-side routing.
- **Backend (Render):** Root directory set to `server`, build command `npm install`, start command `npm start`, `NODE_VERSION=22.16.0`, `NODE_ENV=production`, `CORS_ORIGIN=https://airbnb-clone-hazel-one-99.vercel.app`, and health check path `/api/health`. Secrets (`MONGO_URI`, `JWT_SECRET`, `HOST_REGISTRATION_SECRET`) are configured in the Render dashboard.
- **Database (MongoDB Atlas):** Dedicated cluster with database user credentials and network access configured for the Render service.

## Screenshots

### 1. Explore Page
![Explore Page](docs/screenshots/explore.png)

### 2. Property Details
![Listing Details](docs/screenshots/listing-details.png)

### 3. Interactive Property Map
![Property Map](docs/screenshots/map.png)

### 4. My Bookings
![My Bookings](docs/screenshots/my-bookings.png)

### 5. Host Dashboard
![Host Dashboard](docs/screenshots/host-dashboard.png)

### 6. Create New Listing
![Create Listing](docs/screenshots/create-listing.png)

## Testing

No automated test suite is currently configured in this repository. The following **manual functional checks** were executed against the deployed application:

| Check | Result |
| --- | --- |
| Login and session persistence | Passed |
| Booking creation and display in My Bookings | Passed |
| Overlapping-date rejection (sequential requests) | Passed |
| Booking date update and cancellation | Passed |
| Map and property marker rendering | Passed |
| Rejection of reviews without an eligible completed stay | Passed |
| Host authorization and dashboard access | Passed |
| Host listing creation, editing, and deletion | Passed |
| Guest and unauthenticated route restrictions | Passed |
| Unauthenticated `/api/bookings` request returns `401` | Passed |
| API health check, listing retrieval, page refresh, and console checks | Passed |

## Known Limitations

- **Concurrent booking requests:** Sequential overlap checks are verified, but simultaneous requests for the same dates would benefit from an atomic/transactional reservation strategy to prevent race conditions.
- **Completed-stay review flow:** Ineligible review rejection was verified; submitting a review after a genuinely completed stay has not yet been tested end-to-end.
- **Automated testing:** API integration, component, and end-to-end tests (e.g., cross-account ownership/IDOR checks) are not yet automated.
- **Free-tier cold starts:** Render's free tier spins down after inactivity, causing an initial delay on the first request.

## Developer

**D Kalviin Joshua**  
Full Stack Developer Intern — Sapphire IQ  
B.Tech, Computer Science and Engineering, SRM Institute of Science and Technology  
GitHub: [@KalviinJoshua](https://github.com/KalviinJoshua)
