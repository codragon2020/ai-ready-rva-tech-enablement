# AI-Ready RVA — Functional Specification

**Version:** 1.0  
**Date:** February 13, 2026  
**Status:** Draft  

---

## 1. Executive Summary

AI-Ready RVA is a full-stack web platform for a regional nonprofit focused on AI readiness in the Richmond, Virginia area. The platform serves as a community hub combining public-facing content, membership management, event commerce, educational programs, and administrative tools. Built on React 18, Tailwind CSS, and Lovable Cloud (Supabase), it integrates Stripe for payments, Resend for email, and an AI Gateway for LLM-powered features.

---

## 2. User Roles & Access Levels

| Role | Description | Auth Required |
|------|-------------|---------------|
| **Anonymous Visitor** | Browse public content, news, events, blog | No |
| **Registered User** | Submit content, access career tools, purchase tickets | Yes |
| **Member (Advocate)** | Base membership tier, member portal access | Yes |
| **Member (Visionary)** | Premium tier with additional benefits | Yes |
| **Corporate Member** | Organization-level membership with team access | Yes |
| **Cohort Leader** | Manages a specific cohort group | Yes |
| **Committee Chair** | Manages a committee, submits reports | Yes |
| **Admin** | Full platform management access | Yes |

### Role Resolution
- Roles are determined via the `profiles` table (`role` field) and `entitlements` table
- Corporate membership is tracked through `corporate_members` linking users to `crm_accounts`
- Cohort/committee leadership is tracked in `cohort_leaders` and `committee_chairs` tables

---

## 3. Public-Facing Modules

### 3.1 Homepage
- **Hero section** with call-to-action buttons
- **Scroll-animated sections** using `useScrollAnimation` hook with `IntersectionObserver`
- **Featured content** cards: news, events, blog posts
- **Partner/sponsor logos** carousel
- **Statistics counters** with animation

### 3.2 AI News Feed
- **Source:** RSS feeds aggregated into `aggregated_news` table
- **AI Scoring:** Each article scored across 5 dimensions:
  - Innovation, Human Impact, Ethics & Responsibility, Education & Workforce, Policy & Governance
- **Filtering:** By category tags, publisher domain, date range, score
- **Moderation:** Admin review workflow (`pending` → `approved` / `rejected`)
- **Blocked lists:** `blocked_authors` and `blocked_publishers` tables for content filtering
- **RVA Context:** AI-generated local relevance summary per article

### 3.3 Blog
- **Editor:** TipTap rich text editor with image upload, YouTube embeds, and link support
- **Submission types:** Member posts, guest submissions, admin articles
- **Review workflow:** `draft` → `pending_review` → `published` / `rejected`
- **AI Scoring:** Same 5-dimension scoring as news articles
- **SEO:** Per-post meta title, description, keywords, OG image
- **Engagement:** Vote system (`blog_post_votes`), comments (`blog_post_comments`) with threading
- **Categories:** Managed via `content_categories` with multi-content-type support

### 3.4 Events
- **Event types:** In-person, virtual, hybrid
- **Ticketing:** Stripe-powered checkout with QR code generation
- **Capacity management:** Max attendees tracking
- **Recurrence:** Support for recurring events
- **Speaker management:** Linked speaker profiles per event
- **Registration:** `event_registrations` with payment status tracking
- **Check-in:** QR code scanning for event attendance

### 3.5 AI Tools Repository
- **Catalog** of AI tools with categories and tags
- **Submission workflow:** Users submit → Admin approves
- **Featured tools** highlighting
- **Admin-only tools** visibility control
- **Corporate member tools** designation

### 3.6 Prompt Library
- **Versioned prompts** (`prompts` → `prompt_versions`)
- **Categories:** Organized by use case
- **AI execution:** `run-prompt` edge function for testing prompts
- **Public/private** visibility control

### 3.7 Learning Center
- **Courses:** Internal and external, organized by difficulty level
  - Modules → Lessons hierarchy
  - Progress tracking (`course_progress`)
  - Enrollment management (`course_enrollments`)
- **Certifications:** Curated certification listings with provider info
- **Concept Capsules:** Bite-sized learning content with:
  - Infographics, slide decks, blog primers
  - Audience targeting (builders, leaders, educators, career switchers)

---

## 4. Signature Programs

### 4.1 Career Resilience
- **AI Career Coach:** Conversational interface powered by Gemini/GPT via AI Gateway
  - Session persistence in `career_coach_sessions`
  - Document upload and parsing (`career_documents`)
  - Profile snapshot generation (`career_profile_snapshot`)
- **Skills Assessment:** AI-powered skills gap analysis
- **Document Types:** Resume, cover letter, LinkedIn profile

### 4.2 Power of Possibility (Expo)
- **Expo management** with sponsor tiers
- **Sponsorship packages** linked to products/pricing
- **Vendor/exhibitor registration**
- **Schedule management**

### 4.3 R Prize
- **Innovation competition** management
- **Application submission** and review workflow
- **Judging criteria** and scoring

---

## 5. Membership & Commerce

### 5.1 Product Model
- **Unified `products` table** with types:
  - `membership`, `event_ticket`, `sponsorship`, `donation`, `course`
- **Pricing:** Via `product_pricing` table supporting:
  - One-time and recurring billing
  - Member-specific pricing
  - Early bird / promotional pricing
- **Stripe integration** for all payment processing

### 5.2 Membership Tiers
| Tier | Key Features |
|------|-------------|
| Advocate | Base access, member portal, community features |
| Visionary | Premium content, priority registration, enhanced tools |
| Corporate | Multi-user access, CRM features, branding opportunities |

### 5.3 Entitlements
- `entitlements` table tracks what each user has access to
- Linked to `orders` for purchase-based access
- Expiration dates for time-limited access
- Source tracking (purchase, admin grant, promotion)

### 5.4 Order Processing
1. User initiates checkout → Stripe Checkout Session created
2. Stripe webhook (`stripe-webhook` edge function) processes payment
3. `orders` record created with line items
4. `entitlements` granted based on product type
5. `revenue` ledger entry created
6. Confirmation email sent via Resend

### 5.5 Revenue Tracking
- **`revenue` table** serves as the financial ledger
- Categories: membership, sponsorship, event, donation, grant, other
- Fiscal year tracking
- Match fund tracking for grants (`available_match_funds` view)
- Admin dashboard with analytics and projections

---

## 6. Member Portal

### 6.1 Dashboard
- Personalized welcome with membership status
- Upcoming events and registrations
- Active projects and OKRs
- Recent community activity

### 6.2 Profile Management
- Personal information, bio, photo
- LinkedIn integration
- Notification preferences (`notification_preferences`)
- Skills and interests

### 6.3 Projects
- **`projects` table** for community initiatives
- Status workflow: `proposed` → `active` → `completed`
- Budget linking via `budget_items`
- Committee/cohort association

### 6.4 OKRs (Objectives & Key Results)
- **`okrs` table** for organizational goal tracking
- Key results with progress percentage
- Linked to committees, projects, and budget items
- Quarterly review cycles

### 6.5 Cohort Participation
- View enrolled cohorts
- Access cohort resources (`cohort_resources`)
- Onboarding checklist (`cohort_onboarding_checklist`)
- Meeting schedules

### 6.6 Committee Participation
- Committee membership directory
- Meeting management (`meetings` table)
- Report submission (`committee_reports`)
- Join request workflow

---

## 7. Admin & Management

### 7.1 CRM Suite
- **Accounts:** `crm_accounts` for organizations
  - Relationship status tracking
  - Engagement scoring
  - Lifetime value calculation
- **Outreach:** `crm_outreach_activities` for interaction logging
  - Activity types: call, email, meeting, event
  - Follow-up scheduling
  - Outcome tracking
- **Commitments:** `crm_commitments` for pledges and contributions
  - Amount tracking (pledged vs. received)
  - Linked to revenue records
- **Assignments:** `crm_assignments` for task delegation

### 7.2 Content Moderation
- **Blog posts:** Review queue with approve/reject workflow
- **AI News:** Source management, article review, blocking
- **AI Tools:** Submission review and approval
- **Certification suggestions:** Community-submitted, admin-reviewed

### 7.3 Revenue Analytics
- Dashboard with charts (Recharts)
- Revenue by category, time period, source
- Member retention metrics
- Financial projections
- Budget vs. actual tracking

### 7.4 User Management
- Profile directory with search
- Role assignment
- Membership status management
- Activity monitoring

### 7.5 Corporate Membership Management
- Team member management (`corporate_members`)
- Access level control (`admin`, `editor`, `viewer`)
- Primary contact designation
- Organization branding

### 7.6 Email Communications
- Template-based emails via Resend
- Notification system (`notifications` table)
- Preferences management
- Bulk communication tools

### 7.7 Roadmap
- `roadmap_items` for feature/initiative tracking
- Public-facing roadmap page
- Voting and feedback
- Status tracking: `planned` → `in_progress` → `completed`

---

## 8. Technical Architecture

### 8.1 Frontend Stack
| Technology | Purpose |
|-----------|---------|
| React 18 | UI framework |
| TypeScript | Type safety |
| Vite | Build tool |
| Tailwind CSS | Styling with semantic tokens |
| shadcn/ui | Component library |
| TanStack Query | Server state management |
| React Router v6 | Client-side routing |
| Recharts | Data visualization |
| Framer Motion | Animations (select components) |
| TipTap | Rich text editing |
| React Helmet Async | SEO meta management |
| DOMPurify | XSS protection for HTML content |

### 8.2 Backend Stack
| Technology | Purpose |
|-----------|---------|
| Lovable Cloud | Database, auth, storage, edge functions |
| PostgreSQL | Relational database |
| Row Level Security (RLS) | Data access control |
| Edge Functions (Deno) | Serverless backend logic |

### 8.3 External Integrations
| Service | Purpose | Integration Method |
|---------|---------|-------------------|
| Stripe | Payments & subscriptions | Edge function + webhook |
| Resend | Transactional email | Edge function |
| AI Gateway | LLM access (Gemini, GPT) | Edge function |
| Firecrawl | Web scraping | Edge function |
| RSS Feeds | News aggregation | Edge function (scheduled) |

### 8.4 Key Edge Functions
| Function | Purpose |
|----------|---------|
| `stripe-webhook` | Payment fulfillment, entitlement provisioning |
| `create-checkout` | Stripe Checkout session creation |
| `run-prompt` | AI prompt execution |
| `generate-insights` | AI-powered analytics |
| `career-coach` | AI career coaching conversations |
| `send-password-recovery` | Auth email delivery |
| `fetch-rss-news` | RSS feed aggregation |
| `score-content` | AI content scoring (5 dimensions) |
| `send-notification-email` | Templated email delivery |

---

## 9. Data Architecture

### 9.1 Core Entity Relationships

```
profiles (user identity)
  ├── entitlements (access rights)
  ├── orders (purchases)
  ├── event_registrations (event attendance)
  ├── course_enrollments (learning)
  ├── career_documents (career tools)
  ├── career_coach_sessions (AI coaching)
  ├── blog_posts (content authoring)
  ├── notifications (alerts)
  └── corporate_members → crm_accounts (org membership)

products (catalog)
  ├── product_pricing (pricing tiers)
  ├── orders → order_items (purchases)
  └── cohort_ticket_templates (cohort tickets)

committees
  ├── committee_members
  ├── committee_chairs
  ├── committee_reports → meetings
  └── budget_items → okrs

cohorts
  ├── cohort_members
  ├── cohort_leaders
  ├── cohort_resources
  └── cohort_onboarding_checklist

aggregated_news → rss_sources
blog_posts → blog_post_comments, blog_post_votes
```

### 9.2 Key Database Views
- `crm_accounts_public` — Public-safe organization data
- `public_profiles_directory` — Member directory view
- `available_match_funds` — Grant matching calculations

### 9.3 Security Model
- **RLS enabled** on all user-facing tables
- **Policy patterns:**
  - Own-data access: `auth.uid() = user_id`
  - Admin access: Role check via `profiles.role`
  - Public read: Select-only for published content
  - Corporate team: Access through `corporate_members` linkage

---

## 10. Authentication & Authorization

### 10.1 Auth Methods
- Email/password signup with email verification
- Password recovery via edge function
- Session management via Supabase Auth

### 10.2 Protected Routes
- `/member/*` — Authenticated users
- `/admin/*` — Admin role required
- `/cohorts/*/manage` — Cohort leaders
- `/committees/*/manage` — Committee chairs

### 10.3 Authorization Checks
- Frontend: Route guards via auth context
- Backend: RLS policies on every table
- Edge functions: JWT verification

---

## 11. Non-Functional Requirements

### 11.1 Performance
- Lazy-loaded routes via React.lazy/Suspense
- Optimistic UI updates via TanStack Query
- Image lazy loading
- Scroll animation via IntersectionObserver (no layout thrashing)

### 11.2 SEO
- Server-rendered meta tags via React Helmet Async
- Semantic HTML structure
- JSON-LD structured data where applicable
- Sitemap generation
- Open Graph tags for social sharing

### 11.3 Accessibility
- ARIA labels on interactive elements
- Keyboard navigation support
- Color contrast compliance (semantic token system)
- Screen reader compatible components (shadcn/ui + Radix)

### 11.4 Responsive Design
- Mobile-first Tailwind breakpoints
- Adaptive layouts for all screen sizes
- Touch-friendly interactive elements

---

## 12. Deployment

### 12.1 Environments
| Environment | Purpose |
|-------------|---------|
| **Test** | Development and QA (editable) |
| **Live** | Production (read-only, publish to deploy) |

### 12.2 Deployment Process
1. Code changes made in Test environment
2. Database migrations applied and tested
3. Edge functions auto-deploy on save
4. Frontend published via Lovable publish action
5. Custom domain: `forge-hub-rva.lovable.app`

---

## Appendix A: Table Inventory

| Category | Tables |
|----------|--------|
| **Users** | profiles, notification_preferences, notifications |
| **Commerce** | products, product_pricing, orders, order_items, entitlements, revenue, billing_settings |
| **Content** | blog_posts, blog_post_comments, blog_post_votes, aggregated_news, rss_sources, content_categories |
| **Events** | events (implied), event_registrations, event_speakers |
| **Learning** | courses, course_modules, course_lessons, course_progress, course_enrollments, certifications, certification_suggestions, concept_capsules |
| **Programs** | career_coach_sessions, career_documents, career_profile_snapshot, prompts, prompt_versions |
| **Community** | cohorts, cohort_members, cohort_leaders, cohort_resources, cohort_onboarding_checklist, cohort_join_requests, cohort_requests, cohort_ticket_templates |
| **Governance** | committees, committee_members, committee_chairs, committee_join_requests, committee_reports, meetings, board_members |
| **Projects** | projects, okrs, budget_items, budget_votes, roadmap_items |
| **CRM** | crm_accounts, crm_outreach_activities, crm_commitments, crm_assignments, corporate_members |
| **Tools** | ai_tools, ai_news_submissions |
| **System** | attachments, comments, blocked_authors, blocked_publishers |
