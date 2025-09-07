# Overview

This is a full-stack web application for processing insurance form submissions, specifically the Ananda insurance form. The system collects detailed personal, health, and financial information from users, stores it in a database, and integrates with Google services for document generation and management. The application features a modern React frontend with a comprehensive form interface and an Express.js backend API for data processing.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The frontend is built with React 18 using TypeScript and follows a modern component-based architecture:

- **UI Framework**: Uses shadcn/ui components built on Radix UI primitives for consistent, accessible design
- **Styling**: Tailwind CSS with custom design tokens and CSS variables for theming
- **Form Management**: React Hook Form with Zod validation for robust form handling
- **State Management**: TanStack Query (React Query) for server state management
- **Routing**: Wouter for lightweight client-side routing
- **Build Tool**: Vite for fast development and optimized production builds

The form is organized into logical sections (personal info, health details, family history, etc.) with progress tracking and validation feedback. Component structure follows atomic design principles with reusable UI components.

## Backend Architecture
The backend uses Express.js with TypeScript in a RESTful API pattern:

- **Framework**: Express.js with middleware for JSON parsing, logging, and error handling
- **Database Layer**: Drizzle ORM with PostgreSQL for type-safe database operations
- **Storage Strategy**: Implements an abstraction layer (IStorage interface) with in-memory storage for development and database storage for production
- **API Design**: RESTful endpoints with proper HTTP status codes and JSON responses
- **Error Handling**: Centralized error middleware with Zod validation for request data

## Data Storage
- **Primary Database**: PostgreSQL with Neon serverless database for production
- **ORM**: Drizzle ORM provides type-safe database operations and migrations
- **Schema**: Comprehensive schema covering personal details, health information, family history, and submission tracking
- **Development**: In-memory storage implementation for local development and testing

## Authentication and Authorization
Currently implements a basic structure without authentication, suitable for internal forms or applications with external authentication layers.

## Validation and Data Integrity
- **Client-side**: Zod schemas with React Hook Form for immediate user feedback
- **Server-side**: Same Zod schemas ensure data consistency across the stack
- **Type Safety**: Full TypeScript coverage from database to frontend with shared types

# External Dependencies

## Database Services
- **Neon Database**: Serverless PostgreSQL hosting with connection pooling
- **Drizzle Kit**: Database migration and introspection tools

## Google Services Integration
- **Google Sheets API**: For storing form submissions in spreadsheet format
- **Google Apps Script**: Webhook-based integration for automated document processing
- **Google Drive**: PDF storage and sharing functionality

## Development and Build Tools
- **Vite**: Frontend build tool with React plugin and development server
- **ESBuild**: Backend bundling for production deployment
- **TypeScript**: Full-stack type checking and compilation
- **Replit Integration**: Development environment plugins for cartographer and error overlay

## UI and Styling Libraries
- **Radix UI**: Accessible component primitives for complex UI elements
- **Tailwind CSS**: Utility-first CSS framework with custom configuration
- **Lucide React**: Icon library for consistent iconography
- **shadcn/ui**: Pre-built component library based on Radix UI

## Form and Data Management
- **React Hook Form**: Form state management and validation
- **TanStack Query**: Server state management and caching
- **Zod**: Runtime type validation and schema definition
- **Date-fns**: Date manipulation and formatting utilities

The system is designed for scalability with clear separation of concerns, making it easy to extend with additional features or integrate with other services.