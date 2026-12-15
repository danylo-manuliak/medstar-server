# Medstar — Backend

NestJS backend for Medstar, a web app where users register, confirm their email and fill in a personal profile (photo, gender, date of birth and body parameters) that the frontend uses for a 3D visualisation.

## Features

- **Registration and login**: passwords hashed with bcrypt, JWT access and refresh tokens, refresh tokens stored in MongoDB, logout
- **Email confirmation**: a 4-digit code is emailed through Gmail (Nodemailer + Google OAuth2) and can be sent again
- **Password change**
- **Profile setup**: photo upload (Multer), personal details (gender, date of birth, body parameters), with completion flags (`isPhotoLoaded`, `isDetailGiven`)
- **Static hosting**: uploaded photos are served from `/uploads`, and the built frontend from `/build`
- Validation with class-validator, custom logger

## Tech stack

NestJS · TypeScript · MongoDB (Mongoose) · JWT · bcrypt · Nodemailer · Google APIs · Multer · class-validator

## Data model

| Collection | Contents |
|---|---|
| `User` | email, password hash, full name, email confirmation state and code, link to identity |
| `UserIdentity` | photo and details flags, gender, date of birth, body parameters |
| `Authentication` | refresh token for each user |

## API

| Method | Route | Description |
|---|---|---|
| `POST` | `/auth/registration` | Register and send a confirmation code |
| `POST` | `/auth/confirm` | Confirm the email with the code |
| `POST` | `/auth/regenerete-code-email` | Send a new code |
| `POST` | `/auth/login` | Log in |
| `POST` | `/auth/logout` | Log out |
| `POST` | `/auth/add-photo` | Upload a profile photo |
| `POST` | `/auth/add-details` | Save profile details |
| `POST` | `/auth/change-password` | Change the password |
| `POST` | `/useridentity/get-identity` | Get the user's profile |

## Getting started

```bash
npm install
# create a .env file with the variables below
npm run start:dev
```

| Variable | Description |
|---|---|
| `MONGO_LINK` | MongoDB connection string |
| `JWT_SECRET` | JWT signing secret |
| `APP_PORT` | HTTP port |
| `APP_ENV` | Environment |
| `GMAIL_ADDRESS`, `APP_NAME`, `APP_PASSWORD` | Gmail sender settings |
