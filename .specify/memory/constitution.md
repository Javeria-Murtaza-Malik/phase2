<!-- SYNC IMPACT REPORT
Version change: N/A -> 1.0.0
Modified principles: N/A (new constitution)
Added sections: All sections (new constitution)
Removed sections: N/A
Templates requiring updates: 
- .specify/templates/plan-template.md ✅ updated
- .specify/templates/spec-template.md ✅ updated  
- .specify/templates/tasks-template.md ✅ updated
- .specify/templates/commands/*.md ✅ reviewed
- README.md ⚠ pending
Follow-up TODOs: None
-->

# Phase II – Todo Full-Stack Web Application Constitution

## Core Principles

### I. Spec-Driven Development
All development follows GitHub Spec-Kit Plus methodology with comprehensive specifications before implementation; No code implementation without prior spec approval; Claude Code is the primary implementation tool; All changes must be traceable to specific spec requirements.

### II. Monorepo Architecture
Frontend and backend code must share context in a single repository; Shared components and utilities are maintained in common directories; Cross-service concerns are addressed at the monorepo level; Clear separation of concerns while maintaining shared context.

### III. Security-First Design
All features must be designed with security as the primary concern; Strict user isolation is mandatory across all functionality; Authentication and authorization are verified at every access point; Security vulnerabilities are treated as critical issues requiring immediate attention.

### IV. Backend as Source of Truth
Backend services maintain authoritative state for all data and business logic; Frontend is strictly a presentation layer with no business logic; All data ownership and authorization decisions are made at the backend level; Consistency between frontend and backend is maintained through well-defined APIs.

### V. JWT-Based Stateless Authentication
Authentication is implemented using Better Auth issuing JWT tokens; All API access must be authenticated via JWT tokens; Backend services must independently verify JWT tokens for each request; Session state is maintained entirely through JWT tokens with no server-side session storage.

### VI. RESTful API Design
All backend endpoints follow REST conventions strictly; API endpoints must match provided specifications exactly; HTTP status codes are used appropriately to indicate success/error conditions; API responses follow consistent JSON format patterns.

## Architectural Requirements

### Frontend Technology Stack
- Next.js 16+ with App Router for all frontend development
- TypeScript for all frontend code with strict type checking
- Tailwind CSS for styling with consistent design system
- Client-side rendering with server-side considerations where appropriate

### Backend Technology Stack
- Python FastAPI for all backend API development
- SQLModel ORM for all database operations
- Neon Serverless PostgreSQL for data persistence
- Proper async/await patterns for performance optimization

### Security Requirements
- All API endpoints must validate JWT tokens independently
- User identity must be derived from JWT claims, never from request body
- URL parameters must match authenticated JWT user context
- Requests without valid JWT tokens return 401 Unauthorized status

### Database Requirements
- All SQL queries must be filtered by authenticated user ID
- SQLModel models must include proper relationships and constraints
- Database migrations are handled through proper versioning
- Data integrity is maintained through proper foreign key relationships

## Development Workflow

### Environment & Configuration
- All required secrets and API keys are available in root-level `.env` file
- Development environment assumes Next.js application is already initialized
- No time should be spent on scaffolding frontend projects
- Shared JWT secret `BETTER_AUTH_SECRET` is used across services

### Quality Standards
- Code must be production-ready with proper error handling
- Clear separation between frontend and backend concerns
- All functionality must be properly tested with unit and integration tests
- Code follows consistent formatting and naming conventions

### Out of Scope
- Phase III chatbot features are explicitly excluded
- Advanced task features like AI, reminders, and due dates are not implemented
- OAuth providers beyond Better Auth defaults are not included
- Role-based access control is not implemented in this phase

## Governance

This constitution governs all development activities for the Phase II Todo Full-Stack Web Application project. All pull requests and code reviews must verify compliance with these principles. Any deviation from these principles must be documented with justification. New features and changes must align with these governing principles. Version updates to this constitution require explicit approval and documentation of changes.

**Version**: 1.0.0 | **Ratified**: 2026-01-04 | **Last Amended**: 2026-01-04