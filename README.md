# Backend

## Deployment

Run `npm start` from this directory. Configure these environment variables in
Render (never commit their real values):

- `MONGODB_URI` — MongoDB connection string.
- `JWT_SECRET` — long, random signing key for authentication tokens.
- `FRONTEND_URL` — canonical frontend origin, for example
  `https://frontend-rivy65tn2-pawans-projects-c1485354.vercel.app`.
- `CORS_ORIGINS` — optional comma-separated additional allowed origins. The
  canonical frontend and `http://localhost:3000` are allowed by default.
- `PORT` — supplied by Render; defaults to `5000` for local development.

The API is served under `/api`. The frontend's `REACT_APP_API_URL` should point
to the full API base URL, including `/api`.
