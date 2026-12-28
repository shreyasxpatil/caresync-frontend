# CareSync Frontend

React + Vite + Tailwind CSS web client for the CareSync Hospital Management System, providing dedicated role-based panels for **Patients**, **Doctors**, and **Admins**.

Companion backend: [caresync-backend](https://github.com/shreyasxpatil/caresync-backend).

## Features

- **Authentication**: Email/password login and Google OAuth2 callback handling (`/auth/google/success`)
- **Patient Portal (`/patient`)**: Appointment booking, upcoming/past visits, digital prescriptions, and profile management
- **Doctor Portal (`/doctor`)**: Appointment management, patient directory, prescription issuance, and doctor profile
- **Admin Portal (`/admin`)**: Hospital overview metrics, doctor & patient management, appointment oversight, and contact messages
- **CareAI Assistant**: Floating hospital assistant integrated across panels

## Tech Stack

- React 18, React Router v7, Axios
- Tailwind CSS, Framer Motion, Lucide Icons
- Vite 8, ESLint

## Local Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Configure environment variables:

   ```bash
   cp .env.example .env
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

## Scripts

```bash
npm run dev      # Start Vite dev server
npm run build    # Build production bundle into dist/
npm run lint     # Run ESLint across src/
```
