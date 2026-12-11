# Task Manager API

Multi-tenant task management backend built with NestJS, Prisma, PostgreSQL and Redis: companies, role-based access, tasks with checklists, files and comments, an activity feed and real-time notifications over WebSocket.

### Features

- 🔐 **Authentication & Authorization** - JWT-based authentication with role-based access control
- 🏢 **Company Management** - Multi-tenant company support
- 👥 **User Management** - User CRUD with role management (SUPERADMIN, ADMIN, MANAGER, USER)
- 📋 **Task Management** - Full CRUD operations for tasks
- ✅ **Checklists** - Task checklist items management
- 📎 **File Uploads** - File attachments for tasks
- 👨‍👩‍👧‍👦 **Groups** - Organize tasks into groups
- 🔍 **Filtering & Search** - Advanced filtering and search capabilities
- 💬 **Comments** - Task discussions and collaboration
- 📜 **Activity Feed** - Track all task changes and history
- 🔔 **Notifications** - Real-time notifications via WebSocket (Socket.io)
- 🔌 **WebSocket Support** - Real-time updates for notifications
- 📚 **Swagger Documentation** - Auto-generated API documentation

### Tech Stack

- **Framework**: NestJS 11
- **Language**: TypeScript 5.7
- **Database**: PostgreSQL with Prisma ORM
- **Cache**: Redis (ioredis)
- **Authentication**: JWT (passport-jwt)
- **File Upload**: Multer
- **WebSocket**: Socket.io for real-time notifications
- **Testing**: Jest
- **Package Manager**: pnpm

## Prerequisites

- Node.js >= 18
- PostgreSQL >= 14
- Redis >= 6
- pnpm >= 8

## Project Setup

### 1. Clone the repository

```bash
git clone https://github.com/khabibkhanov/Task-Manager.git
cd Task-Manager
```

### 2. Install dependencies

```bash
pnpm install
```

### 3. Environment Configuration

Copy `.env.example` to `.env` and configure:

```bash
cp .env.example .env
```

Edit `.env` with your configuration:

```env
PORT=8000
DATABASE_URL=postgresql://user:password@localhost:5432/task
JWT_SECRET=your-secret-key-change-in-production
REDIS_URL=redis://127.0.0.1:6379
```

### 4. Database Setup

```bash
# Generate Prisma Client
pnpm prisma:generate

# Run migrations
pnpm prisma:migrate:dev

# Or push schema (for development)
pnpm prisma:db-push
```

### 5. Start Redis

Make sure Redis is running on your system:

```bash
# macOS (with Homebrew)
brew services start redis

# Linux
sudo systemctl start redis

# Docker
docker run -d -p 6379:6379 redis:latest
```

### 6. Run the application

```bash
# Development mode
pnpm start:dev

# Production mode
pnpm start:prod
```

The API will be available at:
- **API**: http://localhost:8000/api
- **Swagger Docs**: http://localhost:8000/api/docs

## Available Scripts

```bash
# Development
pnpm start:dev          # Start in watch mode
pnpm start:debug        # Start in debug mode

# Production
pnpm build              # Build the project
pnpm start:prod         # Start production server

# Database
pnpm prisma:generate    # Generate Prisma Client
pnpm prisma:migrate:dev # Run migrations
pnpm prisma:db-push     # Push schema to database
pnpm prisma:studio      # Open Prisma Studio

# Testing
pnpm test               # Run unit tests
pnpm test:watch         # Run tests in watch mode
pnpm test:cov           # Run tests with coverage
pnpm test:e2e           # Run e2e tests

# Code Quality
pnpm lint               # Run ESLint
pnpm format             # Format code with Prettier
```

## API Documentation

Once the application is running, visit:
- **Swagger UI**: http://localhost:8000/api/docs

The API includes:
- Authentication endpoints (register, login)
- User management endpoints
- Company management endpoints
- Group management endpoints
- Task management endpoints (with checklists and file uploads)
- Comments endpoints - task discussions
- Activity feed endpoints - task history
- Notifications endpoints
- WebSocket - real-time notifications via Socket.io (`/notifications` namespace)

For WebSocket usage, see [WEBSOCKET.md](./WEBSOCKET.md).

## Project Structure

```
src/
├── auth/           # Authentication module
│   ├── decorators/ # Custom decorators
│   ├── dto/        # Data transfer objects
│   ├── guards/     # Auth guards
│   └── strategies/ # JWT strategy
├── companies/      # Company management
├── comments/       # Task comments module
├── activities/     # Activity feed module
├── notifications/  # Notifications module
├── files/          # File upload service
├── groups/         # Group management
├── prisma/         # Prisma service
├── redis/          # Redis service
├── tasks/          # Task management
└── users/          # User management
```

## Testing

Unit tests cover the services and controllers of the auth, users, companies, groups, tasks and files modules (about 95 test cases).

Run tests:

```bash
# All tests
pnpm test

# Watch mode
pnpm test:watch

# Coverage report
pnpm test:cov
```

## Role-Based Access Control

The system supports the following roles:

- **SUPERADMIN**: Full system access, can view all companies
- **ADMIN**: Company-level admin, manages users and company settings
- **MANAGER**: Can manage tasks and groups within company
- **USER**: Standard user, can create and manage own tasks

## License

[MIT](LICENSE)
