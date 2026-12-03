# ShipIR Backend

NestJS API for the Persian-first ShipIR maker community. It serves accounts, public maker profiles and their projects and posts, votes, build updates, feedback, help requests, and maker analytics. The web app lives in [build-community](https://github.com/nullxxnerd/build-community).

## Local setup

Use Node.js 22.12 or later and npm. For a fresh checkout:

```sh
npm ci
cp .env.example .env
npm run db:setup
npm run seed
npm run dev
```

The API defaults to port 4000. Set `APP_ORIGIN` to the exact URL serving the frontend. The local seed is optional and contains fictional data.

Run `npm test` for integration tests and `npm run build` to compile. `GET /health` checks database connectivity.

For production, set `DATABASE_URL` to PostgreSQL and run `npm run db:migrate`. Set the deployed frontend origin in `APP_ORIGIN` and enable secure session cookies for HTTPS. Build with the production database configuration before starting the compiled API. The [deployment guide](https://github.com/nullxxnerd/build-community/blob/main/docs/DEPLOYMENT.md) covers Caddy and backups.
