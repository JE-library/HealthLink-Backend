# HealthLink Backend

REST API for HealthLink, a healthcare platform that connects patients with verified medical specialists. It supports three roles (patients, service providers and admins), appointment booking, lab services and in-app chat.

**API docs (Swagger):** served at `/api-docs` when the server is running.

## Features
- JWT authentication with role-based access control for users, providers and admins
- Providers register and are approved by an admin before they appear to patients
- Appointment booking and lab-service requests
- Provider profiles, availability and password management
- Patient and provider chat, with real-time delivery through Pusher
- Notifications, posts and an overview dashboard per role
- Image uploads with Multer and Cloudinary; email with Nodemailer
- Request validation with Joi and centralised error handling

## Tech stack
Node.js, Express 5, MongoDB with Mongoose, JWT, Joi, Pusher, Cloudinary, Nodemailer, Swagger

## Getting started
```bash
git clone https://github.com/JE-library/HealthLink-Backend.git
cd HealthLink-Backend
npm install
npm run dev     # development with nodemon
npm start       # production
```

Create a `.env` file in the project root:
```
PORT=
NODE_ENV=
MONGODB_URL=
JWT_SECRET_KEY=
SMTP_PASSWORD=
APP_ID=
APP_KEY=
APP_SECRET=
```
`APP_ID`, `APP_KEY` and `APP_SECRET` are the Pusher credentials. Cloudinary credentials are also required for image uploads.

## API overview
| Prefix | For |
|---|---|
| `/api/users` | Patients: register, profile, book appointments and lab services, chat |
| `/api/providers` | Service providers: register, profile, availability, appointments, chat |
| `/api/admin` | Admins: manage users, providers, posts; view appointments and overview |
| `/api` | Shared: login, notifications, public posts and providers |

## Project structure
```
config/        database and service configuration
controllers/   request handlers
middlewares/   auth, roles, uploads, error handling
models/        Mongoose schemas
routes/        route definitions per role
services/      business logic and integrations
validations/   Joi schemas
documentation/ Swagger setup
```

## Related
Frontend demo: https://healthlink01.netlify.app/