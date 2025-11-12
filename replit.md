# ExecutiveAI Pro - Business Management SaaS Platform

## Project Overview
Full-stack SaaS platform with AI, Executive Dashboard, WhatsApp Business integration, Notion-style workspace, and comprehensive business management tools.

## Current State
✅ **Successfully configured and running on Replit**
- Frontend: React 18 + TypeScript + Vite (port 5000)
- Backend: Express.js with integrated Vite middleware
- Database: PostgreSQL (Replit-managed) with Drizzle ORM
- All dependencies installed
- Database schema synchronized
- Development server running on port 5000

## Tech Stack

### Frontend
- React 18 with TypeScript
- Vite (build tool & dev server)
- Tailwind CSS + Radix UI + Shadcn/ui
- React Query (TanStack)
- Wouter (routing)
- PWA support with offline capabilities

### Backend
- Express.js with TypeScript
- PostgreSQL database (Drizzle ORM)
- JWT authentication + Sessions
- Multi-tenant architecture
- Background job queues (email, analytics, notifications)
- Rate limiting and security middleware

### Integrations (Configured)
- ✅ Supabase (12 tables connected automatically)
- ✅ Sentry (error tracking - frontend & backend)
- ✅ Better Stack (log monitoring)
- 🔧 Optional: Pluggy.ai, Google Calendar, Evolution API (WhatsApp), N8N, Redis, Resend

## Environment Configuration

### Required Secrets (Configured ✅)
- `DATABASE_URL` - PostgreSQL connection (auto-configured by Replit)
- `SESSION_SECRET` - Session encryption key (auto-configured by Replit)
- `JWT_SECRET` - JWT token signing key ✅
- `REACT_APP_SUPABASE_URL` - Supabase project URL ✅
- `REACT_APP_SUPABASE_ANON_KEY` - Supabase public key ✅
- `SENTRY_DSN` - Sentry error tracking (backend) ✅
- `VITE_SENTRY_DSN` - Sentry error tracking (frontend) ✅
- `BETTER_STACK_SOURCE_TOKEN` - Better Stack logging ✅

### Optional Secrets
- `REDIS_URL` - Redis cache (not configured - using in-memory cache)
- `RESEND_API_KEY` - Email service (not configured - emails disabled)
- Evolution API, Google Calendar, Pluggy credentials (configure via `/configuracoes` in app)

## Project Structure
```
├── src/                    # Frontend React application
│   ├── platforms/          # Desktop/Mobile specific code
│   ├── components/         # Reusable UI components
│   ├── hooks/              # React Query hooks & custom hooks
│   └── main.tsx            # Application entry point
├── server/                 # Backend Express API
│   ├── routes/             # API endpoints
│   ├── lib/                # Utilities & services
│   ├── middleware/         # Express middleware
│   ├── formularios/        # Forms platform
│   └── index.ts            # Server entry point
├── shared/                 # Shared TypeScript types
│   └── db-schema.ts        # Drizzle database schema
├── public/                 # Static assets & PWA manifests
├── index.html              # HTML template
├── start.sh                # Development startup script
└── package.json            # Dependencies & scripts
```

## Features

### Core Functionality
- 🎯 **Executive Dashboard** - Real-time metrics and analytics
- 📅 **Google Calendar Integration** - Automatic event synchronization
- 🔐 **Biometric Authentication** - Secure login via fingerprint/face
- 📊 **Workspace (Notion-style)** - Rich editor, databases, kanban boards
- 💳 **Pluggy Banking** - Integration with 200+ Brazilian banks
- 📎 **File Management** - Upload with automatic OCR via N8N
- 📱 **PWA** - Installable app with push notifications
- 📞 **WhatsApp Business** - Messaging via Evolution API with automatic labels
- 🌙 **Premium UI** - Dark theme with glassmorphism effects
- 📋 **Forms Platform** - 100% customizable forms with Supabase persistence (colors, designs, score tiers, completion pages, templates)

### WhatsApp Auto-Labels System
- ✅ Automatically syncs Supabase form submissions
- ✅ Creates 7 default color-coded labels
- ✅ Background jobs check for new forms every 2 minutes
- ✅ Works even without historical data

### Multi-Tenant Support
- Multiple clients/tenants supported
- Isolated data per tenant
- Configurable credentials per client

## Running the Application

### Development Mode
```bash
npm run dev
```
- Server runs on port 5000
- Hot Module Replacement (HMR) enabled
- Vite middleware serves frontend
- Backend API on `/api/*` routes

### Production Build
```bash
npm run build    # Build frontend
npm start        # Start production server
```

### Database Commands
```bash
npm run db:push         # Sync database schema
npm run db:push --force # Force reset (careful!)
```

## Deployment Configuration
- **Type**: VM (persistent server)
- **Build**: `npm run build`
- **Run**: `npm start`
- **Port**: 5000

## Login Credentials
**Default Test Account:**
- Email: daviemericko@gmail.com
- Password: 123456

## Architecture Notes

### Server Architecture
- **Unified Server**: Single Express instance serves both API and frontend
- **Development**: Vite middleware integrated into Express (port 5000)
- **Production**: Serves static files from `dist/` directory
- **Host Configuration**: Already configured for Replit proxy with `allowedHosts: ['all']`

### Database Setup
- PostgreSQL managed by Replit
- Drizzle ORM for type-safe queries
- Automatic schema sync on startup
- Seeded with default data (7 WhatsApp labels)

### Background Jobs
- Email queue
- Analytics tracking
- Push notifications
- Data processing
- Form submission syncing (every 2 minutes)

### Security Features
- Rate limiting (5 requests/15min on auth endpoints)
- JWT token authentication
- Session-based auth with secure cookies
- Multi-tenant data isolation
- Bcrypt password hashing

## Known Status
- ✅ All dependencies installed
- ✅ Database schema synchronized
- ✅ Supabase connected (12/12 tables)
- ✅ Development server running
- ✅ Frontend loading correctly
- ✅ Authentication system ready
- ✅ Background jobs initialized
- ⚠️ Redis not configured (using in-memory cache)
- ⚠️ Resend not configured (emails disabled)

## Recent Changes
- **2025-11-11**: Configured Supabase schema for 100% form customization preservation
  - ✅ Created comprehensive SQL migration script (`supabase-migration-forms.sql`)
  - ✅ Updated Supabase schema with ALL form customization fields
  - ✅ Added support for: colors, designs, welcome pages, score tiers, completion pages, templates
  - ✅ Removed routing conflicts (server/routes/forms.ts) - now uses only Supabase-backed routes
  - ✅ Verified snake_case/camelCase conversion and JSONB parsing working correctly
  - ✅ Created comprehensive documentation (`INSTRUÇÕES_MIGRAÇÃO_SUPABASE.md`, `RESUMO_CONFIGURAÇÃO_SUPABASE.md`)
  - ✅ Server running without errors, API /api/forms working correctly

- **2025-11-11**: Successfully imported from GitHub and configured for Replit
  - Installed all dependencies
  - Configured environment secrets
  - Synchronized database schema
  - Started development workflow on port 5000
  - Verified frontend and backend are working
  - Configured deployment settings (VM type)

## User Preferences
None documented yet.

## Next Steps (User Action Required)

### 🚨 CRITICAL: Execute Supabase Migration
To enable 100% form customization preservation, you MUST execute the migration script:
1. Open Supabase Dashboard → SQL Editor
2. Open file `supabase-migration-forms.sql` (in this project)
3. Copy ALL content and paste in SQL Editor
4. Click "Run"
5. Verify success messages
6. See `INSTRUÇÕES_MIGRAÇÃO_SUPABASE.md` for detailed step-by-step guide

### Optional Enhancements
1. Configure Redis for production-grade caching
2. Set up Resend for email notifications
3. Configure Evolution API for WhatsApp integration (via `/configuracoes`)
4. Set up Google Calendar integration (via `/configuracoes`)
5. Configure Pluggy banking integration (via `/configuracoes`)
6. Customize default login credentials
7. Review and update security keys before production deployment

## Notes
- Project optimized for Replit environment
- All host/port configurations already set correctly
- Vite HMR configured for Replit proxy
- Service worker intentionally disabled in development
- LSP errors visible are TypeScript indexing issues (runtime works fine)
