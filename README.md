
# Placement Tracker

**Live demo:** https://placement-tracker-delta-ruby.vercel.app

> The backend runs on a free Render instance, so the first request after a period of inactivity can take about 30 seconds.

> The backend runs on a free Render instance, so the first request after a period of inactivity can take about 30 seconds to wake up.

A full-stack web application that helps students track job applications across every stage of the hiring process: Wishlist, Applied, Online Test, Interview, Offer and Rejected.

Built with a FastAPI backend, a React frontend and secure JWT authentication.

> **Status:** all core features are complete and deployed: authentication, applications API, analytics dashboard, pipeline board, automated tests and live deployment.

## Features

**Completed**
- User signup and login with bcrypt password hashing and JWT tokens
- Protected REST API where every user can only see and edit their own data
- Full CRUD for job applications (company, role, location, link, notes, status)
- Search by company or role, filter by status, and pagination
- Stage history: every status change is recorded, which powers the analytics
- React login and signup connected to the API, with token-based sessions
- Drag-and-drop pipeline board with Board and List views
- Analytics dashboard with summary cards and a chart of applications per stage
- 14 automated pytest tests covering authentication, CRUD, data isolation and analytics
- Secrets and database settings loaded from environment variables

**In progress**
- Live deployment (Neon, Render, Vercel)
- Edit form for notes, dates and job links

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI |
| Database / ORM | SQLite (development), SQLAlchemy |
| Authentication | JWT (PyJWT), bcrypt |
| Validation | Pydantic |
| Frontend | React (Vite), JavaScript, CSS |
| Version control | Git, GitHub |

## Project structure

```
Placement_Tracker/
├── backend/
│   ├── main.py            # app setup, CORS, signup/login/me routes
│   ├── auth.py            # password hashing, JWT, current-user dependency
│   ├── applications.py    # applications CRUD, search, filter, pagination
│   ├── models.py          # database tables
│   ├── schemas.py         # request and response models
│   └── database.py        # database connection
├── frontend/
│   └── src/
│       ├── App.jsx
│       ├── Login.jsx      # login and signup page
│       ├── api.js         # API helper that attaches the token
│       └── index.css
└── README.md
```

## Database design

- **users**: id, name, email, password_hash, created_at
- **applications**: id, user_id, company, role, job_link, location, status, applied_date, notes, created_at, updated_at
- **stage_history**: id, application_id, from_status, to_status, changed_at
- **reminders**: id, application_id, remind_at, message, is_sent

## API endpoints

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/signup` | Create an account | No |
| POST | `/login` | Get an access token | No |
| GET | `/me` | Current user details | Yes |
| POST | `/applications` | Add an application | Yes |
| GET | `/applications` | List applications (`status`, `search`, `skip`, `limit`) | Yes |
| GET | `/applications/{id}` | Get one application | Yes |
| PATCH | `/applications/{id}` | Update fields or change status | Yes |
| DELETE | `/applications/{id}` | Delete an application | Yes |

Interactive API docs are available at `http://127.0.0.1:8000/docs` when the backend is running.

## Getting started (Windows)

**Prerequisites:** Python 3.10+, Node.js (LTS) and Git.

**1. Clone the repository**
```
git clone <your-repository-url>
cd Placement_Tracker
```

**2. Run the backend**
```
cd backend
python -m venv venv
venv\Scripts\activate
pip install fastapi uvicorn sqlalchemy bcrypt pyjwt email-validator
uvicorn main:app --reload
```
The API runs at `http://127.0.0.1:8000`. The SQLite database file is created automatically on first run.

**3. Run the frontend** (in a second terminal)
```
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173` in your browser.

## Security notes

- Passwords are stored only as bcrypt hashes, never as plain text.
- Every application query is filtered by the logged-in user's id, so users cannot access each other's data.
- The JWT secret is read from the `SECRET_KEY` environment variable and is never committed to the repository.

## Screenshots

![Pipeline board and analytics](screenshots/board.png)




## Roadmap

- [x] Authentication (signup, login, JWT)
- [x] Applications API with search, filters and pagination
- [x] Stage history tracking
- [x] React login and signup
- [x] Applications list, add form, search and status change
- [x] Pipeline board
- [x] Analytics dashboard
- [ ] Email reminders
- [x] Automated tests  (pytest)
- [x] Deployment with PostgreSQL


   ## Running tests

   cd backend
   venv\Scripts\activate
   pytest -v


   
## Author

**Your Name**
Vaishnavi Maddipatla

