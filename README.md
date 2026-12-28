# MedBook — Doctor Appointment Frontend

Next.js frontend for the [DoctorAppointmentService_Backend](https://github.com/0xfirewalldev/DoctorAppointmentService_Backend) Spring Boot API.

**Live site:** [doctor-appointment-service-frontend.vercel.app](https://doctor-appointment-service-frontend.vercel.app)

![MedBook landing page](public/screenshots/home.webp)

*The landing page of the live site.*

## What it does

- Patient sign-up and sign-in, plus doctor accounts
- Browse and search doctors by specialty
- Book an open time slot and see your appointments
- Doctor side: manage availability slots, appointments and profile

## Getting started

1. Start the backend (Spring Boot, default port `8080`).
2. Create a `.env.local` file. Set `BACKEND_URL` if the backend is not on `http://localhost:8080`:

   ```bash
   BACKEND_URL=http://localhost:8080
   ```

3. Install and run:

   ```bash
   npm install
   npm run dev
   ```

Open [http://localhost:3000](http://localhost:3000).

## How the API is reached

The browser calls same-origin `/api/v1/*`, and `next.config.ts` rewrites those requests to `BACKEND_URL` on the server. This avoids CORS issues. To call the backend directly from the browser, set `NEXT_PUBLIC_API_BASE_URL` (the backend must then allow your origin in its CORS config).

## Structure

- `app/(auth)` — login and registration
- `app/(patient)` — doctor browsing, booking, patient appointments
- `app/(doctor)` — doctor appointments, availability slots, profile
- `hooks/` — data-fetching hooks per resource
- `lib/` — API client, auth/token helpers, shared types, date helpers
- `components/` — shared UI (header/nav, toasts)
- `proxy.ts` — route protection and role-based redirects

## License

MIT — see [LICENSE](./LICENSE).
