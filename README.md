# Prospera

> AI-Powered B2B Lead Intelligence Platform

Prospera is a full-stack web application that helps B2B sales teams manage, prioritize, and engage with leads using artificial intelligence. It combines AI lead scoring, communication history summarization, and predictive follow-up suggestions to drive data-driven sales decisions.

## Features

- **AI Lead Scoring** — Automatically scores and classifies leads as Hot, Warm, or Cold (0–100 scale)
- **Communication Summarization** — AI-generated summaries of email and chat history per lead
- **Follow-Up Suggestions** — Contextual next-step recommendations with draft message templates
- **Pipeline Management** — Kanban-style board with status tracking (New → Won/Lost)
- **Team Collaboration** — Role-based access (Admin, Manager, Sales Rep) with lead assignment
- **Analytics Dashboard** — Real-time metrics: conversion rate, revenue per source, lead distribution
- **Notifications** — Browser and email alerts for score changes, stale leads, and high-value prospects
- **Data Export** — CSV, PDF, and Excel exports with scheduled report delivery
- **Lead Deduplication** — Automatic duplicate detection and merge with history consolidation

## Tech Stack

- **Frontend**: Next.js (App Router), TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes (serverless)
- **Database**: PostgreSQL via Supabase (Prisma ORM)
- **AI**: OpenAI API (GPT-4 / GPT-3.5-turbo)
- **Auth**: JWT with bcrypt, MFA support
- **Monitoring**: Sentry
- **Deployment**: Vercel

## Getting Started

### Prerequisites

- Node.js 18+
- A Supabase project (PostgreSQL)
- OpenAI API key
- SMTP credentials for email notifications

### Installation

```bash
npm install
```

### Environment Variables

Copy `.env.example` to `.env` and fill in the required values:

```bash
cp .env.example .env
```

### Database Setup

```bash
npx prisma migrate deploy
npx prisma generate
```

### Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Deployment

Prospera is designed to deploy on Vercel with zero-downtime blue-green deployments.

```bash
vercel --prod
```

The database should be hosted on Supabase with automated daily backups enabled.

## API Documentation

Interactive API docs are available at `/api/docs` when the server is running (OpenAPI/Swagger).
