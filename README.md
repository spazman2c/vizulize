# Vizulize

> AI-powered yard and interior design visualizer

## Overview

Vizulize is a SaaS platform that allows homeowners and professionals to upload photos of yards, house exteriors, or interiors and visualize design changes using AI-powered image generation.

## Tech Stack

- **Frontend**: Next.js 14, React 18, TypeScript
- **Styling**: Tailwind CSS, shadcn/ui
- **Database**: PostgreSQL with Prisma ORM
- **Cache/Queue**: Redis (Upstash)
- **Storage**: Cloudflare R2 / AWS S3
- **AI/ML**: Replicate / Modal for image generation
- **Auth**: NextAuth.js / Clerk
- **Payments**: Stripe

## Getting Started

### Prerequisites

- Node.js 20+ LTS
- npm or yarn
- PostgreSQL database
- Redis instance

### Installation

1. Clone the repository
2. Install dependencies:

```bash
npm install
```

3. Copy `.env.example` to `.env` and fill in your environment variables:

```bash
cp .env.example .env
```

4. Run the development server:

```bash
npm run dev
```

5. Open [http://localhost:3000](http://localhost:3000) in your browser

## Project Structure

```
vizulize/
├── app/                    # Next.js App Router
│   ├── (auth)/            # Auth pages
│   ├── (marketing)/       # Landing, pricing
│   ├── (dashboard)/       # Main app
│   ├── api/               # API routes
│   └── layout.tsx
├── components/            # React components
│   ├── ui/               # shadcn components
│   ├── editor/           # Canvas, tools
│   └── shared/           # Common components
├── lib/                   # Utilities
│   ├── db/               # Prisma client
│   ├── ai/               # AI services
│   └── utils/            # Helpers
├── prisma/               # Database schema
└── public/               # Static assets
```

## Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npm run type-check` - Run TypeScript compiler

## Documentation

See [CONTEXT.md](./CONTEXT.md) for project context and requirements.
See [PLAN.md](./PLAN.md) for detailed implementation plan.

## License

Proprietary
