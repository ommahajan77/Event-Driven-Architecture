# Event-Driven Architecture – SaaS Starter Template

> **Status:** 🚧 Work in Progress (Actively Building)

## Overview

A modern SaaS starter template built with **Next.js**, **Clerk**, **NeonDB**, and **Prisma**, exploring event-driven architecture in full-stack applications.

Currently under active development while following the Event-Driven Architecture course by **Hitesh Choudhary**, this project demonstrates how to decouple authentication events from database synchronization using webhooks and Svix signature verification.

## Tech Stack

- **Framework:** Next.js (App Router), React.js, TypeScript
- **Authentication & Events:** Clerk, Clerk Webhooks (`svix`)
- **Database & ORM:** NeonDB (Serverless PostgreSQL), Prisma ORM
- **Styling:** Tailwind CSS

## Implementation Roadmap

### Phase 1: Project Setup & Core Auth
- [x] Initialize Next.js + TypeScript repository
- [ ] Configure Clerk authentication & custom sign-up/sign-in flows
- [ ] Set up Next.js Middleware for route protection

### Phase 2: Database & Event-Driven Sync
- [ ] Connect NeonDB PostgreSQL instance with Prisma ORM
- [ ] Design database schema (`User`, roles, and core SaaS models)
- [ ] Build webhook endpoint (`/api/webhooks/register`) with Svix verification
- [ ] Sync `user.created`, `user.updated`, and `user.deleted` events to PostgreSQL

### Phase 3: SaaS Features & API
- [ ] Implement Role-Based Access Control (RBAC)
- [ ] Build protected CRUD API routes
- [ ] Add server-side pagination for database records
- [ ] Integrate frontend dashboard with backend APIs

## Event-Driven Flow

```text
User Action (Sign Up / Update / Delete)
        │
        ▼
  Clerk Auth Service
        │  (Emits Webhook Event)
        ▼
Next.js API Route (/api/webhooks/...)  ──► Verify Signature (Svix)
        │
        ▼
  Prisma ORM ──► NeonDB (PostgreSQL)