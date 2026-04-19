# my-agent-skills

## Available Skills

### scaffold-backend-with-auth

A Claude Code skill that generates a complete, production-ready **User Management + Authentication system** for Node.js/TypeScript backends.

---

## scaffold-backend-with-auth

### Overview

Scaffolds a full authentication and user management system as a startup setup. The skill generates production-grade code that mirrors actual patterns, conventions, and architectural decisions—not generic templates.

**Perfect for:**
- New backend projects needing auth + user management
- Express.js + TypeScript + Prisma stacks
- Teams wanting consistent auth implementation

### Features

✅ **Two auth strategies to choose from:**
- **Raw Auth** — Custom JWT + Prisma + bcrypt (full control)
- **Better Auth** — Production-ready auth library ([better-auth.com](https://better-auth.com/))

✅ **Complete module generation:**
- Auth endpoints (register, login, refresh, OTP, password reset, etc.)
- User management endpoints (profile, list, update, delete)
- RBAC-ready permission system
- Email OTP delivery
- Password hashing with bcrypt

✅ **Greenfield & existing project support:**
- Detects empty vs populated projects
- Generates only what's needed (bootstrap + modules or modules only)

✅ **Production patterns included:**
- Error handling via `ApiError` + `catchAsync()`
- Request validation with Zod
- Response formatting with `sendResponse()`
- JWT token management
- Rate limiting recommendations
- Security checklist

### Installation

#### Option 1: Use the symlink (recommended)

```bash
# Clone the repo
git clone https://github.com/dev-niloy/my-agent-skills.git

# Create symlink to ~/.claude/skills/
mkdir -p ~/.claude/skills
ln -s /path/to/my-agent-skills/skills/scaffold-backend-with-auth.md ~/.claude/skills/scaffold-backend-with-auth.md
```

#### Option 2: Copy to ~/.claude/skills/

```bash
mkdir -p ~/.claude/skills
cp skills/scaffold-backend-with-auth.md ~/.claude/skills/scaffold-backend-with-auth.md
```

### Usage

In Claude Code, use the skill when:
- Creating a new backend project
- Adding auth + user management to an existing project
- Setting up API authentication

**Example triggers:**
- "scaffold backend with auth"
- "create a new backend with authentication"
- "set up user management system"

### How It Works

**Step 1:** Choose auth strategy
- Raw Auth (custom JWT implementation)
- Better Auth (production auth library)

**Step 2:** Skill detects project state
- **Greenfield:** Generates complete bootstrap + auth modules
- **Existing:** Generates only Auth + User modules

**Step 3:** Get setup instructions
- File generation list
- Database migration steps
- Environment variable setup
- Next commands to run

### Tech Stack

**Default (Raw Auth):**
- Express.js
- TypeScript
- Prisma ORM
- PostgreSQL
- JWT (access + refresh tokens)
- bcrypt (password hashing)
- Zod (validation)

**Better Auth:**
- Same as above, but:
- Replaces custom JWT with Better Auth
- Better Auth manages DB schema via `npx auth migrate`
- Built-in session management & social providers

### Project Structure

After scaffolding, your project looks like:

```
src/
├── app/
│   ├── middlewares/
│   │   ├── auth.ts              # RBAC guard
│   │   ├── validateRequest.ts   # Zod validation
│   │   └── globalErrorHandler.ts
│   ├── modules/
│   │   ├── Auth/                # Auth endpoints
│   │   │   ├── controller.ts
│   │   │   ├── service.ts
│   │   │   ├── routes.ts
│   │   │   ├── validation.ts
│   │   │   └── interface.ts
│   │   └── User/                # User management
│   │       ├── controller.ts
│   │       ├── service.ts
│   │       ├── routes.ts
│   │       ├── validation.ts
│   │       └── interface.ts
│   ├── errors/
│   │   └── ApiError.ts
│   ├── routes/
│   │   └── index.ts
│   └── app.ts
├── config/
│   └── config.ts
├── constants/
│   └── permission.ts            # UserRole enum & RBAC
├── helpers/
│   ├── jwtHelpers.ts            # JWT utilities
│   ├── emailHelper.ts           # Email/OTP delivery
│   └── ...
├── shared/
│   ├── prisma.ts                # Prisma client
│   ├── catchAsync.ts            # Error wrapper
│   └── sendResponse.ts          # Response formatter
└── server.ts
```

### Auth Endpoints (Raw Auth)

```
POST   /api/auth/register-user      # Register new user
POST   /api/auth/login              # Login with email/password
POST   /api/auth/refresh-token      # Rotate refresh token
POST   /api/auth/send-otp           # Send OTP to email/phone
POST   /api/auth/verify-otp         # Verify OTP code
POST   /api/auth/forgot-password    # Request password reset
POST   /api/auth/reset-password/:email  # Confirm password reset
POST   /api/auth/change-password    # Authenticated password change
```

### User Endpoints

```
GET    /api/users/me                # Authenticated user profile
GET    /api/users                   # List users (admin only)
GET    /api/users/:id               # Get user by ID
PATCH  /api/users/:id               # Update user
DELETE /api/users/:id               # Soft delete user
```

### Better Auth Setup

If you choose **Better Auth**, the skill also handles:

```bash
npx auth init          # Interactive setup
npx auth migrate       # Apply auth DB schema
```

Plus integration with:
- `better-auth` npm package
- Optional: `npx auth mcp --claude-code` for MCP
- Optional: `npx skills add better-auth/skills` for Better Auth skill

### Documentation

- **SKILL.md** — Full skill implementation guide with both auth paths
- **[better-auth.com](https://better-auth.com/)** — Better Auth documentation
- **[Express.js](https://expressjs.com/)** — Framework docs
- **[Prisma](https://www.prisma.io/)** — ORM documentation

### Security Checklist

All generated code includes:
- ✅ Passwords never returned in API responses
- ✅ Refresh tokens stored hashed in database
- ✅ Soft delete guards (`isDeleted: false`)
- ✅ RBAC via `authGuard(...roles)`
- ✅ Input validation via Zod
- ✅ Error handling without info leaks
- ✅ Rate limiting recommendations

### Contributing

To improve this skill:
1. Fork the repo
2. Update `skills/scaffold-backend-with-auth.md`
3. Test the skill in Claude Code
4. Submit a PR

### License

MIT

### Support

Questions or issues? [Open an issue](https://github.com/dev-niloy/my-agent-skills/issues) on GitHub.
