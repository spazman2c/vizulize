# Vizulize - Technical Implementation Plan

> **Status**: Planning Phase
> **Target**: 90-day MVP delivery
> **Primary Platform**: Desktop (with mobile-responsive design)

---

## Table of Contents

1. [Tech Stack & Architecture](#tech-stack--architecture)
2. [Project Structure](#project-structure)
3. [Database Schema](#database-schema)
4. [API Design](#api-design)
5. [Frontend Architecture](#frontend-architecture)
6. [AI/ML Pipeline](#aiml-pipeline)
7. [Implementation Phases](#implementation-phases)
8. [Mobile Considerations](#mobile-considerations)
9. [Testing Strategy](#testing-strategy)
10. [Deployment & DevOps](#deployment--devops)
11. [Security & Compliance](#security--compliance)

---

## Tech Stack & Architecture

### Frontend
- **Framework**: Next.js 14+ (App Router)
- **Language**: TypeScript 5+
- **Styling**: Tailwind CSS 3+
- **UI Components**: shadcn/ui
- **State Management**: Zustand + React Query
- **Canvas/WebGL**: Fabric.js or Konva.js for masking
- **Image Handling**: Sharp (server), Browser Canvas API (client)
- **Forms**: React Hook Form + Zod validation
- **Animations**: Framer Motion

### Backend
- **Runtime**: Node.js 20+ LTS
- **Framework**: Next.js API Routes + tRPC
- **ORM**: Prisma
- **Database**: PostgreSQL 15+ (Neon or Supabase)
- **Cache/Queue**: Redis (Upstash)
- **Job Processing**: BullMQ
- **File Storage**: Cloudflare R2 or AWS S3
- **WebSockets**: Socket.io for real-time progress

### AI/ML Infrastructure
- **Inference Platform**: Replicate or Modal.com (abstraction layer)
- **Primary Model**: Stable Diffusion XL or Flux for img2img/inpainting
- **Segmentation**: SAM (Segment Anything Model) via API
- **Fallback/Secondary**: Ideogram API, Fal.ai
- **Image Processing**: Sharp, node-canvas

### Auth & Payments
- **Authentication**: Clerk or NextAuth.js (Google, Apple OAuth)
- **Payments**: Stripe (subscriptions + one-time credits)
- **Email**: Resend or SendGrid

### DevOps & Monitoring
- **Hosting**: Vercel (frontend + API) + Cloudflare Workers (optional edge functions)
- **CDN**: Cloudflare
- **Monitoring**: Sentry, Vercel Analytics
- **Logging**: Axiom or Better Stack
- **Feature Flags**: Vercel Feature Flags or Unleash

---

## Project Structure

```
vizulize/
├── .github/
│   └── workflows/              # CI/CD pipelines
├── apps/
│   └── web/                    # Next.js application
│       ├── app/                # App router pages
│       │   ├── (auth)/         # Auth pages (sign-in, sign-up)
│       │   ├── (marketing)/    # Landing, pricing, about
│       │   ├── (dashboard)/    # Main app (projects, editor)
│       │   ├── api/            # API routes
│       │   └── layout.tsx
│       ├── components/
│       │   ├── ui/             # shadcn components
│       │   ├── editor/         # Canvas, mask tools, prompts
│       │   ├── projects/       # Project list, cards
│       │   ├── results/        # Compare view, slider, grid
│       │   └── shared/         # Common components
│       ├── lib/
│       │   ├── db/             # Prisma client
│       │   ├── ai/             # AI service abstraction
│       │   ├── storage/        # R2/S3 helpers
│       │   ├── auth/           # Auth config
│       │   ├── stripe/         # Payment logic
│       │   └── utils/          # Helpers
│       ├── hooks/              # Custom React hooks
│       ├── stores/             # Zustand stores
│       ├── types/              # TypeScript types
│       └── public/             # Static assets
├── packages/
│   ├── config/                 # Shared configs (eslint, ts)
│   ├── ui/                     # Shared component library (optional)
│   └── validators/             # Zod schemas
├── workers/
│   └── image-processor/        # Background job worker
│       ├── jobs/
│       │   ├── segmentation.ts
│       │   ├── generation.ts
│       │   └── postprocess.ts
│       └── index.ts
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
├── scripts/                    # Dev scripts, migrations
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── docs/                       # Additional documentation
├── CONTEXT.md
├── PLAN.md
├── package.json
├── turbo.json                  # Monorepo config (optional)
└── .env.example
```

---

## Database Schema

### Core Tables

```prisma
// prisma/schema.prisma

model User {
  id            String    @id @default(cuid())
  email         String    @unique
  name          String?
  avatar        String?
  role          UserRole  @default(FREE)
  credits       Int       @default(10)

  // OAuth
  oauthProvider String?
  oauthId       String?

  // Subscription
  stripeCustomerId       String?   @unique
  stripeSubscriptionId   String?   @unique
  subscriptionTier       Tier?     @default(FREE)
  subscriptionStatus     String?
  currentPeriodEnd       DateTime?

  // Metadata
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
  lastActiveAt  DateTime  @default(now())

  // Relations
  projects      Project[]
  renders       Render[]
  transactions  Transaction[]
  feedback      Feedback[]
}

model Project {
  id          String   @id @default(cuid())
  userId      String
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  name        String
  description String?
  mode        ProjectMode  // EXTERIOR | YARD | INTERIOR

  // Original image
  originalImageUrl      String
  originalImageKey      String
  originalImageWidth    Int
  originalImageHeight   Int

  // Metadata
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  archivedAt  DateTime?

  // Relations
  renders     Render[]

  @@index([userId, createdAt])
}

model Render {
  id          String   @id @default(cuid())
  projectId   String
  project     Project  @relation(fields: [projectId], references: [id], onDelete: Cascade)
  userId      String
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  // Generation params
  prompt          String   @db.Text
  negativePrompt  String?  @db.Text
  materials       Json?    // Structured materials/colors
  seed            String?
  modelVersion    String

  // Masks
  maskDataUrl     String?  @db.Text
  maskKey         String?
  segments        Json?    // Segmentation metadata

  // Output
  status          RenderStatus  @default(PENDING)
  outputImageUrl  String?
  outputImageKey  String?
  variations      Json?         // Array of variation URLs

  // Metrics
  generationTimeMs  Int?
  creditsUsed       Int      @default(3)

  // User actions
  isFavorite      Boolean  @default(false)
  userNotes       String?
  feedbackRating  Int?     // 1-5

  // Metadata
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt

  @@index([userId, createdAt])
  @@index([projectId, createdAt])
}

model Transaction {
  id              String   @id @default(cuid())
  userId          String
  user            User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  type            TransactionType  // CREDIT_PURCHASE | SUBSCRIPTION | RENDER_DEDUCT
  amount          Int              // Credits or cents
  description     String

  stripePaymentId String?
  metadata        Json?

  createdAt       DateTime @default(now())

  @@index([userId, createdAt])
}

model Feedback {
  id        String   @id @default(cuid())
  userId    String?
  user      User?    @relation(fields: [userId], references: [id], onDelete: SetNull)
  renderId  String?

  type      FeedbackType  // QUALITY | BUG | FEATURE | OTHER
  rating    Int?          // 1-5
  message   String        @db.Text

  resolved  Boolean  @default(false)
  createdAt DateTime @default(now())

  @@index([type, createdAt])
}

// Enums
enum UserRole {
  FREE
  STARTER
  PRO
  BUSINESS
  ADMIN
}

enum Tier {
  FREE
  STARTER
  PRO
  BUSINESS
}

enum ProjectMode {
  EXTERIOR
  YARD
  INTERIOR
}

enum RenderStatus {
  PENDING
  PROCESSING
  SEGMENTING
  GENERATING
  POSTPROCESSING
  COMPLETED
  FAILED
}

enum TransactionType {
  CREDIT_PURCHASE
  SUBSCRIPTION
  RENDER_DEDUCT
  REFUND
}

enum FeedbackType {
  QUALITY
  BUG
  FEATURE
  OTHER
}
```

---

## API Design

### REST/tRPC Endpoints

#### Authentication
- `POST /api/auth/signup` - Create account
- `POST /api/auth/signin` - Sign in
- `POST /api/auth/signout` - Sign out
- `GET /api/auth/session` - Get current session

#### Projects
- `GET /api/projects` - List user projects (paginated)
- `POST /api/projects` - Create new project
- `GET /api/projects/:id` - Get project details
- `PATCH /api/projects/:id` - Update project
- `DELETE /api/projects/:id` - Delete project (soft delete)

#### Uploads
- `POST /api/upload/presign` - Get presigned URL for image upload
- `POST /api/upload/confirm` - Confirm upload and create project

#### Renders
- `POST /api/renders` - Create new render job
- `GET /api/renders/:id` - Get render status/result
- `GET /api/renders/:id/progress` - WebSocket for real-time updates
- `PATCH /api/renders/:id` - Update (favorite, notes)
- `POST /api/renders/:id/retry` - Retry failed render

#### AI Services
- `POST /api/ai/segment` - Semantic segmentation
- `POST /api/ai/generate` - Image generation (queued)
- `GET /api/ai/models` - List available models

#### Materials Catalog
- `GET /api/materials` - Get materials by category
- `GET /api/materials/search` - Search materials

#### User & Credits
- `GET /api/user/me` - Current user + credits
- `PATCH /api/user/me` - Update profile
- `GET /api/user/transactions` - Credit transaction history

#### Billing
- `POST /api/billing/checkout` - Create Stripe checkout session
- `POST /api/billing/portal` - Create customer portal session
- `POST /api/billing/webhook` - Stripe webhooks
- `POST /api/credits/purchase` - Buy credit pack

#### Sharing & Export
- `POST /api/share/:renderId` - Create share link
- `GET /api/share/:token` - Public render view
- `GET /api/export/:renderId` - Download high-res export

#### Admin
- `GET /api/admin/stats` - Usage statistics
- `GET /api/admin/feedback` - View feedback
- `PATCH /api/admin/users/:id` - Manage users

---

## Frontend Architecture

### Page Structure

#### Marketing Pages
- `/` - Landing page (hero, features, examples, pricing CTA)
- `/pricing` - Pricing tiers + credit packs
- `/examples` - Gallery of before/after examples
- `/about` - Team, mission, contact
- `/legal/terms` - Terms of service
- `/legal/privacy` - Privacy policy

#### Authentication
- `/auth/signin` - Sign in page
- `/auth/signup` - Sign up page
- `/auth/forgot-password` - Password reset

#### Dashboard (Protected)
- `/dashboard` - Projects overview (grid/list)
- `/dashboard/new` - Create new project flow
- `/dashboard/projects/:id` - Project detail view
- `/dashboard/projects/:id/editor` - Main editor interface
- `/dashboard/projects/:id/results` - Compare/export results
- `/dashboard/settings` - User settings, billing
- `/dashboard/credits` - Purchase credits

### Key UI Components

#### Editor Interface (Desktop-Primary, Mobile-Responsive)

**Desktop Layout (1280px+)**
```
┌─────────────────────────────────────────────────────────┐
│  Header: Logo | Project Name | Credits | User Menu      │
├──────────────┬──────────────────────────────────────────┤
│              │                                          │
│  Tools       │         Canvas View                     │
│  Panel       │       (Image + Masks)                   │
│              │                                          │
│  • Upload    │                                          │
│  • Mode      │                                          │
│  • Prompt    │                                          │
│  • Materials │                                          │
│  • Mask      │                                          │
│  • Generate  │                                          │
│              │                                          │
│              │                                          │
├──────────────┴──────────────────────────────────────────┤
│  Status Bar: Progress | Actions (Save, Export)         │
└─────────────────────────────────────────────────────────┘
```

**Mobile Layout (< 768px)**
```
┌─────────────────────┐
│  Header (Compact)   │
├─────────────────────┤
│                     │
│   Canvas View       │
│   (Touch-enabled)   │
│                     │
├─────────────────────┤
│  Collapsible Tools  │
│  (Bottom Sheet)     │
└─────────────────────┘
```

### Component Architecture

```typescript
// components/editor/EditorCanvas.tsx
- Handles image display, zoom, pan
- Mask overlay rendering
- Touch/mouse interactions
- Responsive scaling

// components/editor/PromptBuilder.tsx
- Mode selection (Exterior/Yard/Interior)
- Surface element selector
- Material/style pickers
- Color palette
- Natural language prompt input

// components/editor/MaskingTools.tsx
- Brush tool (add/remove)
- Auto-segment triggers
- Mask opacity slider
- Clear/reset

// components/results/CompareView.tsx
- Grid view (3-6 variations)
- Before/After slider (react-compare-slider)
- Favorite/notes UI
- Export options

// components/projects/ProjectCard.tsx
- Thumbnail preview
- Project metadata
- Quick actions

// components/shared/CreditDisplay.tsx
- Credit balance
- Usage indicator
- Purchase CTA
```

### State Management Strategy

**Zustand Stores**:
```typescript
// stores/editorStore.ts
interface EditorState {
  currentImage: Image | null
  mode: ProjectMode
  prompt: PromptData
  masks: MaskLayer[]
  selectedElements: string[]
  canvasState: CanvasState
  // Actions
  setImage: (img: Image) => void
  updatePrompt: (data: Partial<PromptData>) => void
  addMask: (mask: MaskLayer) => void
  // ...
}

// stores/projectStore.ts
interface ProjectState {
  projects: Project[]
  currentProject: Project | null
  // Actions
  fetchProjects: () => Promise<void>
  createProject: (data: CreateProjectInput) => Promise<Project>
  // ...
}

// stores/userStore.ts
interface UserState {
  user: User | null
  credits: number
  subscription: Subscription | null
  // Actions
  fetchUser: () => Promise<void>
  updateCredits: (amount: number) => void
}
```

**React Query** for server state:
- Projects list
- Render results
- User profile
- Materials catalog

---

## AI/ML Pipeline

### Architecture

```
User Action → API → Job Queue (Redis/BullMQ) → Worker → AI Service → Post-Process → Storage → User
```

### Pipeline Stages

#### Stage 1: Upload & Preprocessing
```typescript
// Input: Raw image upload
// Output: Cleaned, oriented, resized image

const preprocessImage = async (file: File) => {
  // 1. EXIF strip (privacy)
  // 2. Orientation correction
  // 3. Resize to max 2048px longest side
  // 4. Format normalization (JPEG/PNG)
  // 5. Upload to R2/S3
  // 6. Return URL + metadata
}
```

#### Stage 2: Scene Detection & Segmentation
```typescript
// Input: Preprocessed image URL
// Output: Segmentation masks (sky, walls, roof, ground, etc.)

const segmentImage = async (imageUrl: string, mode: ProjectMode) => {
  // 1. Call segmentation API (SAM, DeepLab, or custom)
  // 2. Return semantic masks as JSON + mask images
  // 3. Cache masks for reuse
}

// Example output:
{
  "segments": {
    "sky": { "mask": "base64...", "bbox": [...], "confidence": 0.95 },
    "walls": { "mask": "base64...", "bbox": [...], "confidence": 0.89 },
    "roof": { "mask": "base64...", "bbox": [...], "confidence": 0.92 },
    // ...
  }
}
```

#### Stage 3: Prompt Engineering
```typescript
// Input: User intent (structured + NLP)
// Output: Optimized diffusion prompt + negative prompt

const buildPrompt = (userIntent: PromptData, mode: ProjectMode) => {
  const { surfaces, materials, colors, style } = userIntent

  // Construct positive prompt
  const positive = `
    Professional architectural visualization, ${mode.toLowerCase()} view.
    ${surfaces.map(s => `${s.element}: ${s.material} in ${s.color}`).join(', ')}.
    Style: ${style}.
    High quality, realistic lighting, 4k resolution.
  `.trim()

  // Construct negative prompt
  const negative = `
    low quality, blurry, distorted, cartoon, anime, people, cars,
    deformed structures, unrealistic colors, overexposed
  `.trim()

  return { positive, negative }
}
```

#### Stage 4: Image Generation (Inpainting)
```typescript
// Input: Original image + masks + prompt
// Output: 3-6 variations

const generateVariations = async (params: GenerateParams) => {
  const { imageUrl, masks, prompt, negativePrompt, count = 3 } = params

  // Call AI service (Replicate, Modal, etc.)
  const results = await aiService.inpaint({
    image: imageUrl,
    mask: masks.combined, // Merged mask
    prompt: prompt,
    negative_prompt: negativePrompt,
    num_outputs: count,
    guidance_scale: 7.5,
    num_inference_steps: 50,
    // Model-specific params
  })

  return results.map(r => ({
    url: r.output,
    seed: r.seed,
    model: r.model_version
  }))
}
```

#### Stage 5: Post-Processing
```typescript
// Input: Generated variations
// Output: Enhanced, watermarked images

const postProcess = async (images: string[]) => {
  return Promise.all(images.map(async (url) => {
    const buffer = await fetchImage(url)

    // 1. Color correction
    // 2. Edge refinement
    // 3. Add watermark (for free tier)
    // 4. Compress for web
    // 5. Upload final version

    const processed = await sharp(buffer)
      .resize({ width: 2048, withoutEnlargement: true })
      .composite([{ input: watermarkBuffer, gravity: 'southeast' }])
      .jpeg({ quality: 90 })
      .toBuffer()

    return uploadToStorage(processed)
  }))
}
```

### AI Service Abstraction Layer

```typescript
// lib/ai/providers/base.ts
interface AIProvider {
  name: string
  inpaint(params: InpaintParams): Promise<InpaintResult[]>
  segment(params: SegmentParams): Promise<SegmentResult>
}

// lib/ai/providers/replicate.ts
class ReplicateProvider implements AIProvider {
  // Implementation
}

// lib/ai/providers/modal.ts
class ModalProvider implements AIProvider {
  // Implementation
}

// lib/ai/client.ts
class AIClient {
  private provider: AIProvider

  constructor(providerName: string) {
    this.provider = this.getProvider(providerName)
  }

  async inpaint(params: InpaintParams) {
    // Add retry logic, fallbacks, monitoring
    return this.provider.inpaint(params)
  }
}
```

---

## Implementation Phases

### Phase 0: Foundation (Week 1-2)

**Goals**: Project setup, core infrastructure, design system

**Tasks**:
- [ ] Initialize Next.js project with TypeScript
- [ ] Set up Tailwind + shadcn/ui
- [ ] Configure Prisma + PostgreSQL
- [ ] Set up Redis (Upstash)
- [ ] Configure R2/S3 storage
- [ ] Design system tokens (colors, spacing, typography)
- [ ] Landing page (hero, value prop, CTA)
- [ ] Authentication setup (Clerk/NextAuth)
- [ ] Basic user dashboard layout
- [ ] Set up Vercel deployment
- [ ] Configure monitoring (Sentry)

**Deliverables**:
- Working landing page
- Auth flow (sign up/in)
- Empty dashboard state

---

### Phase 1: Upload & Project Management (Week 3-4)

**Goals**: Users can create projects and upload images

**Tasks**:
- [ ] Implement image upload flow (drag-drop, file picker)
- [ ] EXIF stripping + preprocessing
- [ ] Presigned URL generation
- [ ] Project CRUD operations
- [ ] Project list view (grid/list toggle)
- [ ] Project detail page
- [ ] Image viewer component
- [ ] Delete/archive projects
- [ ] Responsive project cards (mobile)
- [ ] Loading states + error handling

**Deliverables**:
- Users can create projects
- Images are uploaded and displayed
- Projects can be managed

---

### Phase 2: Editor Canvas & Masking (Week 5-6)

**Goals**: Interactive canvas with masking tools

**Tasks**:
- [ ] Canvas component with zoom/pan (desktop + touch)
- [ ] Brush tool for mask painting
- [ ] Eraser tool
- [ ] Mask layer management (add/remove/toggle)
- [ ] Mask opacity controls
- [ ] Undo/redo stack
- [ ] Auto-segmentation API integration
- [ ] Segment preview overlay
- [ ] Responsive canvas (mobile bottom sheet UI)
- [ ] Save/load mask state

**Deliverables**:
- Working editor canvas
- Manual + auto masking
- Mobile-friendly masking tools

---

### Phase 3: Prompt Builder & Materials (Week 6-7)

**Goals**: Guided prompt UI with materials catalog

**Tasks**:
- [ ] Mode selector (Exterior/Yard/Interior)
- [ ] Surface element selector (checkboxes/chips)
- [ ] Materials database/catalog setup
- [ ] Material search + filtering
- [ ] Color picker component
- [ ] Style presets (modern, farmhouse, etc.)
- [ ] Natural language prompt input (optional enhancement)
- [ ] Prompt preview/summary
- [ ] Responsive prompt builder (mobile accordion)
- [ ] Save prompt templates

**Deliverables**:
- Functional prompt builder
- Materials catalog integrated
- User-friendly material/color selection

---

### Phase 4: AI Pipeline & Generation (Week 7-9)

**Goals**: End-to-end image generation pipeline

**Tasks**:
- [ ] AI service abstraction layer
- [ ] Replicate/Modal integration
- [ ] Job queue setup (BullMQ)
- [ ] Worker for background processing
- [ ] Segmentation API integration
- [ ] Prompt engineering logic
- [ ] Inpainting API calls
- [ ] Variation generation (3-6 outputs)
- [ ] Post-processing pipeline (watermark, compress)
- [ ] Real-time progress updates (WebSocket)
- [ ] Error handling + retries
- [ ] Generation monitoring/logging

**Deliverables**:
- Working generation pipeline
- Users can generate renders
- Real-time progress feedback

---

### Phase 5: Results & Comparison (Week 9-10)

**Goals**: View, compare, and manage render results

**Tasks**:
- [ ] Results grid view (3-6 variations)
- [ ] Before/After slider component
- [ ] Lightbox/modal for full-screen view
- [ ] Favorite/star renders
- [ ] Add notes to renders
- [ ] Download high-res images
- [ ] Share link generation
- [ ] Public share page (with watermark)
- [ ] Render history (per project)
- [ ] Responsive comparison view (mobile swipe)

**Deliverables**:
- Compare view UI
- Export functionality
- Share links

---

### Phase 6: Credits & Billing (Week 10-11)

**Goals**: Stripe integration for subscriptions + credits

**Tasks**:
- [ ] Stripe account setup
- [ ] Product/pricing configuration in Stripe
- [ ] Checkout session API
- [ ] Subscription webhooks
- [ ] Credit deduction logic
- [ ] Transaction history
- [ ] Credit purchase flow
- [ ] Customer portal integration
- [ ] Credit display component (global header)
- [ ] Low credit warnings
- [ ] Rate limiting by tier
- [ ] Upgrade/downgrade flows

**Deliverables**:
- Working payment system
- Credit system operational
- Subscription management

---

### Phase 7: Quality & Polish (Week 11-12)

**Goals**: Refinement, UX improvements, quality controls

**Tasks**:
- [ ] Render quality feedback UI
- [ ] Generation retry logic
- [ ] Perspective/horizon checks
- [ ] Color harmony validation
- [ ] Sample projects for onboarding
- [ ] Interactive tutorial/walkthrough
- [ ] Email notifications (render complete)
- [ ] Performance optimization (image lazy load, code splitting)
- [ ] Mobile UX refinements
- [ ] Accessibility audit (WCAG 2.2 AA)
- [ ] Error state improvements
- [ ] Loading skeleton screens

**Deliverables**:
- Polished UX
- Quality controls active
- Onboarding experience

---

### Phase 8: Beta Testing & Iteration (Week 12-13)

**Goals**: Private beta with 20 pros, gather feedback

**Tasks**:
- [ ] Invite system for beta users
- [ ] Feedback collection form
- [ ] Analytics implementation (PostHog/Mixpanel)
- [ ] A/B testing setup (pricing, prompts)
- [ ] Bug fixes from beta feedback
- [ ] Performance monitoring
- [ ] Content moderation rules
- [ ] Terms of Service + Privacy Policy
- [ ] GDPR compliance (cookie consent, data deletion)
- [ ] Security audit
- [ ] Load testing

**Deliverables**:
- Beta launch
- Feedback incorporated
- Production-ready app

---

### Phase 9: Public Launch Prep (Week 13+)

**Goals**: Marketing site, waitlist, public launch

**Tasks**:
- [ ] Finalize pricing page
- [ ] SEO optimization (meta tags, sitemap, robots.txt)
- [ ] Social media assets (before/after examples)
- [ ] Waitlist landing page
- [ ] Email drip campaign setup
- [ ] Referral program (optional)
- [ ] Blog/content (SEO-driven)
- [ ] Press kit
- [ ] Launch on Product Hunt/HN
- [ ] Customer support setup (Intercom/Crisp)

**Deliverables**:
- Public launch
- Marketing assets ready
- Growth loops active

---

## Mobile Considerations

### Design Principles
1. **Desktop-First, Mobile-Optimized**: Build for desktop workflows, then adapt for mobile
2. **Touch-Friendly**: Minimum 44x44px tap targets
3. **Progressive Enhancement**: Core features work on mobile, advanced tools shine on desktop
4. **Responsive Canvas**: Pinch-to-zoom, two-finger pan on mobile
5. **Bottom Sheets**: Mobile tools in bottom drawers (not sidebars)

### Mobile-Specific Features
- **Simplified Masking**: Auto-segmentation preferred over manual brush on mobile
- **Gesture Support**: Swipe between variations, pinch to zoom canvas
- **Camera Upload**: Direct camera access on mobile browsers
- **Offline-First**: Save project state locally, sync when online
- **Performance**: Lazy load images, reduce canvas resolution on low-end devices

### Breakpoints
```css
/* Tailwind config */
sm: 640px   // Small tablets (portrait)
md: 768px   // Tablets (landscape), small laptops
lg: 1024px  // Laptops
xl: 1280px  // Desktops
2xl: 1536px // Large desktops
```

### Mobile Navigation
```
Mobile:
  - Bottom tab bar (Projects | Editor | Settings)
  - Hamburger menu for secondary actions

Desktop:
  - Top nav bar (Logo | Projects | Credits | User)
  - Sidebar for editor tools
```

---

## Testing Strategy

### Unit Tests (Vitest)
- Utility functions (image processing, prompt building)
- Zustand stores
- API route handlers
- Validation schemas (Zod)

### Integration Tests (Playwright)
- API endpoint flows
- Auth flows
- Payment flows (Stripe test mode)
- Job queue processing

### E2E Tests (Playwright)
- Critical user journeys:
  - Sign up → Create project → Upload → Generate → Compare → Export
  - Purchase credits → Generate render
  - Subscribe → Verify tier benefits
- Mobile-specific flows (viewport emulation)

### Visual Regression Tests (Chromatic or Percy)
- Component library (shadcn customizations)
- Key pages (landing, dashboard, editor)
- Before/After comparisons

### Performance Tests
- Lighthouse CI (target: 90+ performance score)
- Load testing (k6) for API under traffic
- Image optimization checks

---

## Deployment & DevOps

### Hosting Architecture

**Vercel (Primary)**:
- Next.js app (frontend + API routes)
- Edge functions for auth checks
- Automatic preview deployments
- CDN for static assets

**Cloudflare (Optional)**:
- DNS
- R2 for image storage
- Workers for image optimization

**Database & Cache**:
- Neon (serverless Postgres) or Supabase
- Upstash Redis (serverless)

**Worker Services**:
- Modal.com or Fly.io for BullMQ workers
- Replicate for AI inference

### CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/ci.yml
name: CI/CD

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm ci
      - run: npm run test:unit
      - run: npm run test:integration

  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npx playwright install
      - run: npm run test:e2e

  deploy:
    needs: [lint, test]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: vercel/actions/deploy@v1
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
```

### Environment Variables

```bash
# .env.example

# App
NEXT_PUBLIC_APP_URL=https://vizulize.com
NEXT_PUBLIC_APP_NAME=Vizulize

# Database
DATABASE_URL=postgresql://...
DIRECT_URL=postgresql://... # For migrations

# Redis
REDIS_URL=redis://...

# Storage
R2_ACCOUNT_ID=...
R2_ACCESS_KEY_ID=...
R2_SECRET_ACCESS_KEY=...
R2_BUCKET_NAME=vizulize-images
R2_PUBLIC_URL=https://images.vizulize.com

# Auth
NEXTAUTH_URL=https://vizulize.com
NEXTAUTH_SECRET=...
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
APPLE_CLIENT_ID=...
APPLE_CLIENT_SECRET=...

# Stripe
STRIPE_SECRET_KEY=sk_...
STRIPE_WEBHOOK_SECRET=whsec_...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_...

# AI Services
REPLICATE_API_TOKEN=r8_...
MODAL_API_KEY=...

# Monitoring
SENTRY_DSN=...
SENTRY_AUTH_TOKEN=...

# Email
RESEND_API_KEY=...
```

### Monitoring & Observability

**Sentry**: Error tracking, performance monitoring
**Vercel Analytics**: Page views, Web Vitals
**Axiom/Better Stack**: Structured logging
**Stripe Dashboard**: Payment metrics
**Posthog/Mixpanel**: Product analytics

### Backup & Disaster Recovery

- **Database**: Daily automated backups (Neon/Supabase)
- **Images**: S3 versioning enabled, lifecycle policies
- **Config**: Infrastructure as Code (Terraform/Pulumi optional)

---

## Security & Compliance

### Security Measures

1. **Input Validation**: Zod schemas on all API inputs
2. **Image Upload**:
   - File type validation (JPEG, PNG, HEIC only)
   - Max file size: 20MB
   - EXIF stripping (privacy)
   - Virus scanning (ClamAV optional)
3. **Content Moderation**:
   - Banned keywords list
   - AI safety filter (pre/post generation)
4. **Rate Limiting**:
   - API: 100 req/min per IP
   - Uploads: 10/hour for free tier
5. **Authentication**:
   - OAuth only (no passwords to manage)
   - Session expiry: 30 days
6. **Authorization**:
   - Row-level security (user owns project)
   - API middleware checks
7. **CSRF Protection**: Next.js built-in
8. **SQL Injection**: Prisma parameterized queries
9. **XSS**: React auto-escaping + CSP headers

### Compliance

**GDPR (EU)**:
- Cookie consent banner
- Data export API
- Right to deletion (cascade deletes)
- Data Processing Agreement (DPA)

**CCPA (California)**:
- Privacy policy with opt-out
- Data sale disclosure (n/a)

**WCAG 2.2 AA**:
- Keyboard navigation
- Screen reader support
- Color contrast ratios
- Focus indicators

**Terms & Policies**:
- Terms of Service
- Privacy Policy
- Acceptable Use Policy
- Copyright/IP policy (user owns uploads)

---

## Success Criteria (MVP)

### Technical
- ✅ 99.9% uptime
- ✅ < 90s time to first render
- ✅ < 2s page load (desktop)
- ✅ Lighthouse score: 90+ (performance, accessibility)
- ✅ Zero critical security vulnerabilities

### Product
- ✅ Users can upload images
- ✅ Auto-segmentation works on 80%+ of images
- ✅ Generate 3-6 variations with quality feedback > 4/5
- ✅ Export high-res images
- ✅ Share public links
- ✅ Credit system operational
- ✅ Stripe payments working

### Business
- ✅ 30%+ save/share rate
- ✅ 5-10% free-to-paid conversion
- ✅ CSAT ≥ 4.3/5
- ✅ 20+ beta users providing feedback
- ✅ < 6% monthly churn

---

## Open Questions & Decisions Needed

### Technical Decisions
- [ ] **AI Provider**: Replicate vs Modal vs self-hosted?
- [ ] **Segmentation**: SAM API, DeepLab, or train custom model?
- [ ] **Model**: SDXL, Flux, Ideogram, or combination?
- [ ] **Auth**: Clerk vs NextAuth.js?
- [ ] **Storage**: Cloudflare R2 vs AWS S3?
- [ ] **Database**: Neon vs Supabase vs Planetscale?

### Product Decisions
- [ ] **Free tier limits**: 10 credits = how many renders? (current: 3-5)
- [ ] **Watermark placement**: Corner vs center vs edge?
- [ ] **Max variations**: Always 3-6, or user-selectable?
- [ ] **MLS import**: Build scraper or partner with API provider?
- [ ] **Multi-view**: Defer to v2 or MVP must-have?

### Business Decisions
- [ ] **Pricing finalization**: $12/$39/$149 or adjust?
- [ ] **Refund policy**: 7-day money back?
- [ ] **Affiliate program**: 20% rev share for pros?
- [ ] **Enterprise tier**: Custom pricing + SLA?

---

## Risk Mitigation

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| AI model quality issues | High | Medium | Multi-provider abstraction, A/B testing, fallbacks |
| High inference costs | High | Medium | Tiered quality, queueing, cost monitoring |
| Slow generation times | Medium | High | Set expectations (90s), progress bar, async processing |
| Poor mobile UX | Medium | Low | Mobile-first design, responsive testing, touch gestures |
| Security breach | High | Low | Penetration testing, regular audits, minimal data retention |
| Stripe integration bugs | Medium | Low | Extensive test mode testing, webhook monitoring |
| GDPR non-compliance | High | Low | Legal review, DPA template, data export/delete APIs |

---

## Next Steps

1. **Week 1**: Finalize tech stack decisions (AI provider, auth, storage)
2. **Week 1-2**: Set up project foundation, landing page, auth
3. **Week 3**: Begin Phase 1 (upload & project management)
4. **Week 4**: User testing of upload flow
5. **Week 5-6**: Phase 2 (editor canvas)
6. **Week 7-9**: Phase 4 (AI pipeline) - CRITICAL PATH
7. **Week 10-11**: Phase 6 (billing)
8. **Week 12**: Beta testing
9. **Week 13**: Launch prep

---

## Appendix: Key Dependencies

```json
{
  "dependencies": {
    "next": "^14.2.0",
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "typescript": "^5.4.0",

    "@prisma/client": "^5.12.0",
    "prisma": "^5.12.0",

    "tailwindcss": "^3.4.0",
    "@radix-ui/react-*": "latest",
    "class-variance-authority": "^0.7.0",
    "clsx": "^2.1.0",
    "tailwind-merge": "^2.2.0",

    "zustand": "^4.5.0",
    "@tanstack/react-query": "^5.28.0",
    "react-hook-form": "^7.51.0",
    "zod": "^3.22.0",

    "stripe": "^14.21.0",
    "@stripe/stripe-js": "^3.0.0",

    "next-auth": "^4.24.0",

    "sharp": "^0.33.0",
    "fabric": "^5.3.0",
    "react-compare-slider": "^3.0.0",
    "framer-motion": "^11.0.0",

    "bullmq": "^5.4.0",
    "ioredis": "^5.3.0",

    "replicate": "^0.29.0",

    "@sentry/nextjs": "^7.109.0",
    "posthog-js": "^1.114.0"
  },
  "devDependencies": {
    "@playwright/test": "^1.42.0",
    "vitest": "^1.4.0",
    "eslint": "^8.57.0",
    "prettier": "^3.2.0"
  }
}
```

---

**Document Version**: 1.0
**Last Updated**: 2025-10-06
**Owner**: Engineering Team
**Status**: Draft - Pending Review
