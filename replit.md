# Church Admin Management System

## Overview

This is a church administration system (GBI Maranatha) built as a full-stack TypeScript application. It manages church members (jemaat), finances, attendance tracking, rent payments, and organizational groups (komsels and departments). The application features a React frontend with a sidebar-based dashboard layout and an Express backend with PostgreSQL database storage.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack React Query for server state management and caching
- **UI Components**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS with custom Oxford Blue and Tan/Gold color palette
- **Forms**: React Hook Form with Zod validation via @hookform/resolvers
- **Charts**: Recharts for dashboard analytics
- **Exports**: xlsx for Excel exports, jsPDF with autoTable for PDF generation

### Backend Architecture
- **Framework**: Express 5 with TypeScript
- **Authentication**: Passport.js with Local Strategy, session-based auth
- **Session Storage**: Memory store (memorystore) for development, connect-pg-simple available for production
- **API Design**: RESTful endpoints defined in shared/routes.ts with Zod schemas for type-safe validation

### Data Storage
- **Database**: PostgreSQL via Drizzle ORM
- **Schema Location**: shared/schema.ts contains all table definitions
- **Migrations**: Drizzle Kit with migrations output to ./migrations folder
- **Tables**: users, members, komsels (small groups), departments, finance, rentPayments, settings

### Build System
- **Dev Server**: Vite for frontend with HMR, tsx for backend
- **Production Build**: esbuild bundles server code, Vite builds client to dist/public
- **Path Aliases**: @/ maps to client/src, @shared/ maps to shared folder

### Key Design Patterns
- **Shared Types**: Schema and route definitions in shared/ folder are used by both frontend and backend
- **Type-Safe API**: Zod schemas define input/output types for all API endpoints
- **Storage Abstraction**: IStorage interface in server/storage.ts abstracts database operations
- **Protected Routes**: Frontend uses ProtectedRoute wrapper component for auth-guarded pages

## External Dependencies

### Database
- PostgreSQL database (requires DATABASE_URL environment variable)
- Drizzle ORM for database operations and schema management

### Authentication
- express-session for session management
- passport and passport-local for authentication strategy
- SESSION_SECRET environment variable (defaults to "church_admin_secret" in development)

### Third-Party Libraries
- Radix UI primitives for accessible component behaviors
- Lucide React for iconography
- date-fns for date formatting
- xlsx and jsPDF for document exports

### Development Tools
- Replit-specific Vite plugins for dev experience (cartographer, dev-banner, runtime-error-modal)
- TypeScript with strict mode enabled