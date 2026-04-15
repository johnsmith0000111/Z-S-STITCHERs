# Z&S Stitcher - Professional Embroidery Digitizing & Vector Art Website

## Overview

Full-stack professional business website for **Z&S Stitcher** — a premium embroidery digitizing and vector art service. Features a dark navy/gold luxury design with smooth animations.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite (artifacts/zs-stitcher)
- **API framework**: Express 5 (artifacts/api-server)
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Routing**: Wouter
- **Animations**: Framer Motion
- **Styling**: Tailwind CSS + Shadcn/UI

## Website Pages

- `/` — Home/Landing page with hero, services overview, stats, testimonials, CTA
- `/services` — Detailed Digitizing & Vector Art service pages
- `/portfolio` — Gallery of work (pulls from DB)
- `/pricing` — Pricing packages for both services (togglable tabs)
- `/blog` — Blog listing (pulls from DB)
- `/blog/:id` — Individual blog post
- `/contact` — Contact form with service selection (submits to DB)

## Services

- **Embroidery Digitizing**: $10–$35+ (Basic/Standard/Premium/Enterprise)
- **Vector Art**: $15–$45+ (Basic/Standard/Premium/Enterprise)

## API Endpoints

- `GET /api/healthz` — Health check
- `GET /api/portfolio` — Portfolio items
- `GET /api/blog` — Blog posts
- `GET /api/blog/:id` — Single blog post
- `POST /api/contact` — Contact form submission

## Database Schema

- `portfolio` — Portfolio gallery items (id, title, category, imageUrl, description)
- `blog_posts` — Blog articles (id, title, excerpt, content, imageUrl, author, date, category)
- `contacts` — Contact form submissions (id, name, email, service, message)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally
- `pnpm --filter @workspace/zs-stitcher run dev` — run frontend locally

## Design

- **Colors**: Deep navy background (#050814), gold primary (#C9A227)
- **Fonts**: Outfit (sans), Playfair Display (serif), Space Mono (mono)
- **Theme**: Dark luxury — premium embroidery studio aesthetic
- **Animations**: Framer Motion scroll reveals, staggered entrances, hover states
