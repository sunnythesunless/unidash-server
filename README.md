# UniDash Server

Express backend API for the University Dashboard Management System.

## Tech Stack

- Node.js + Express 5
- TypeScript
- Drizzle ORM
- PostgreSQL (NeonDB)
- Better Auth
- Arcjet Security

## Setup

```bash
npm install
npm run db:migrate
npm run dev
```

## Environment Variables

Create `.env` file:
```env
DATABASE_URL=your_postgresql_url
ARCJET_KEY=your_arcjet_key
ARCJET_ENV=development
FRONTEND_URL=http://localhost:5173
BETTER_AUTH_SECRET=your_secret_min_32_chars
```

## Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start development server with hot reload |
| `npm run build` | Compile TypeScript |
| `npm run start` | Start production server |
| `npm run db:generate` | Generate database migrations |
| `npm run db:migrate` | Run database migrations |
| `npm run db:seed` | Seed database with sample data |

## API Routes

| Route | Description |
|-------|-------------|
| `/api/auth/*` | Authentication (Better Auth) |
| `/api/subjects` | Subject CRUD |
| `/api/classes` | Class CRUD |
| `/api/departments` | Department CRUD |
| `/api/users` | User management |
| `/api/enrollments` | Enrollment management |
| `/api/stats` | Dashboard statistics |

## Database Schema

- `user` - User accounts with roles
- `session` - Authentication sessions
- `account` - OAuth accounts
- `verification` - Email verification
- `departments` - Academic departments
- `subjects` - Course subjects
- `classes` - Class sections
- `enrollments` - Student-class relationships
