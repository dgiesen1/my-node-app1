# Overview

This is a full-stack TypeScript application that combines a business consulting website with a habit tracking system. The application is built as a single-page application showcasing services for first-generation entrepreneurs, featuring mindset coaching, AI-powered business systems, and personal development tools. The project includes both the marketing website and a functional habit tracker component.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The client-side is built using React with TypeScript and modern web technologies:
- **Framework**: React 18 with TypeScript for type safety and component-based development
- **Build Tool**: Vite for fast development and optimized production builds
- **Routing**: Wouter for lightweight client-side routing
- **UI Framework**: Radix UI primitives with shadcn/ui component system for consistent, accessible components
- **Styling**: Tailwind CSS for utility-first styling with custom design tokens and CSS variables
- **State Management**: TanStack Query (React Query) for server state management and caching
- **Component Structure**: Organized into reusable components with clear separation between UI components and page components

## Backend Architecture
The server-side follows a REST API pattern with Express.js:
- **Framework**: Express.js with TypeScript for the API server
- **API Design**: RESTful endpoints for habits and contacts management
- **Data Validation**: Zod schemas for runtime type checking and validation
- **Storage Layer**: Abstract storage interface with in-memory implementation (designed for easy database integration)
- **Error Handling**: Centralized error middleware with structured error responses
- **Development**: Hot module replacement with Vite integration for seamless development experience

## Data Storage Solutions
The application uses a flexible storage architecture:
- **Database**: Configured for PostgreSQL with Drizzle ORM
- **Schema Management**: Type-safe database schemas using Drizzle with automatic TypeScript type generation
- **Migrations**: Drizzle Kit for database migrations and schema management
- **Current Implementation**: In-memory storage for development with interface designed for easy database integration
- **Data Models**: Users, habits, and contacts with proper relationships and constraints

## Build and Deployment Architecture
The project uses a monorepo structure with shared code:
- **Monorepo Structure**: Organized into client, server, and shared directories
- **Shared Code**: Common TypeScript types and schemas shared between frontend and backend
- **Build Process**: Separate build processes for client (Vite) and server (esbuild)
- **Development**: Concurrent development server setup with API proxy
- **Path Aliases**: TypeScript path mapping for clean imports and better developer experience

## Component Design System
The UI follows a comprehensive design system:
- **Design Tokens**: CSS custom properties for consistent theming
- **Component Library**: Full set of shadcn/ui components built on Radix UI primitives
- **Responsive Design**: Mobile-first approach with Tailwind CSS responsive utilities
- **Accessibility**: WCAG-compliant components with proper ARIA attributes and keyboard navigation
- **Form Handling**: React Hook Form with Zod validation for type-safe form management

# External Dependencies

## Core Framework Dependencies
- **React Ecosystem**: React 18, React DOM, and related hooks for modern React development
- **TypeScript**: Full TypeScript support across the entire stack for type safety
- **Express.js**: Web framework for the Node.js backend API

## UI and Styling
- **Radix UI**: Complete set of accessible, unstyled UI primitives for building the component library
- **Tailwind CSS**: Utility-first CSS framework with PostCSS processing
- **shadcn/ui**: Pre-built component system using Radix UI and Tailwind CSS
- **Lucide React**: Icon library providing consistent iconography

## Data Management
- **TanStack Query**: Advanced data fetching and state management for server state
- **React Hook Form**: Performant forms library with minimal re-renders
- **Zod**: Runtime type validation and parsing
- **date-fns**: Modern date utility library for date manipulation

## Database and ORM
- **Drizzle ORM**: Type-safe SQL ORM with excellent TypeScript integration
- **Drizzle Kit**: CLI tool for database migrations and schema management
- **@neondatabase/serverless**: PostgreSQL driver optimized for serverless environments

## Development Tools
- **Vite**: Fast build tool and development server
- **esbuild**: JavaScript bundler for server-side code
- **tsx**: TypeScript execution environment for Node.js
- **Replit Integration**: Development environment integration with Replit-specific tooling