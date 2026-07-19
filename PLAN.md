# Noshi — Product Plan

A marketplace connecting micro/mid-sized influencers with brands.
Brands share what they need promoted; influencers express interest.

**Phase 1 is an influencer acquisition play** — get influencers to build profiles and free media kits. Brands come later.

---

## Core Decisions

| Decision | Choice |
|---|---|
| Name | **Noshi** |
| MVP validation | Landing page + waitlist first (Phase 0). Build only after interest is proven. |
| Social connection | **Optional**. Manual entry always available. OAuth is a convenience. |
| Media kit format | Both **PDF download** + **live shareable page** (`noshi.com/@handle`) |
| Referral system | Not in MVP — may add later |
| Admin panel | Not in MVP — use database queries initially |

---

## Phase 0 — Validate Interest (Landing Page + Waitlist)

Single page collecting emails. Gauge demand before building anything.

### Page Structure

- Hero: "Your free media kit, in minutes."
- Value prop subtitle
- Email input + "Join Waitlist" button
- Waitlist counter: "X creators waiting"
- Visual mockup / preview of the media kit
- 3-feature row: Connect socials / Generate PDF / Share profile
- "Who is this for?" section (micro-influencers 1K-100K)
- Footer

### Flow

> Visitor lands → Reads value prop → Enters email →
> "You're #247 on the waitlist. Check your inbox." →
> Confirmation email → Drip sequence begins

### Email Drip (Keep Leads Warm)

| Day | Content |
|---|---|
| 0 | "You're on the list — here's what's coming" |
| 3 | Educational: "The anatomy of a media kit that lands deals" |
| 7 | Sneak peek of the media kit builder |
| 14 | "Coming soon: first 100 get featured placement" |
| 21+ | Weekly updates until launch |

### Success Metric

**200-300 emails** from target channels → proceed to Phase 1.

---

## Phase 1 — Influencer Sign-Up & Media Kits (MVP)

### Sign-Up Flow — Two Paths

| Step | Path A: Connect Socials | Path B: Manual Entry |
|---|---|---|
| 1 | Choose platform — OAuth | Skip |
| 2 | Auto-fill: followers, engagement, content types, audience demo | Manually enter platform handle + follower count |
| 3 | Review & edit auto-pulled data | Fill in bio, niches, content samples |
| 4 | Done → Dashboard | Done → Dashboard |

Users can start manual and connect later, or connect and later disconnect (stats fall back to last-synced data).

### Dashboard (Logged-in User)

- Profile completeness score (gamified: "80% complete — add your Instagram")
- Actions: download PDF media kit / view live profile / share link
- Waitlist position
- Edit profile button
- "Brands are coming soon" teaser

### Public Profile Page (`noshi.com/@handle`)

- Photo, name, bio, location
- Platform badges with follower counts & engagement (connected accounts get verified checkmark)
- Niche/interest tags
- Top 3 content samples
- "Open to collaborations" badge
- "Create your own free media kit" CTA
- OG meta tags for social previews

### Media Kit PDF

Generated from profile data. Content:

```
┌─────────────────────────────────┐
│          [LOGO: NOSHI]           │
│                                 │
│  [PHOTO]     Name               │
│              @handle            │
│              Location           │
│                                 │
│  ▸ About Me                     │
│  ▸ Niches                       │
│                                 │
│  ▸ PLATFORMS                    │
│  Instagram  12.4K  •  3.2% ER  │
│  TikTok      8.1K  •  5.7% ER  │
│                                 │
│  ▸ AUDIENCE                     │
│  68% Female | 18-34 | US,UK,CA │
│                                 │
│  ▸ CONTENT SAMPLES              │
│  [img]   [img]   [img]          │
│                                 │
│  View full profile:             │
│  noshi.com/@handle              │
│                          ▲       │
│  ── Made with Noshi ─────┘       │
└─────────────────────────────────┘
```

The watermark is intentional — every PDF sent to a brand is a free impression.

### Waitlist (No Referrals)

- Position based on sign-up order
- Featured bump for 100% profile complete (+50 spots)
- Progress shown in dashboard
- Email drip to keep users engaged

---

## Phase 2 — Brand Campaigns (Future Addon)

Not in scope for MVP. High-level concept:

### Brand Sign-Up
- Company profile: name, logo, website, industry
- Verification: business email

### Campaign Creation
- Description, images, requirements (niche, follower range, platform, content format, timeline)
- Budget type: fixed pay, product gifting, or both
- Status: draft → active → closed

### Influencer Discovery & Application
- Browse/filter campaigns by niche, platform, budget
- "I'm interested" button → short application (message + profile link)
- Brand reviews applicants, can shortlist/approve/reject

### Post-Match
- Messaging thread per match
- Deliverable submission & approval
- Payments (off-platform initially, Stripe/escrow later)

---

## Data Model

### Users

| Field | Type | Notes |
|---|---|---|
| id | uuid | PK |
| email | string | Unique |
| password_hash | string | |
| role | enum | influencer / brand |
| name | string | |
| avatar_url | string | |
| bio | text | |
| location | string | |
| created_at | timestamp | |

### SocialConnections

| Field | Type | Notes |
|---|---|---|
| id | uuid | PK |
| user_id | uuid | FK → Users |
| platform | enum | instagram / tiktok / youtube |
| handle | string | |
| access_token | string | encrypted |
| refresh_token | string | encrypted |
| follower_count | integer | |
| engagement_rate | float | |
| audience_demographics | jsonb | age, gender, geos |
| last_synced_at | timestamp | |
| is_primary | boolean | |

### ManualPlatforms

| Field | Type | Notes |
|---|---|---|
| id | uuid | PK |
| user_id | uuid | FK → Users |
| platform | enum | instagram / tiktok / youtube |
| handle | string | |
| follower_count | integer | |

### ContentSamples

| Field | Type | Notes |
|---|---|---|
| id | uuid | PK |
| user_id | uuid | FK → Users |
| media_url | string | |
| media_type | enum | image / video |
| thumbnail_url | string | |
| sort_order | integer | |

### Profiles

| Field | Type | Notes |
|---|---|---|
| id | uuid | PK |
| user_id | uuid | FK → Users (1:1) |
| slug | string | Unique, `@handle` |
| niches | string[] | Multi-select |
| headline | string | Short tagline |
| is_published | boolean | |
| completion_score | integer | 0-100 |

### Waitlist

| Field | Type | Notes |
|---|---|---|
| id | uuid | PK |
| email | string | Unique |
| position | integer | Auto-incremented |
| profile_complete_at | timestamp | Null until profile done |
| is_featured | boolean | |
| signed_up_at | timestamp | |

---

## Page Map

| Route | Purpose |
|---|---|
| `/` | Landing page + waitlist sign-up |
| `/signup` | Email + password registration |
| `/login` | Login |
| `/onboarding` | Multi-step wizard (bio → platforms → niches → samples) |
| `/dashboard` | User home: completeness, media kit actions, waitlist |
| `/@:slug` | Public live media kit page |
| `/directory` | Browse/searchable profile directory |
| `/settings` | Edit profile, manage connections, password |
| `/forgot-password` | Password reset |

---

## API Surface

### Auth

```
POST /auth/signup     { email, password }
POST /auth/login      { email, password }
POST /auth/forgot     { email }
POST /auth/reset      { token, new_password }
```

### User / Profile

```
GET    /me                  → current user + profile
PUT    /me/profile          { name, bio, photo, location, niches, headline }
GET    /profile/claim/:slug → check slug availability
PUT    /me/slug             { slug }
```

### Platforms

```
POST   /platforms/manual     { platform, handle, follower_count }
PUT    /platforms/manual/:id
DELETE /platforms/manual/:id

POST   /social/connect       { platform, code }
DELETE /social/:id           → disconnect
```

### Content Samples

```
POST   /content-samples      { media }
DELETE /content-samples/:id
```

### Media Kit

```
GET    /media-kit/pdf        → download PDF
GET    /media-kit/preview    → preview kit data
```

### Public

```
GET    /directory             ?niche=&platform=&followers_min=&followers_max=&sort=
GET    /@:slug                → public profile data
```

### Waitlist

```
POST   /waitlist              { email }
GET    /waitlist/position     → current position
```

---

## Distribution Strategy

Each feature generates exposure:

| Feature | Distribution Hook |
|---|---|
| Media kit PDF | "Made with Noshi" watermark on every download |
| Shareable profile page | `noshi.com/@handle` in bios, Linktree, email sigs |
| OG meta tags | Rich previews when profiles shared on social |
| Programmatic SEO | `/niche/fitness-influencers`, `/location/la-influencers` |
| Blog | "How much to charge as a micro-influencer" — SEO content |
| TikTok/Reels demos | Pay 5-10 micro-influencers to demo creating a kit in 30s |
| Community groups | Posts in influencer Discords, Facebook Groups, WhatsApp |

---

## Milestones

| Milestone | Deliverable |
|---|---|
| **M0** | Landing page + waitlist email capture |
| **M1** | Auth (signup/login/reset) + manual profile creation |
| **M2** | Media kit generation (PDF + live page) |
| **M3** | Dashboard + waitlist status display |
| **M4** | Public directory + search/filter |
| **M5** | Social OAuth (Instagram/TikTok/YouTube) |
| **M6** | Polish: email drip, OG tags, watermark, deployment |

---

## Open Questions

1. **Rate card on PDF?** Include estimated earnings range (based on followers × engagement)? Or exclude to keep PDF evergreen and show dynamically on live profile instead?
2. **Waitlist counter**: start at 0 (honest) or seed with a base number (avoids empty look)?
3. **Tech stack** — to be decided when ready to build.
