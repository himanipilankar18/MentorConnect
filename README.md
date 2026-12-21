# MentorConnect

MentorConnect is a web platform for academic mentorship and student collaboration. It helps people find relevant mentors, manage mentoring relationships, share knowledge, and record interactions that can support recommendations and institutional analytics.

## What the platform does

- Supports Institute Member and External accounts, with email verification and protected sessions.
- Lets users build profiles around their academic background, skills, interests, availability, and mentorship goals.
- Helps users discover mentors and request, manage, and end mentorship relationships.
- Provides discussions, posts, communities, groups, chat, and notifications for ongoing collaboration.
- Records structured mentorship interactions and uses profile information for mentor recommendations.

The application is under active development. Some older pages and flows remain for compatibility; see the [product requirements](./docs/PRD.md) for current scope and status.

## How it is structured

The application has two browser interfaces:

- **React/Vite frontend (`frontend/`)** provides the public landing experience.
- **Express-served pages (`public/`)** provide registration, login, dashboards, profiles, discussions, and the authenticated application.

Both use the Node.js backend. Express exposes the REST API, manages authentication and application logic, and serves the pages in `public/`. MongoDB stores users and application data. Socket.IO supports real-time features such as chat and online activity. Email delivery uses SMTP when configured.

Mentor recommendations use the JavaScript engine by default. An optional Python recommendation service is available in `recommender_python/`.

## Technology

- **Backend:** Node.js, Express, Mongoose, MongoDB
- **Authentication and security:** JWT, bcrypt, request validation, rate limiting, Helmet
- **Frontend:** React, Vite, and static HTML/CSS/JavaScript
- **Real time and email:** Socket.IO and Nodemailer
- **Optional recommendations:** Python service in `recommender_python/`

## Repository map

| Path | Contents |
| --- | --- |
| `server.js` | Express and Socket.IO entry point; API routes and static page serving |
| `routes/` | REST API route handlers |
| `models/` | MongoDB/Mongoose data models |
| `middleware/` | Authentication, validation, security, and error handling |
| `config/` | Database and application configuration |
| `realtime/` | Socket.IO server behavior |
| `public/` | Served application pages, browser scripts, and uploads |
| `frontend/` | React/Vite landing application |
| `recommender_model/` | JavaScript recommendation implementation |
| `recommender_python/` | Optional Python recommendation service and experiments |
| `scripts/` | Administrative, setup, and data utilities |
| `docs/` | API, architecture, product, and development documentation |
| `misc/` | Archived reports and earlier project materials |

## Run locally

### Requirements

- Node.js and npm
- MongoDB locally or a MongoDB Atlas connection
- SMTP credentials if you want to test email verification or password-reset emails

### Install dependencies

From the repository root:

```powershell
npm install
Set-Location frontend
npm install
Set-Location ..
```

### Configure the backend

Copy the example environment file in the repository root:

```powershell
Copy-Item .env.example .env
```

Then set at least:

```env
MONGODB_URI=mongodb://localhost:27017/mentorlink
JWT_SECRET=replace_with_a_long_random_secret
ALLOWED_DOMAINS=spit.ac.in
```

Use your own MongoDB connection and a strong, private JWT secret. Configure the `SMTP_*` settings in `.env` to enable email delivery. Do not commit `.env` or real credentials.

### Start the services

Start the backend from the repository root:

```powershell
npm start
```

The backend runs at `http://localhost:5000` by default. In another terminal, start the React/Vite landing application:

```powershell
npm run dev
```

Vite normally runs at `http://localhost:5173`. If the frontend needs a different backend address, set `VITE_API_URL` in `frontend/.env`, for example:

```env
VITE_API_URL=http://localhost:5000
```

The Express backend serves the authenticated pages from `public/`. The React/Vite app is a separate development server and is not mounted by Express.

Check backend availability at [`http://localhost:5000/api/health`](http://localhost:5000/api/health).

## Useful commands

| Command | Purpose |
| --- | --- |
| `npm start` | Start the backend |
| `npm run dev` | Start the Vite frontend |
| `npm run atlas:check` | Check MongoDB Atlas connectivity |
| `npm run admin:create-first` | Run the first-administrator setup script |
| `Set-Location frontend; npm run lint` | Lint the frontend |
| `Set-Location frontend; npm run build` | Build the frontend |

## Documentation

- [API documentation](./docs/API_DOCUMENTATION.md)
- [Architecture](./docs/architecture.md)
- [Product requirements and feature status](./docs/PRD.md)
- [Feature walkthroughs](./docs/features.md)
- [Documentation index](./docs/README.md)
- [Python recommendation service](./recommender_python/README.md)
