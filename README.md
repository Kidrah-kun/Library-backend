# Library authentication API

An Express service for the [library account portal](https://github.com/Kidrah-kun/Library-frontend). Prisma maps the [user model](prisma/schema.prisma) to MySQL. The [authentication routes](routes/auth.js) handle password hashing and JWT issuance.

| Request | Input | Purpose |
| --- | --- | --- |
| `GET /health` | None | Check service availability |
| `POST /api/auth/signup` | `name`, `email`, `password` | Register a user with a unique email |
| `POST /api/auth/login` | `email`, `password` | Authenticate an existing user |

## Start the API

Use Node.js, npm and a dedicated MySQL development database. Provide the following variables in the API directory's local `.env` file. Keep the file out of version control.

| Variable | Value |
| --- | --- |
| `DATABASE_URL` | MySQL connection URL for the development database |
| `JWT_SECRET` | A private signing secret generated for this environment |
| `FRONTEND_ORIGIN` | `http://localhost:3000` for local development |
| `PORT` | `4000` by default |

```sh
npm ci
npm run prisma:generate
npm run prisma:migrate:deploy
npm run dev
```

Visit [the health endpoint](http://localhost:4000/health) to check that Express is running. Register a test user to verify the database connection.
