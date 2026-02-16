# InsightSetter

A modern, full-featured article submission and curation platform built with Next.js, React, TypeScript, and PostgreSQL.

## Overview

InsightSetter is a curated article platform that combines public submissions with editorial curation. Users can submit articles for consideration, and editors can review, publish, reject, or manage content through a secure admin console. The platform includes newsletter functionality with Resend email integration and SEO optimization with dynamic sitemap generation.

## Features

- **Public Article Submissions**: Users can submit articles through a simple form interface
- **Editorial Console**: Secure admin panel for reviewing, publishing, and managing submitted content
- **Newsletter System**: Automated welcome emails and digest distribution to subscribers
- **Newsletter Subscriptions**: Users can subscribe to receive curated content digests
- **Admin Authentication**: Password-based admin authentication with secure session management
- **SEO Optimized**: Dynamic sitemap generation for published articles
- **Responsive Design**: Tailwind CSS for modern, mobile-friendly UI
- **Dark Mode**: Theme toggle with localStorage persistence
- **Type-Safe**: Full TypeScript support for robust development

## Tech Stack

### Frontend
- **Framework**: Next.js 16.0.0 with App Router
- **UI Library**: React 19.2.0
- **Styling**: Tailwind CSS v4, PostCSS
- **Components**: Custom UI components (Button, Card, Tag) using `lucide-react` icons
- **Language**: TypeScript 5

### Backend
- **Runtime**: Node.js
- **Framework**: Next.js API Routes & Server Actions
- **Database**: PostgreSQL with Prisma ORM
- **Email**: Resend SDK for transactional emails

### Development Tools
- **Linting**: ESLint 9
- **Type Checking**: TypeScript
- **Build Tool**: Next.js built-in build system

## Project Structure

```
InsightSetter/
├── src/
│   ├── app/
│   │   ├── (site)/           # Public site routes
│   │   ├── (admin)/          # Admin console routes
│   │   ├── components/       # Shared components
│   │   ├── lib/              # Utilities and helpers
│   │   ├── emails/           # Email templates
│   │   └── actions.ts        # Server actions
│   └── components/
│       └── ui/               # Reusable UI primitives
├── prisma/
│   └── schema.prisma         # Database schema
├── scripts/
│   └── sitemap-sources.js    # Dynamic sitemap generation
├── public/                   # Static assets and sitemap
├── package.json
├── next.config.ts
├── tsconfig.json
├── middleware.ts             # Next.js middleware
└── WARP.md                   # Development guide
```

## Getting Started

### Prerequisites
- Node.js 18+ (recommended)
- npm, yarn, pnpm, or bun
- PostgreSQL database

### Installation

1. Clone the repository:
```bash
git clone https://github.com/KhanSayeem/InsightSetter.git
cd InsightSetter
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
Create a `.env.local` file in the root directory with:
```env
DATABASE_URL=postgresql://user:password@localhost:5432/insightsetter
ADMIN_PASSWORD=your-secure-password
RESEND_API_KEY=your-resend-api-key
RESEND_FROM_EMAIL=noreply@example.com
SITEMAP_BASE_URL=https://insightsetter.manacorp.org
APP_ORIGIN=https://insightsetter.manacorp.org  # Optional
```

4. Set up the database:
```bash
npx prisma migrate dev
npm run seed  # Optional: seed with initial data
```

### Running the Application

#### Development
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

#### Production Build
```bash
# Set environment variables first
export SITEMAP_BASE_URL="https://insightsetter.manacorp.org"  # Linux/macOS
# or
$env:SITEMAP_BASE_URL = "https://insightsetter.manacorp.org"  # Windows PowerShell

npm run build
npm start
```

## Key Features & Usage

### Public Site
- **Home Page**: Browse published articles
- **Submit Article**: `/submit` - Submit new articles for editorial review
- **Subscribe**: Newsletter subscription form

### Admin Console
- **URL**: `/admin`
- **Authentication**: Login with `ADMIN_PASSWORD`
- **Features**:
  - View pending article submissions
  - Publish, reject, or delete articles
  - Manually submit articles to the platform
  - Send newsletter digests to subscribers

### API Endpoints
- Server actions handle all mutations (submit, publish, delete, subscribe)
- Dynamic routes for published article pages
- Newsletter signup and digest distribution

## Database Schema

### Models

**Article**
- `id`: Primary key
- `title`: Article title
- `slug`: URL-friendly identifier
- `content`: Article body
- `status`: PENDING, PUBLISHED, REJECTED
- `createdAt`, `updatedAt`: Timestamps

**Subscriber**
- `id`: Primary key
- `email`: Subscriber email address
- `status`: ACTIVE, UNSUBSCRIBED
- `subscribedAt`: Subscription timestamp

## Development

### Available Scripts
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint
- `npm run seed` - Seed database (optional)

### TypeScript
```bash
npx tsc -p tsconfig.json --noEmit
```

### Sitemap Generation
```bash
npm run sitemap -- --domain=https://insightsetter.manacorp.org --out=./public/sitemap.xml
```

## Authentication

### Admin Auth
- **Type**: Password-only (no user management)
- **Security**:
  - SHA256 password hashing
  - Constant-time comparison to prevent timing attacks
  - httpOnly secure cookie (`insightsetter-admin`)
  - 12-hour session expiration
  - CSRF protection via Next.js middleware

## Email System

Uses Resend for transactional emails:
- **Welcome Email**: Sent when user subscribes
- **Digest Emails**: Curated articles sent to active subscribers

Email templates are simple function-based in `/src/emails/`

## Styling

- **Framework**: Tailwind CSS v4
- **Global Styles**: `/src/app/globals.css`
- **Theme**: Light/Dark mode toggle
- **Storage**: localStorage with key `insightsetter-theme`
- **Utilities**: CVA (class-variance-authority), clsx, tailwind-merge

## Performance Optimizations

- React Compiler enabled for automatic memoization
- Next.js Image Optimization
- Static Site Generation (SSG) for published articles
- Incremental Static Regeneration (ISR)
- Server Components for data fetching
- Prisma optimizations with external package configuration

## Deployment

### Vercel (Recommended)
1. Push code to GitHub
2. Connect repository to Vercel
3. Set environment variables in Vercel dashboard
4. Deploy

### Other Platforms
Ensure the platform supports:
- Node.js 18+
- PostgreSQL database
- Environment variable configuration

## Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is open source and available under the MIT License.

## Support

For issues, questions, or suggestions, please open an issue on GitHub.

## Author

**Khan Sayeem** - [@KhanSayeem](https://github.com/KhanSayeem)

---

**Note**: Ensure all required environment variables are set before running the application. See WARP.md for additional development guidance.