# Car Doctor Server

Backend API for a car-service booking practice project. It serves a list of car services from MongoDB and lets a signed-in user create, view, update, and delete their service bookings (orders). A `/jwt` endpoint issues a JSON Web Token, and the bookings list is protected by JWT verification.

## Tech

- Node.js with Express
- MongoDB (official `mongodb` driver)
- JSON Web Tokens (`jsonwebtoken`) for auth
- `dotenv` for configuration, `cors` for cross-origin requests

## API endpoints

- `POST /jwt` — issue a token
- `GET /services` — list services
- `GET /services/:id` — one service
- `POST /order` — create a booking
- `GET /order` — list bookings (JWT required)
- `PATCH /order/:id` — update a booking
- `DELETE /order/:id` — delete a booking

## Run locally

```bash
npm install
```

Create a `.env` file with `DB_USER`, `DB_PASS`, and `SECRATE_KEY` (spelled as in the code), then:

```bash
npm start
```

The server listens on `PORT` from the environment, or 5000 by default.

## Note

This is an early learning/practice project, kept as-is to show progress. It is not production software.
