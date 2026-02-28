# NIUROW FINANCE

# Technical Requirement Document (TRD)

**Version:** 1.0\
**Based on:** NIUROW Finance PRD v1\
**Author:** Senior Backend Architecture Review\
**Status:** Production-Ready Architecture Proposal\
**Classification:** Internal

------------------------------------------------------------------------

# 1. System Architecture Overview

## 1.1 Architectural Philosophy

-   Simplicity over complexity\
-   Modular but not microservices\
-   Scalable-by-design, not overengineered\
-   Serverless-first infrastructure\
-   Secure by default

The system will follow a **Modern Web Application Architecture**:

Client (Next.js)\
↓\
API Layer (Next.js Route Handlers / Edge Functions)\
↓\
Supabase (PostgreSQL + Auth + Storage)

Hosting: Vercel\
Database: Supabase (PostgreSQL with RLS enabled)

------------------------------------------------------------------------

## 1.2 High-Level Architecture

User → Browser (Next.js Frontend)\
→ API Layer (Server Actions / Route Handlers)\
→ Supabase Backend\
→ PostgreSQL Database

All data access must pass through authenticated context.

------------------------------------------------------------------------

# 2. Frontend Responsibilities

Frontend Stack: - Next.js 14+ (App Router) - TypeScript - Tailwind CSS -
Recharts - Framer Motion

## Responsibilities

### 2.1 UI Rendering

-   Dashboard
-   Transaction views
-   Goals management
-   Settings interface

### 2.2 Client-Side Validation

-   Amount must be \> 0
-   Category must exist
-   Required fields enforced
-   Optimistic UI updates

### 2.3 State Management

-   React Server Components where possible
-   Minimal client state
-   Cache via Next.js built-in caching

### 2.4 Secure Data Handling

-   Never expose service role keys
-   All sensitive operations server-side only

------------------------------------------------------------------------

# 3. Backend Responsibilities

Backend Stack: - Supabase (PostgreSQL + Auth) - Next.js Route Handlers -
Edge Functions (future insights)

## Responsibilities

### 3.1 Business Logic

-   Transaction validation
-   Goal progress calculations
-   Insight generation (future AI layer)

### 3.2 Authorization

-   Enforce Row Level Security (RLS)
-   Ensure user isolation

### 3.3 Data Integrity

-   Prevent negative values
-   Maintain foreign key relationships
-   Enforce constraints

### 3.4 Logging & Monitoring

-   Error logging
-   Failed transaction logging
-   Basic performance monitoring

------------------------------------------------------------------------

# 4. Database Schema Proposal

All monetary values stored in smallest currency unit (integer).

## 4.1 users

-   id (UUID, PK)
-   email (unique)
-   name
-   currency_code
-   approx_income (integer)
-   theme
-   created_at
-   updated_at

## 4.2 transactions

-   id (UUID, PK)
-   user_id (FK → users.id)
-   type (enum: income \| expense)
-   amount (integer, \>0)
-   category
-   note (nullable)
-   transaction_date (date)
-   created_at

Index: - (user_id, transaction_date)

## 4.3 goals

-   id (UUID, PK)
-   user_id (FK)
-   name
-   target_amount (integer)
-   saved_amount (integer default 0)
-   target_date
-   status (enum: active \| completed \| archived)
-   created_at

Index: - (user_id, status)

## 4.4 goal_entries

-   id (UUID, PK)
-   goal_id (FK)
-   user_id (FK)
-   amount (integer \> 0)
-   entry_date

## 4.5 insights_log (Future)

-   id (UUID)
-   user_id
-   insight_type
-   insight_text
-   shown_at

------------------------------------------------------------------------

# 5. API Structure

REST-style endpoints via Next.js route handlers.

## Authentication Required

### Transactions

POST /api/transactions\
GET /api/transactions\
PUT /api/transactions/:id\
DELETE /api/transactions/:id

### Goals

POST /api/goals\
GET /api/goals\
PUT /api/goals/:id\
DELETE /api/goals/:id

POST /api/goals/:id/add-funds

### User

GET /api/user\
PUT /api/user

------------------------------------------------------------------------

# 6. Authentication Strategy

Authentication handled via Supabase Auth.

Supported: - Google OAuth - Email/Password

## Strategy

-   JWT-based session
-   HTTP-only cookies
-   Automatic refresh tokens
-   RLS policies per user_id

Security Rules: - No public data tables - All queries filtered by
auth.uid() - Service role used only server-side

------------------------------------------------------------------------

# 7. Third-Party Dependencies

Core Dependencies:

-   Supabase (Auth + DB)
-   Vercel (Hosting)
-   Recharts (Visualization)
-   Framer Motion (UI Animation)

Optional (Future):

-   OpenAI API (Insights generation)
-   PostHog / Plausible (Analytics)

Avoid: - Heavy ORMs - Complex state managers - Microservices
architecture (not needed at V1)

------------------------------------------------------------------------

# 8. Scalability Considerations

## 8.1 Horizontal Scalability

-   Serverless architecture auto-scales
-   Stateless API layer
-   Database indexed properly

## 8.2 Database Scaling

-   Index on user_id
-   Index on transaction_date
-   Use pagination (limit + cursor)
-   Avoid N+1 queries

## 8.3 Performance Budget

-   Dashboard query \< 300ms
-   API response \< 200ms
-   Initial load \< 1.5s

## 8.4 Future Scaling Strategy

When user base \> 100k:

-   Read replicas for PostgreSQL
-   Background jobs for insight generation
-   CDN caching for static assets

------------------------------------------------------------------------

# 9. Data Protection & Compliance

-   Encrypted at rest (Supabase default)
-   Encrypted in transit (HTTPS)
-   GDPR-ready deletion support
-   Account deletion cascades user data

------------------------------------------------------------------------

# 10. Failure Handling Strategy

-   Graceful API error responses
-   Retry logic for transient failures
-   Client fallback states
-   Offline queue (future PWA support)

------------------------------------------------------------------------

# 11. Deployment Strategy

Environment Separation:

-   Development
-   Staging
-   Production

CI/CD via Vercel Git integration.

Rollback Strategy: - Versioned deployments - Database migrations tracked

------------------------------------------------------------------------

# 12. Long-Term Stability Principles

-   Schema-first design
-   Backward-compatible migrations
-   Strict TypeScript enforcement
-   Minimal dependency surface
-   Observability before complexity

------------------------------------------------------------------------

# Conclusion

This architecture ensures:

-   Simplicity
-   Security
-   Maintainability
-   Scalability
-   Cost-efficiency

Designed for 0 → 100,000 users without architectural rewrite.

------------------------------------------------------------------------

© 2025 NIUROW Finance --- Technical Architecture
