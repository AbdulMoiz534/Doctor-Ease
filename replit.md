# DR Ease - Healthcare Appointment Booking Platform

## Overview

DR Ease is a healthcare appointment booking platform inspired by Oladoc, designed to connect patients with doctors across Pakistan. The application allows users to browse doctors by specialty and location, view detailed doctor profiles, and book appointments online. The platform emphasizes accessibility, clean design, and efficient user workflows for both desktop and mobile users.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:**
- React with TypeScript for type-safe component development
- Wouter for lightweight client-side routing
- TanStack Query (React Query) for server state management and caching
- Tailwind CSS for utility-first styling with shadcn/ui component library

**Design System:**
- **Component Library:** shadcn/ui (Radix UI primitives) with the "new-york" style variant
- **Typography:** DM Sans font family with responsive text scaling
- **Color System:** HSL-based CSS variables for theme consistency
- **Spacing:** Mobile-first responsive approach with Tailwind breakpoints
- **UI Patterns:** Card-based layouts, icon-driven navigation, and generous white space
- **Interaction:** Elevation effects on hover/active states via custom CSS utility classes

**Key Pages:**
- Home: Hero section with search and specialty selection
- Doctors: Filterable list with search, specialty, and city filters
- Doctor Profile: Detailed view with booking capability
- Dashboard: User's appointment management interface

**State Management:**
- Server state cached via React Query with infinite stale time
- Local UI state managed with React hooks
- City selection managed at App level and passed down to pages

### Backend Architecture

**Technology Stack:**
- Express.js server with TypeScript
- RESTful API architecture
- In-memory storage implementation (MemStorage class) for development/demonstration
- Drizzle ORM configured for PostgreSQL (production-ready schema defined)

**API Endpoints:**
- `GET /api/doctors` - Retrieve all doctors
- `GET /api/doctors/:id` - Retrieve specific doctor
- `GET /api/appointments` - Retrieve all appointments
- `GET /api/appointments/:id` - Retrieve specific appointment
- `POST /api/appointments` - Create new appointment
- `PUT /api/appointments/:id` - Update appointment
- `DELETE /api/appointments/:id` - Cancel appointment

**Data Models:**
- **Doctors:** Profile information including name, specialty, credentials, bio, fee, rating, experience, availability
- **Appointments:** Booking details with patient information, selected date/time, reason, and status

**Validation:**
- Zod schemas derived from Drizzle table definitions
- Request validation using zod-validation-error for user-friendly error messages

### Storage Architecture

**Current Implementation:**
- MemStorage class with in-memory Map structures
- Seeded with sample doctor data on initialization
- IStorage interface defines contract for storage implementations

**Production-Ready Configuration:**
- Drizzle ORM configured for PostgreSQL via @neondatabase/serverless
- Schema defined in shared/schema.ts with pgTable definitions
- Migration support via drizzle-kit

**Database Schema Design:**
- `doctors` table: UUID primary key, comprehensive doctor profile fields
- `appointments` table: UUID primary key, foreign key to doctors, patient details, timestamp tracking

### Development Architecture

**Build System:**
- Vite for frontend bundling with React plugin
- esbuild for backend compilation
- TypeScript compilation with strict mode enabled

**Development Tools:**
- Hot Module Replacement (HMR) via Vite dev server
- Replit-specific plugins for runtime error overlay and dev tooling
- Path aliases configured for clean imports (@/, @shared/, @assets/)

**Code Organization:**
- `/client` - Frontend React application
- `/server` - Express backend
- `/shared` - Shared types and schemas (Drizzle, Zod)
- Monorepo-style structure with unified TypeScript configuration

## External Dependencies

### UI Component Libraries
- **Radix UI:** Headless component primitives for accessible UI components (accordions, dialogs, dropdowns, popovers, etc.)
- **shadcn/ui:** Pre-styled component system built on Radix UI
- **Lucide React:** Icon library for consistent iconography
- **cmdk:** Command palette component
- **embla-carousel-react:** Carousel/slider functionality

### Form Management
- **React Hook Form:** Form state management and validation
- **@hookform/resolvers:** Integration between React Hook Form and Zod

### Data Management
- **TanStack Query:** Server state management with caching strategies
- **Drizzle ORM:** Type-safe database ORM
- **drizzle-zod:** Schema-to-Zod validation generator
- **@neondatabase/serverless:** Serverless PostgreSQL driver

### Styling
- **Tailwind CSS:** Utility-first CSS framework
- **class-variance-authority:** Variant-based component styling
- **clsx / tailwind-merge:** Conditional className composition

### Utilities
- **date-fns:** Date manipulation and formatting
- **zod:** Runtime type validation
- **nanoid:** Unique ID generation

### Backend
- **Express.js:** Web server framework
- **connect-pg-simple:** PostgreSQL session store (configured but not actively used)

### Database
- **PostgreSQL:** Configured via Drizzle ORM and Neon serverless driver
- Connection managed through DATABASE_URL environment variable