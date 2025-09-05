# Calculator Suite Application

## Overview

This is a comprehensive web-based calculator suite that provides multiple financial, health, and conversion calculators. The application features a React frontend with a Node.js/Express backend, designed to help users perform various calculations and optionally save/share their results. The suite includes pricing calculators, ROI calculators, loan calculators, health calculators, and more, all presented in a clean, modern interface using shadcn/ui components.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and modern development
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack Query (React Query) for server state management and caching
- **UI Components**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS with custom design tokens and CSS variables for theming
- **Forms**: React Hook Form with Zod validation for robust form handling
- **Build Tool**: Vite for fast development and optimized production builds

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **API Design**: RESTful API with JSON communication
- **Storage Layer**: Pluggable storage interface with in-memory implementation (ready for database integration)
- **Middleware**: Custom logging middleware for API request tracking
- **Error Handling**: Centralized error handling with proper HTTP status codes

### Data Storage Solutions
- **ORM**: Drizzle ORM configured for PostgreSQL with type-safe database operations
- **Schema Management**: Centralized schema definitions in shared directory with Zod validation
- **Migration System**: Drizzle Kit for database schema migrations
- **Current Implementation**: In-memory storage for development, with PostgreSQL schema ready for production

### Authentication and Authorization
- **Current State**: No authentication implemented (ready for future implementation)
- **User Model**: Database schema includes user table with username/password fields
- **Session Management**: Basic session infrastructure in place

### Calculation Engine
- **Modular Design**: Each calculator type has dedicated calculation functions
- **Input Validation**: Zod schemas for type-safe input validation
- **Calculator Types**: 
  - Pricing Calculator (project cost estimation)
  - ROI Calculator (return on investment analysis)
  - Loan Calculator (mortgage and loan payments)
  - Savings Calculator (cost savings analysis)
  - Health Calculator (BMI, calorie needs)
  - Paycheck Calculator (salary breakdown)
  - Investment Calculator (compound interest)
  - Conversion Calculator (unit conversions)

### Sharing and Persistence
- **Calculation Sharing**: Each calculation can be saved with a unique share ID
- **URL-based Sharing**: Shareable URLs for specific calculations
- **Data Persistence**: Calculations stored with inputs, results, and metadata

## External Dependencies

### Database
- **Neon Database**: Serverless PostgreSQL with `@neondatabase/serverless` driver
- **Connection Management**: Environment-based database URL configuration

### UI and Design
- **Radix UI**: Comprehensive set of headless UI components for accessibility
- **Tailwind CSS**: Utility-first CSS framework with PostCSS processing
- **Lucide React**: Modern icon library for consistent iconography
- **Google Fonts**: Custom font loading (Inter, DM Sans, Fira Code, Geist Mono)

### Development Tools
- **TypeScript**: Full TypeScript configuration across frontend and backend
- **ESBuild**: Fast bundling for production server builds
- **Replit Integration**: Custom plugins for Replit development environment
- **TSX**: TypeScript execution for development server

### Form and Validation
- **React Hook Form**: Performant form library with minimal re-renders
- **Zod**: Runtime type validation and schema parsing
- **Hookform Resolvers**: Integration between React Hook Form and Zod

### Date and Utility Libraries
- **date-fns**: Modern date utility library for date calculations
- **clsx & class-variance-authority**: Conditional CSS class management
- **nanoid**: Secure unique ID generation