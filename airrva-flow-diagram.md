# AI-Ready RVA — Flow Diagram

## Platform Overview

```mermaid
flowchart TB
    subgraph USERS["User Roles"]
        ANON["Anonymous Visitor"]
        REG["Registered User"]
        MEM_ADV["Member (Advocate)"]
        MEM_VIS["Member (Visionary)"]
        CORP["Corporate Member"]
        COHORT_L["Cohort Leader"]
        COMM_CH["Committee Chair"]
        ADMIN["Admin"]
    end

    subgraph PUBLIC["Public-Facing Modules"]
        HOME["Homepage\n- Hero / CTA\n- Featured Content\n- Partner Logos\n- Stats Counters"]
        NEWS["AI News Feed\n- RSS Aggregation\n- AI Scoring (5 dim)\n- Filtering / Moderation"]
        BLOG["Blog\n- TipTap Editor\n- Review Workflow\n- Voting / Comments"]
        EVENTS["Events\n- Ticketing (Stripe)\n- QR Check-in\n- Speaker Mgmt"]
        TOOLS["AI Tools Repo\n- Catalog / Tags\n- Submission Workflow"]
        PROMPTS["Prompt Library\n- Versioned Prompts\n- AI Execution"]
        LEARNING["Learning Center\n- Courses / Modules\n- Certifications\n- Concept Capsules"]
    end

    subgraph PROGRAMS["Signature Programs"]
        CAREER["Career Resilience\n- AI Career Coach\n- Skills Assessment\n- Document Parsing"]
        EXPO["Power of Possibility\n- Expo / Sponsors\n- Vendor Registration"]
        RPRIZE["R Prize\n- Competition Mgmt\n- Judging / Scoring"]
    end

    subgraph PORTAL["Member Portal"]
        DASH["Dashboard\n- Status / Events\n- Projects / OKRs"]
        PROFILE["Profile Mgmt\n- Info / LinkedIn\n- Notification Prefs"]
        PROJECTS["Projects\n- Proposals / Budget\n- Committee Link"]
        OKRS["OKRs\n- Objectives\n- Key Results"]
        COHORT_P["Cohort Participation\n- Resources\n- Onboarding"]
        COMM_P["Committee Participation\n- Meetings\n- Reports"]
    end

    subgraph ADMIN_MOD["Admin & Management"]
        CRM["CRM Suite\n- Accounts / Outreach\n- Commitments"]
        MODERATION["Content Moderation\n- Blog / News\n- Tools / Certs"]
        REVENUE["Revenue Analytics\n- Dashboards\n- Projections"]
        USER_MGMT["User Management\n- Roles / Status\n- Directory"]
        CORP_MGMT["Corporate Mgmt\n- Teams / Access\n- Branding"]
        EMAIL["Email Comms\n- Templates (Resend)\n- Bulk / Notifications"]
        ROADMAP["Roadmap\n- Feature Tracking\n- Public Voting"]
    end

    %% User access flows
    ANON --> PUBLIC
    REG --> PUBLIC
    REG --> PROGRAMS
    MEM_ADV --> PORTAL
    MEM_VIS --> PORTAL
    CORP --> PORTAL
    CORP --> CORP_MGMT
    COHORT_L --> COHORT_P
    COMM_CH --> COMM_P
    ADMIN --> ADMIN_MOD
```

## Commerce & Order Flow

```mermaid
flowchart LR
    subgraph CATALOG["Product Catalog"]
        PROD["products table\n- membership\n- event_ticket\n- sponsorship\n- donation\n- course"]
        PRICING["product_pricing\n- One-time / Recurring\n- Member pricing\n- Early bird"]
    end

    PROD --> PRICING

    subgraph CHECKOUT["Checkout Flow"]
        INIT["User Initiates\nCheckout"]
        STRIPE_CS["Stripe Checkout\nSession Created\n(create-checkout)"]
        PAYMENT["User Completes\nPayment"]
        WEBHOOK["Stripe Webhook\n(stripe-webhook)"]
    end

    INIT --> STRIPE_CS --> PAYMENT --> WEBHOOK

    subgraph FULFILLMENT["Fulfillment"]
        ORDER["orders + order_items\nRecord Created"]
        ENTITLE["entitlements\nGranted"]
        REV["revenue\nLedger Entry"]
        CONF_EMAIL["Confirmation Email\nvia Resend"]
    end

    WEBHOOK --> ORDER --> ENTITLE
    WEBHOOK --> REV
    WEBHOOK --> CONF_EMAIL

    PRICING --> INIT

    subgraph TIERS["Membership Tiers"]
        ADV["Advocate\n- Base access\n- Member portal"]
        VIS["Visionary\n- Premium content\n- Priority registration"]
        CORP_T["Corporate\n- Multi-user\n- CRM features"]
    end

    ENTITLE --> ADV
    ENTITLE --> VIS
    ENTITLE --> CORP_T
```

## Content Workflow

```mermaid
flowchart TD
    subgraph NEWS_FLOW["AI News Pipeline"]
        RSS["RSS Feeds\n(rss_sources)"]
        FETCH["fetch-rss-news\nEdge Function"]
        AGG["aggregated_news\nTable"]
        SCORE_N["score-content\nAI Scoring"]
        MOD_N{"Admin\nModeration"}
        APPROVE_N["Approved\n(Published)"]
        REJECT_N["Rejected"]
        BLOCK["blocked_authors\nblocked_publishers"]
    end

    RSS --> FETCH --> AGG --> SCORE_N --> MOD_N
    MOD_N -->|Approve| APPROVE_N
    MOD_N -->|Reject| REJECT_N
    BLOCK -.->|Filter| FETCH

    subgraph BLOG_FLOW["Blog Pipeline"]
        AUTHOR["Author Creates\nPost (TipTap)"]
        DRAFT["Draft"]
        PENDING["pending_review"]
        SCORE_B["score-content\nAI Scoring"]
        MOD_B{"Admin\nReview"}
        PUBLISHED["Published"]
        REJECTED_B["Rejected"]
        ENGAGE["Engagement\n- Votes\n- Comments"]
    end

    AUTHOR --> DRAFT --> PENDING --> SCORE_B --> MOD_B
    MOD_B -->|Approve| PUBLISHED
    MOD_B -->|Reject| REJECTED_B
    PUBLISHED --> ENGAGE

    subgraph TOOLS_FLOW["AI Tools Pipeline"]
        SUBMIT_T["User Submits\nTool"]
        REVIEW_T{"Admin\nReview"}
        LIVE_T["Published\nin Catalog"]
        FEAT_T["Featured /\nCorporate"]
    end

    SUBMIT_T --> REVIEW_T
    REVIEW_T -->|Approve| LIVE_T
    LIVE_T --> FEAT_T
```

## Technical Architecture

```mermaid
flowchart TB
    subgraph FRONTEND["Frontend (React 18 + Vite)"]
        UI["shadcn/ui + Tailwind CSS"]
        ROUTER["React Router v6"]
        STATE["TanStack Query\n(Server State)"]
        EDITOR["TipTap\n(Rich Text)"]
        CHARTS["Recharts\n(Visualization)"]
        SEO["React Helmet Async\n(SEO)"]
        SANITIZE["DOMPurify\n(XSS Protection)"]
    end

    subgraph BACKEND["Lovable Cloud (Supabase)"]
        AUTH["Supabase Auth\n- Email/Password\n- Session Mgmt"]
        DB["PostgreSQL\n+ RLS Policies"]
        STORAGE["File Storage\n(Images, Docs)"]
        EDGE["Edge Functions (Deno)"]
    end

    subgraph EDGE_FNS["Edge Functions"]
        EF1["stripe-webhook"]
        EF2["create-checkout"]
        EF3["run-prompt"]
        EF4["generate-insights"]
        EF5["career-coach"]
        EF6["fetch-rss-news"]
        EF7["score-content"]
        EF8["send-notification-email"]
        EF9["send-password-recovery"]
    end

    subgraph EXTERNAL["External Services"]
        STRIPE["Stripe\n(Payments)"]
        RESEND["Resend\n(Email)"]
        AI_GW["AI Gateway\n(Gemini / GPT)"]
        FIRECRAWL["Firecrawl\n(Web Scraping)"]
        RSS_EXT["RSS Feeds\n(News Sources)"]
    end

    FRONTEND <-->|API Calls| BACKEND
    EDGE --> EF1 & EF2 & EF3 & EF4 & EF5 & EF6 & EF7 & EF8 & EF9

    EF1 & EF2 <--> STRIPE
    EF8 & EF9 <--> RESEND
    EF3 & EF4 & EF5 & EF7 <--> AI_GW
    EF6 <--> RSS_EXT
    EF3 <--> FIRECRAWL

    subgraph DEPLOY["Deployment"]
        TEST["Test Environment\n(Dev / QA)"]
        LIVE["Live Environment\n(Production)"]
        DOMAIN["forge-hub-rva.lovable.app"]
    end

    TEST -->|Publish| LIVE --> DOMAIN
```

## Authentication & Authorization

```mermaid
flowchart TD
    VISITOR["Visitor"] --> SIGNUP["Email/Password\nSignup"]
    VISITOR --> LOGIN["Login"]

    SIGNUP --> VERIFY["Email\nVerification"]
    VERIFY --> AUTHED["Authenticated\nUser"]
    LOGIN --> AUTHED

    AUTHED --> ROUTE{"Route\nGuard"}

    ROUTE -->|Public| PUB_PAGES["Public Pages\n/, /news, /blog,\n/events, /tools"]
    ROUTE -->|/member/*| MEMBER_PAGES["Member Portal\n(Auth Required)"]
    ROUTE -->|/admin/*| ADMIN_PAGES["Admin Dashboard\n(Admin Role)"]
    ROUTE -->|/cohorts/*/manage| COHORT_MGMT["Cohort Mgmt\n(Cohort Leader)"]
    ROUTE -->|/committees/*/manage| COMM_MGMT["Committee Mgmt\n(Committee Chair)"]

    subgraph SECURITY["Security Layers"]
        FE_GUARD["Frontend:\nRoute Guards\n(Auth Context)"]
        RLS["Backend:\nRLS Policies\n(Row-Level Security)"]
        JWT["Edge Functions:\nJWT Verification"]
    end

    ROUTE --> FE_GUARD
    FE_GUARD --> RLS
    RLS --> JWT
```

## Data Entity Relationships

```mermaid
erDiagram
    profiles ||--o{ entitlements : "has"
    profiles ||--o{ orders : "places"
    profiles ||--o{ event_registrations : "registers"
    profiles ||--o{ course_enrollments : "enrolls"
    profiles ||--o{ career_documents : "uploads"
    profiles ||--o{ career_coach_sessions : "starts"
    profiles ||--o{ blog_posts : "authors"
    profiles ||--o{ notifications : "receives"
    profiles ||--o{ corporate_members : "belongs to"

    corporate_members }o--|| crm_accounts : "links to"

    products ||--o{ product_pricing : "has"
    products ||--o{ order_items : "in"
    orders ||--o{ order_items : "contains"
    orders ||--o{ entitlements : "grants"

    committees ||--o{ committee_members : "has"
    committees ||--o{ committee_chairs : "led by"
    committees ||--o{ committee_reports : "produces"
    committee_reports }o--|| meetings : "for"
    committees ||--o{ budget_items : "funded by"
    budget_items }o--o{ okrs : "linked to"

    cohorts ||--o{ cohort_members : "has"
    cohorts ||--o{ cohort_leaders : "led by"
    cohorts ||--o{ cohort_resources : "provides"
    cohorts ||--o{ cohort_onboarding_checklist : "includes"

    aggregated_news }o--|| rss_sources : "from"
    blog_posts ||--o{ blog_post_comments : "has"
    blog_posts ||--o{ blog_post_votes : "receives"

    crm_accounts ||--o{ crm_outreach_activities : "tracked in"
    crm_accounts ||--o{ crm_commitments : "pledges"
    crm_accounts ||--o{ crm_assignments : "assigned"
```
