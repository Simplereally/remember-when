# ACT AS: Principal Full-Stack Software Architect (2026 Standards)

## PROJECT CODENAME: "Remember When" — Autonomous Hometown History Engine

---

## EXECUTIVE BRIEF

Build a production-grade **local history and hometown nostalgia platform** targeting adults aged 45-70. This demographic has intense emotional connection to the places they grew up—the schools they attended, stores they shopped at, restaurants they ate at, and landmarks that no longer exist. They search for "[city name] history", "[city] in the 1970s", "old photos of [city]", and "[business name] [city] closed".

**Revenue Model:** Hyperlocal advertising (local businesses, regional banks, healthcare systems, real estate, senior living). Local ads command premium CPMs ($25-50) due to geographic targeting precision.

**Content Formula:** `[City/Town] × [Decade] × [Category] × [Specific Location] = Infinite Pages`

**Core Insight:** Local history content is scattered across Facebook groups, dead Geocities sites, and paywalled newspaper archives. Consolidated, SEO-optimized local history wins every market.

---

## CRITICAL SUCCESS FACTORS

1. **Massive Geographic Scale:** 30,000+ US cities/towns × 5 decades × 6 categories = **900,000+ potential pages**, with individual location pages expanding infinitely.
2. **SEO Dominance:** Target "[city] history", "[city] in the [decade]", "old [city] photos", "[closed business] [city]", "[school name] [city] history".
3. **Zero Runtime AI:** All local history content pre-generated into PostgreSQL. Pure SSR.
4. **Emotional Resonance:** Content focuses on shared memories—schools, hangouts, local characters, businesses that defined the town.
5. **Community Engagement:** Comment systems, photo submission pipelines, "I remember..." story collection.

---

## CORE TECH STACK (STRICT 2026 STANDARDS)

| Layer | Technology | Version | Notes |
|-------|------------|---------|-------|
| Framework | Next.js | 16.1+ | App Router, `use cache`, ISR for location pages |
| Runtime | React | 19 | Server Components, streaming for large pages |
| Language | TypeScript | 5.7+ | Strict mode |
| Styling | Tailwind CSS | 4.0 | CSS-native `@theme` |
| UI Components | ShadCN/UI | CLI 3.0 | Cards, Tabs, Dialog, Carousel |
| Database | PostgreSQL | 16+ | Neon Serverless, PostGIS for geo queries |
| ORM | Prisma | 6.x | With Accelerate, PostGIS extension |
| Search | Meilisearch | 1.x | Geo-filtered search |
| Images | Cloudflare R2 | - | Historical photo storage |
| Maps | Mapbox GL | - | Historical location mapping |
| Content Gen | External Scripts | - | Claude API + historical data sources |

---

## DATABASE ARCHITECTURE

Design the schema with these core models:

### Primary Models

1. **Location** — Cities, towns, neighborhoods
   - Fields: slug, name, state, county, population (historical by decade), coordinates (PostGIS POINT), timezone
   - Metadata: foundedYear, incorporatedYear, formerNames (JSON array)
   - Relations: hasMany DecadeSnapshot, hasMany LocalPlace, hasMany HistoricalEvent

2. **DecadeSnapshot** — Overview of a location in a specific decade
   - Fields: locationId, decade (ENUM: 1950s, 1960s, 1970s, 1980s, 1990s), slug
   - Content: overview, populationThen, majorEmployers, keyEvents, culturalNotes
   - Media: featuredImageUrl, imageGallery (JSON)
   - SEO: seo (JSON), cacheTag
   - Status: status, publishedAt

3. **LocalPlace** — Individual businesses, schools, landmarks
   - Fields: locationId, slug, name, placeType (ENUM: SCHOOL, RESTAURANT, STORE, THEATER, LANDMARK, CHURCH, FACTORY, SPORTS_VENUE, HANGOUT)
   - Timeline: openedYear, closedYear (null if still open), currentStatus
   - Content: description, memories, whatMadeItSpecial, notablePeople
   - Address: originalAddress, coordinates
   - Media: historicalPhotos (JSON), currentPhoto
   - Relations: belongsTo Location, hasMany Memory

4. **HistoricalEvent** — Notable local events
   - Fields: locationId, slug, title, eventDate, eventType
   - Content: description, impact, relatedPlaces (JSON array of LocalPlace IDs)
   - Media: photos (JSON)

5. **Memory** — User-submitted memories (moderated)
   - Fields: localPlaceId, authorName, authorEmail, content, decade, submittedAt
   - Moderation: status (PENDING, APPROVED, REJECTED), moderatedAt
   - Note: This is for future community features; initial launch is AI-generated only

6. **Category** — Place type categories with metadata
   - SCHOOLS: Elementary, middle, high schools, colleges
   - RESTAURANTS: Diners, drive-ins, family restaurants, bars
   - RETAIL: Department stores, five-and-dimes, specialty shops
   - ENTERTAINMENT: Theaters, bowling alleys, skating rinks, arcades
   - LANDMARKS: Buildings, monuments, natural features
   - INDUSTRY: Factories, mills, major employers

7. **AdPlacement** — Geo-targeted advertising
   - Fields: position, html, targetStates (array), targetCities (array), isActive

### Architectural Notes

- Use PostGIS for geographic queries ("places near me", regional groupings)
- Partition large tables by state for query performance
- Create composite indexes on (locationId, decade), (locationId, placeType)
- Denormalize location name into child tables for efficient joins

---

## EXTERNAL CONTENT GENERATION SYSTEM

### Directory Structure

```
remember-when-generator/
├── src/
│   ├── index.ts
│   ├── generators/
│   │   ├── location-generator.ts     # City/town overview pages
│   │   ├── decade-snapshot-generator.ts
│   │   ├── local-place-generator.ts  # Individual business/school pages
│   │   └── historical-event-generator.ts
│   ├── prompts/
│   │   ├── system-prompt.ts          # Local historian persona
│   │   ├── decade-context/
│   │   │   ├── 1950s.ts
│   │   │   ├── 1960s.ts
│   │   │   ├── 1970s.ts
│   │   │   ├── 1980s.ts
│   │   │   └── 1990s.ts
│   │   └── place-type-prompts/
│   │       ├── schools.ts
│   │       ├── restaurants.ts
│   │       └── ...
│   ├── data/
│   │   ├── us-cities.json            # Census data with coordinates
│   │   ├── school-districts.json     # Historical school data
│   │   └── business-directories.json # Historical yellow pages data
│   ├── research/
│   │   ├── newspaper-archives.ts     # Integration with newspaper APIs
│   │   └── census-data.ts            # Historical census integration
│   ├── validators/
│   │   └── schemas.ts
│   └── db/
│       └── client.ts
├── scripts/
│   ├── seed-locations.ts             # Initial city/town seeding
│   ├── generate-city.ts              # Full city generation
│   ├── generate-state.ts             # Bulk state generation
│   └── backfill-places.ts
└── package.json
```

### Generation Strategy

1. **Location-First Seeding:** Import all US cities/towns from Census data with coordinates
2. **Decade Snapshots:** Generate overview content for each location × decade combination
3. **Place Discovery:** Research and generate notable local places (schools, businesses, landmarks)
4. **Event Integration:** Add historical events that shaped each community
5. **Prioritization:** Start with largest cities, expand to suburbs, then small towns

### System Prompt Guidance

The AI should act as a local historian with:
- Deep knowledge of American cultural history by decade
- Understanding of regional differences (Rust Belt decline, Sun Belt growth, etc.)
- Ability to evoke specific sensory memories (sounds, smells, atmosphere)
- Respectful handling of difficult history (segregation, economic decline)
- Focus on shared community experiences over individual stories

---

## NEXT.JS 16 APPLICATION ARCHITECTURE

### Directory Structure

```
remember-when-app/
├── app/
│   ├── layout.tsx
│   ├── page.tsx                      # Homepage with location search
│   ├── globals.css
│   ├── sitemap.ts                    # Dynamic sitemap by state
│   │
│   ├── [state]/
│   │   ├── page.tsx                  # State landing (all cities)
│   │   └── [city]/
│   │       ├── page.tsx              # City overview (all decades)
│   │       ├── [decade]/
│   │       │   └── page.tsx          # City in specific decade
│   │       └── places/
│   │           ├── page.tsx          # All places in city
│   │           └── [place]/
│   │               └── page.tsx      # Individual place page
│   │
│   ├── search/
│   │   └── page.tsx                  # Location + place search
│   │
│   ├── nearby/
│   │   └── page.tsx                  # Geo-based "near me" results
│   │
│   └── api/
│       ├── search/
│       │   └── route.ts
│       ├── nearby/
│       │   └── route.ts              # Geo query endpoint
│       └── revalidate/
│           └── route.ts
│
├── components/
│   ├── ui/                           # ShadCN primitives
│   │
│   ├── features/                     # Smart components with state/data
│   │   ├── location-search/
│   │   │   ├── location-search.tsx   # Autocomplete search
│   │   │   └── nearby-button.tsx     # "Use my location"
│   │   ├── decade-navigation/
│   │   │   ├── decade-tabs.tsx       # 1950s | 1960s | 1970s tabs
│   │   │   └── decade-timeline.tsx   # Visual timeline
│   │   ├── place-explorer/
│   │   │   ├── place-grid.tsx        # Filterable place listing
│   │   │   ├── place-filters.tsx     # Category filters
│   │   │   └── place-map.tsx         # Mapbox integration
│   │   └── memory-wall/
│   │       ├── memory-list.tsx       # Community memories
│   │       └── memory-form.tsx       # Submit a memory (future)
│   │
│   ├── layout/
│   │   ├── header.tsx
│   │   ├── footer.tsx
│   │   ├── state-nav.tsx
│   │   └── breadcrumbs.tsx
│   │
│   └── presentational/               # Pure, stateless components
│       ├── location-card.tsx
│       ├── decade-badge.tsx
│       ├── place-card.tsx
│       ├── place-type-icon.tsx
│       ├── timeline-event.tsx
│       ├── historical-photo.tsx
│       ├── population-chart.tsx
│       └── map-marker.tsx
│
├── lib/
│   ├── db.ts
│   ├── queries/
│   │   ├── locations.ts
│   │   ├── decades.ts
│   │   ├── places.ts
│   │   └── geo.ts                    # PostGIS query helpers
│   ├── mapbox.ts
│   └── utils.ts
│
├── stores/
│   ├── location-store.ts             # Selected location, filters
│   └── map-store.ts                  # Map viewport, selected markers
│
└── prisma/
    └── schema.prisma
```

### Component Architecture Principles

**Feature Components:**
- `location-search/` — Manages search state, autocomplete, geolocation
- `decade-navigation/` — Controls decade selection, URL sync
- `place-explorer/` — Handles filtering, sorting, map/list toggle
- `memory-wall/` — Future community features

**Presentational Components (Pure Props → UI):**
- `location-card.tsx` — Renders city name, state, population, thumbnail
- `decade-badge.tsx` — Styled decade label with era-appropriate colors
- `place-card.tsx` — Place name, type icon, years active, thumbnail
- `timeline-event.tsx` — Event date, title, description in timeline format
- `historical-photo.tsx` — Image with caption, date, attribution

**State Management:**
- URL State (`nuqs`): Current location, decade, place filters, map bounds
- Server State: All content via Server Components with `use cache`
- Client State (Zustand): Map viewport, expanded sections, form state

### Key Page Templates

**City Decade Page (`/[state]/[city]/[decade]`):**
```
┌─────────────────────────────────────────────────┐
│ Breadcrumbs: State > City > Decade              │
├─────────────────────────────────────────────────┤
│ [CITY NAME] IN THE [DECADE]                     │
│ "When [population] called it home"              │
├─────────────────────────────────────────────────┤
│ [Decade Tabs: 1950s | 1960s | 1970s | ...]      │
├─────────────────────────────────────────────────┤
│ OVERVIEW                                        │
│ [Rich description of the city in this era]      │
│ [Historical photo gallery]                      │
├─────────────────────────────────────────────────┤
│ PLACES WE REMEMBER                              │
│ [Filter: Schools | Restaurants | Stores | ...]  │
│ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐    │
│ │ Place  │ │ Place  │ │ Place  │ │ Place  │    │
│ │ Card   │ │ Card   │ │ Card   │ │ Card   │    │
│ └────────┘ └────────┘ └────────┘ └────────┘    │
├─────────────────────────────────────────────────┤
│ [AD: Local Business]                            │
├─────────────────────────────────────────────────┤
│ WHAT HAPPENED                                   │
│ [Timeline of local events from this decade]     │
├─────────────────────────────────────────────────┤
│ EXPLORE NEARBY                                  │
│ [Cards for neighboring cities]                  │
└─────────────────────────────────────────────────┘
```

**Individual Place Page (`/[state]/[city]/places/[place]`):**
```
┌─────────────────────────────────────────────────┐
│ Breadcrumbs: State > City > Places > [Name]     │
├─────────────────────────────────────────────────┤
│ [PLACE NAME]                                    │
│ [Type] • [Years Active] • [Address]             │
├─────────────────────────────────────────────────┤
│ ┌─────────────────┐  ┌────────────────────────┐ │
│ │                 │  │ THE STORY              │ │
│ │  HISTORICAL     │  │ [Rich description]     │ │
│ │  PHOTO          │  │                        │ │
│ │  GALLERY        │  │ WHAT MADE IT SPECIAL   │ │
│ │                 │  │ [Bullet points]        │ │
│ └─────────────────┘  └────────────────────────┘ │
├─────────────────────────────────────────────────┤
│ 📍 [Map showing original location]              │
├─────────────────────────────────────────────────┤
│ COMMUNITY MEMORIES                              │
│ "I remember..." [Memory] [Memory] [Memory]      │
├─────────────────────────────────────────────────┤
│ SIMILAR PLACES IN [CITY]                        │
│ [Card] [Card] [Card]                            │
└─────────────────────────────────────────────────┘
```

---

## STYLING REQUIREMENTS (TAILWIND V4)

### Theme Configuration

```css
@import "tailwindcss";

@theme {
  /* Nostalgic sepia-influenced palette */
  --color-memory-50: #fdfaf6;
  --color-memory-100: #faf3e8;
  --color-memory-200: #f3e4cc;
  --color-memory-300: #e8cfa5;
  --color-memory-400: #d9b176;
  --color-memory-500: #c99350;
  --color-memory-600: #b47a3d;
  --color-memory-700: #965f33;
  --color-memory-800: #7a4d2e;
  --color-memory-900: #654029;
  
  /* Decade accent colors */
  --color-decade-50s: #e11d48;   /* Atomic age red */
  --color-decade-60s: #7c3aed;   /* Psychedelic purple */
  --color-decade-70s: #ca8a04;   /* Harvest gold */
  --color-decade-80s: #ec4899;   /* Neon pink */
  --color-decade-90s: #06b6d4;   /* Teal */
}
```

### Visual Treatment
- Historical photos with subtle sepia overlay option
- Era-appropriate accent colors for decade navigation
- Large, readable fonts for older eyes (18px+ base)
- Map styling with vintage/muted aesthetic

---

## DEPLOYMENT & AUTOMATION

### GitHub Actions Workflow

```yaml
name: Generate Hometown History

on:
  schedule:
    - cron: '0 2 * * 0'  # Weekly on Sunday
  workflow_dispatch:
    inputs:
      state:
        description: 'State to generate (2-letter code)'
        required: true
      city:
        description: 'Specific city (optional)'
        required: false

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - name: Generate content
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          if [ -n "${{ inputs.city }}" ]; then
            npx tsx scripts/generate-city.ts ${{ inputs.state }} "${{ inputs.city }}"
          else
            npx tsx scripts/generate-state.ts ${{ inputs.state }}
          fi
      - name: Sync search index
        run: npx tsx scripts/sync-search-index.ts
```

### Scaling Strategy

1. **Phase 1:** Generate top 500 US cities (by population)
2. **Phase 2:** Expand to all cities > 10,000 population (~2,500 cities)
3. **Phase 3:** Add suburbs and towns > 2,500 population (~15,000)
4. **Phase 4:** Complete coverage of all incorporated places (~30,000)

Each city generates 5 decade pages + 20-50 place pages = **150,000-1,500,000 pages**

---

## REVENUE OPTIMIZATION

- **Hyperlocal Ad Targeting:** Sell premium placements to local businesses, healthcare, real estate
- **Regional Sponsors:** Banks, hospital systems, senior living facilities
- **Photo Submission:** Future premium feature for photo uploads
- **Print Books:** Generate "Remember [City]" coffee table books on demand
- **Email Newsletters:** Weekly "[City] This Week in History" digests

---

## EXPECTED OUTPUT

When executing this prompt, the AI agent should produce:

1. Complete Prisma schema with PostGIS integration
2. Location seeding scripts with Census data
3. Generator scripts with decade-specific prompts
4. Next.js 16 app with geographic routing
5. Component library with feature/presentational split
6. Mapbox integration for location visualization
7. Tailwind v4 theme with nostalgic palette
8. GitHub Actions for state-by-state generation

**START BUILDING.**
