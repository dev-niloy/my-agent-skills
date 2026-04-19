---
name: scaffold-backend-with-auth
description: Use when the user wants to scaffold a new backend module, feature, or authentication system. Trigger on requests like "create a new module", "add user auth", "scaffold a CRUD module", "build an auth system", "generate a new feature module", or any request to create structured backend code. Also use proactively when the user describes building a new resource or entity from scratch.
---

# Scaffold Backend with Auth

## Overview

Generates a complete, production-ready User Management + Authentication system as a startup setup. The generated code mirrors actual patterns, folder structure, naming conventions, and architectural decisions — not a generic template.

## Project DNA

**Stack:** TypeScript + Express.js + Prisma ORM + PostgreSQL  
**Validation:** Zod schemas with `body:` wrapper, applied via `validateRequest()` middleware  
**RBAC:** `authGuard(...roles)` middleware — roles defined in `constants/permission.ts` as `UserRole` enum  
**Error handling:** `ApiError(statusCode, message)` + `catchAsync()` wrapper  
**Response format:** `sendResponse(res, { statusCode, success, message, meta?, data })`  
**Module structure:** `src/app/modules/<ModuleName>/` with 5 files: `controller.ts`, `service.ts`, `routes.ts`, `validation.ts`, `interface.ts`

---

## Step 1: Choose Auth Strategy

**Ask the user exactly this question before writing any code:**

> Which auth system do you want?
> 1. **Raw auth** — Custom JWT + Prisma + bcrypt (full control, no external auth library)
> 2. **Better Auth** — [better-auth.com](https://better-auth.com/) (production-ready auth library with built-in session management, social providers, and more)

Wait for their answer, then follow the matching path below.

---

## Step 2: Greenfield vs Existing Project

**Before generating any files, check if the project directory is empty.**

- **Existing project** — Generate only the Auth/ and User/ module files. Bootstrap already exists.
- **Greenfield (empty dir)** — Generate common bootstrap files first, then auth-specific files based on the chosen path (see per-path instructions below).

### Common Bootstrap (both paths)

- `package.json`, `tsconfig.json`, `.env.example`, `.gitignore`
- `src/config/config.ts`
- `src/constants/permission.ts`
- `src/shared/catchAsync.ts`, `sendResponse.ts`
- `src/app/errors/ApiError.ts`
- `src/helpers/emailHelper.ts`
- `src/app/middlewares/validateRequest.ts`, `globalErrorHandler.ts`
- `src/app/routes/index.ts`, `src/app.ts`, `src/server.ts`

---

## Path A: Raw Auth System

### Additional Greenfield Files (Raw Auth only)

- `prisma/schema.prisma` (User + RefreshToken models + Role enum)
- `src/shared/prisma.ts`
- `src/helpers/jwtHelpers.ts`
- `src/app/middlewares/auth.ts` (JWT-based `authGuard`)

**Raw Auth stack additions:**  
**Auth:** JWT (access + refresh tokens), tokens persisted in DB via `RefreshToken` model  
**Password hashing:** bcrypt

### Auth Endpoints — `src/app/modules/Auth/`

- `POST /api/auth/register-user` — registration with Zod validation
- `POST /api/auth/login` — JWT access + refresh token pair
- `POST /api/auth/refresh-token` — rotate refresh token
- `POST /api/auth/send-otp` — send OTP to email or phone
- `POST /api/auth/verify-otp` — verify OTP code
- `POST /api/auth/forgot-password` — password reset request (sends OTP)
- `POST /api/auth/reset-password/:email` — password reset confirmation (after OTP verified)
- `POST /api/auth/change-password` — authenticated password change

### User Management Endpoints — `src/app/modules/User/`

- `GET /api/users/me` — get authenticated user profile
- `GET /api/users` — paginated user list (admin only)
- `GET /api/users/:id` — get user by ID (admin only)
- `PATCH /api/users/:id` — update user profile
- `DELETE /api/users/:id` — soft delete (`isDeleted: true`)

### Key Patterns (Raw Auth)

1. **Token storage**: save refresh token via `saveRefreshTokenInDatabase(refreshToken)` utility
2. **Token generation**: use `generateUserTokens(user)` utility returning `{ accessToken, refreshToken }`
3. **Password hashing**: `bcrypt.hash(password, Number(config.bcrypt_salt_rounds))`
4. **OTP expiry**: use `addMinutes(new Date(), 5)` from `date-fns` — store `otp` + `otp_expires_at` on the user; on verify, check `otp_expires_at > new Date()` and clear both fields after success
5. **OTP delivery**: use `sendOTP()` helper for phone (SMS), `sendEmail()` util for email — accept either `phone` or `email` in the request body, never require both

### Security Checklist (Raw Auth)

- [ ] Passwords never returned in responses (use Prisma `select` to exclude)
- [ ] Refresh tokens stored hashed in DB with userId binding
- [ ] `isDeleted: false` guard on all user lookups
- [ ] Rate limiting on `/login`, `/forgot-password`, `/send-otp` (advise adding `express-rate-limit`)
- [ ] CORS configured via `CORS_OPTIONS` in `config/config.ts`

### .env.example (Raw Auth)

```env
# JWT
JWT_ACCESS_SECRET=your_access_secret_here
JWT_REFRESH_SECRET=your_refresh_secret_here
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

# BCrypt
BCRYPT_SALT_ROUNDS=12

# Email (nodemailer)
EMAIL_SENDER_HOST=smtp.gmail.com
EMAIL_SENDER_PORT=587
EMAIL_SENDER_USER=your@email.com
EMAIL_SENDER_PASS=your_app_password
EMAIL_SENDER_FROM="App Name <your@email.com>"

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/dbname
```

### Greenfield Setup Sequence (Raw Auth)

After generating all files, tell the user:

```bash
cp .env.example .env   # fill in values
npm install
npx prisma generate
npx prisma migrate dev --name init
npm run dev
```

---

## Path B: Better Auth

Better Auth ([better-auth.com](https://better-auth.com/)) is a production-ready authentication library. It manages its own DB schema — do **not** pre-generate Prisma User/RefreshToken models or custom JWT helpers. Let Better Auth own authentication entirely.

### Additional Greenfield Files (Better Auth only)

- `prisma/schema.prisma` — minimal schema (no User/RefreshToken models; Better Auth generates those via `npx auth migrate`)
- `src/shared/prisma.ts`

### Setup Steps

Execute these in order:

**1. Install Better Auth**
```bash
npm install better-auth
```
Use the existing database connection if one is configured — do not set up a new one.

**2. Initialize Better Auth**
```bash
npx auth init
```
This scaffolds `lib/auth.ts` interactively.

**3. Create `lib/auth.ts`** — call `betterAuth()` with:
- The existing database connection (or new SQLite/Postgres if none exists)
- `emailAndPassword` enabled
- Any social providers if OAuth credentials exist in env

```typescript
import { betterAuth } from "better-auth";
import { PrismaClient } from "@prisma/client";
import { prismaAdapter } from "better-auth/adapters/prisma";

const prisma = new PrismaClient();

export const auth = betterAuth({
  database: prismaAdapter(prisma, { provider: "postgresql" }),
  emailAndPassword: { enabled: true },
  // socialProviders: { github: { clientId: process.env.GITHUB_CLIENT_ID!, clientSecret: process.env.GITHUB_CLIENT_SECRET! } }
});
```

**4. Create `lib/auth-client.ts`** — use the correct framework import:
- React/Next.js: `"better-auth/react"`
- Vue: `"better-auth/vue"`
- Svelte: `"better-auth/svelte"`
- Vanilla/Express: `"better-auth/client"`

```typescript
import { createAuthClient } from "better-auth/client";
export const authClient = createAuthClient();
```

**5. Add the API route handler** — for Express:
```typescript
// in src/app.ts or src/app/routes/auth.ts
import { auth } from "../../lib/auth";
import { toNodeHandler } from "better-auth/node";

app.all("/api/auth/*", toNodeHandler(auth));
```

**6. Add `BETTER_AUTH_SECRET` to `.env`**
```env
BETTER_AUTH_SECRET=generate_a_32_plus_char_secret_here
DATABASE_URL=postgresql://user:password@localhost:5432/dbname
```

**7. Run migrations**
```bash
npx auth migrate
```

### User Management Endpoints (Better Auth)

Better Auth exposes built-in endpoints for session, user profile, and admin management. Wire the User module for any app-specific fields beyond what Better Auth provides:

- `GET /api/users/me` — proxy to Better Auth session or custom profile endpoint
- `GET /api/users` — paginated user list (admin only) — query DB directly via Prisma
- `PATCH /api/users/:id` — update app-specific user fields
- `DELETE /api/users/:id` — soft delete or call Better Auth's user deletion API

### Optional Tooling

- **MCP integration**: `npx auth mcp --claude-code`
- **Better Auth skill**: `npx skills add better-auth/skills`
- **Docs**: [better-auth.com/docs](https://better-auth.com/docs)

### Greenfield Setup Sequence (Better Auth)

After generating all files, tell the user:

```bash
cp .env.example .env   # fill in values including BETTER_AUTH_SECRET
npm install
npx auth init          # if not already done above
npx auth migrate       # applies Better Auth DB schema
npm run dev
```

---

## Reminders After Scaffolding

Always tell the user these steps after generating:

1. **Register routes** in `src/app/routes/index.ts`
2. **Run** `npm run dev` to verify no TypeScript errors
3. For Raw Auth: run `npx prisma migrate dev --name <migration_name>` after any schema changes
4. For Better Auth: run `npx auth migrate` after any auth config changes

## Common Mistakes to Avoid

- Don't use `res.json()` directly — always use `sendResponse()`
- Don't put DB logic in controllers — services only
- Don't forget `catchAsync()` wrapper on every controller method
- Don't return password field — always select-exclude it in Prisma queries
- Don't hardcode secrets — always use `config.*` references
- (Raw Auth only) Don't use raw `jwt.sign()` — use `jwtHelpers.generateToken()`
- (Better Auth) Don't manually create User/RefreshToken Prisma models — `npx auth migrate` handles the schema
