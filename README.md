# PIO DURAN EMS NC II Training

A comprehensive, offline-first Progressive Web App for reviewing Emergency Medical Service NC II TESDA competency standards in the Philippines. Built with Next.js 16, featuring an interactive learning roadmap, gamified study tools, AI-powered voice and chat assistance, and full offline PWA support.

---

## 🚑 Features

### 📖 Learning Roadmap
8 comprehensive modules aligned with TESDA EMS NC II competency standards:
- **OSH & Health** — Occupational safety, BSI, hazard awareness
- **Life on the Line** — EMS roles, TESDA training regulations
- **First Aider** — Primary/secondary survey, wound care, burns
- **Rules & Law** — RA 10871, RA 11058, legal responsibilities
- **Action Plan** — MCI triage, incident command, START triage
- **AMATS** — Ambulance management, vehicle checks, comms
- **Assessment & Procedure** — Patient assessment, vital signs, SAMPLE/OPQRST
- **Chain of Survival** — AHA 2025 BLS, CPR, AED, TTM

### 📚 Study & Review
- **Competency Modules** — 15 modules with reviewer notes, procedures, visuals, key points, assessor questions, memorization tips, flashcards, and mini-quizzes
- **Acronyms** — Complete EMS acronym reference with favorites
- **Definitions** — Key term definitions with categories
- **Drug Reference** — Medication cards with indications, doses, contraindications
- **Notes** — Personal note-taking (up to 50 notes, 5 color themes)
- **Audio Reviewer** — 12 podcast-style audio tracks with full playback controls
- **AI Study Assistant** — "Manny Collins" AI chatbot for EMS questions

### ❤️ Visualization
- **Interactive SVG Diagrams** — Anatomy, heart conduction, airway, pulse points, brain lobes
- **Equipment Gallery** — 16 equipment images with descriptions
- **Infographic Gallery** — 14 TESDA-aligned infographics

### 📋 Practice Assessment
- **Pre-Self Exam** — Timed quiz engine with 260+ questions, category filtering
- **Custom Quiz** — Build custom quizzes by category and difficulty
- **Emergency Scenarios** — Step-by-step decision-making simulations
- **Role-Play Simulation** — Multi-phase team-based scenarios with vital signs
- **Pre-Assessment (Group)** — 9 NC II assessment scenes with step-by-step simulation, timer, and critical step tracking
- **Daily Challenge** — 5-question daily quiz (+50 XP)

### 🎮 Mini-Games
- **Word Unscramble** — 45+ EMS terms across 4 categories, 3 difficulty levels
- **Picture Guess** — Identify 15 equipment items with progressive hint system

### 🗣️ Text-to-Speech (Kokoro-82M)
- 8 American English AI voices (6 female, 2 male)
- Speed control (0.5x–2.0x), auto-read quizzes/flashcards
- Browser TTS fallback for offline use

### 🏆 Gamification
- **XP & Level System** — Earn XP for every study action (25–50 XP per action)
- **16 Achievement Badges** — Progress, quiz, simulation, streak, and special categories
- **Study Streak Calendar** — Track daily study activity
- **Achievement Notifications** — Real-time unlock alerts with history

### 🌐 Bilingual Support
Full English and Filipino (Tagalog) translations for all content and UI.

### 📴 Offline PWA
- **5-layer Service Worker** — Static, dynamic, media, API, and audio caches
- **Offline Mutation Queue** — Queue changes while offline, auto-sync on reconnect
- **Background Sync** — Auto-update cached content
- **Install as App** — Add to home screen for native-like experience

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|-----------|
| **Framework** | Next.js 16 (App Router, standalone output) |
| **Language** | TypeScript 5 |
| **Styling** | Tailwind CSS 4 + shadcn/ui (New York style) |
| **Animations** | Framer Motion |
| **State** | Zustand 5 |
| **Database** | Prisma 6 ORM + SQLite |
| **AI Chat** | z-ai-web-dev-sdk (multi-provider: OpenAI, Anthropic, Google, Custom) |
| **TTS** | Kokoro-82M ONNX model via Python FastAPI service |
| **PWA** | Custom Service Worker v6 with IndexedDB |
| **Charts** | Recharts |
| **Icons** | Lucide React |
| **Runtime** | Bun |

---

## 📁 Project Structure

```
src/
├── app/
│   ├── page.tsx                          # Main app shell
│   ├── layout.tsx                        # Root layout + PWA meta
│   ├── globals.css                       # Global styles + CSS vars
│   └── api/
│       ├── tts/route.ts                  # Kokoro TTS API
│       ├── chat/route.ts                 # AI chat API
│       └── admin/
│           ├── [model]/route.ts          # CRUD API (10 models)
│           ├── export/route.ts           # Data export (JSON/CSV)
│           └── seed/route.ts             # DB seed/counts/clear
├── components/
│   ├── ems/                              # 35+ app components
│   │   ├── home-dashboard.tsx
│   │   ├── sidebar.tsx
│   │   ├── header.tsx
│   │   ├── roadmap-section.tsx
│   │   ├── study-section.tsx
│   │   ├── competencies-section.tsx
│   │   ├── visual-section.tsx
│   │   ├── assessment-section.tsx
│   │   ├── audio-reviewer-section.tsx
│   │   ├── ai-assistant.tsx
│   │   ├── game-section.tsx
│   │   ├── word-unscramble-game.tsx
│   │   ├── picture-guess-game.tsx
│   │   ├── focus-timer-section.tsx
│   │   ├── settings-section.tsx
│   │   ├── admin-section.tsx
│   │   └── ...
│   └── ui/                               # 40+ shadcn/ui primitives
├── data/                                 # Static data files
│   ├── roadmap.ts                        # 8 learning modules
│   ├── roadmap-fil.ts                    # Filipino translations
│   ├── questions.ts                      # Quiz questions
│   ├── acronyms.ts                       # EMS acronyms
│   ├── definitions.ts                    # Term definitions
│   ├── drugs.ts                          # Drug reference
│   ├── competencies.ts                   # 15 competency modules
│   ├── competencies-fil.ts               # Filipino translations
│   ├── scenarios.ts                      # Practice scenarios
│   ├── emergency-scenarios.ts            # Emergency simulations
│   ├── assessment-scenes.ts              # NC II assessment scenes
│   ├── roleplay-scenarios.ts             # Role-play scenarios
│   ├── game-data.ts                      # Mini-game data
│   └── translations.ts                   # 200+ i18n keys (EN/FIL)
├── hooks/
│   ├── use-pwa.ts                        # PWA state & offline
│   ├── use-tts.ts                        # Kokoro TTS hook
│   ├── use-translation.ts               # i18n hook
│   ├── use-mobile.ts                     # Mobile detection
│   └── use-toast.ts                      # Toast notifications
├── store/
│   └── app-store.ts                      # Zustand global state
└── lib/
    ├── db.ts                             # Prisma client
    └── utils.ts                          # Utility functions

public/
├── sw.js                                 # Service Worker v6
├── manifest.json                         # PWA manifest
├── offline.html                          # Offline fallback
├── audio/                                # 12 MP3 audio tracks
├── equipment/                            # 16 equipment images
├── infographics/                         # 14 infographic images
├── icons/                                # PWA icons (72–512px)
└── pio-duran-ems-logo.png               # App logo

mini-services/
└── kokoro-tts/                           # Kokoro TTS FastAPI service
    ├── main.py                           # Service entry point
    ├── server.py                         # Kokoro server logic
    └── requirements.txt                  # Python dependencies

prisma/
└── schema.prisma                         # 10-model SQLite schema
```

---

## 🚀 Getting Started

### Prerequisites
- **Bun** >= 1.0
- **Python** >= 3.10 (for Kokoro TTS)
- **Node.js** >= 20 (for some tooling)

### Installation

```bash
# Clone the repository
git clone <repo-url>
cd my-project

# Install dependencies
bun install

# Set up the database
bun run db:push

# (Optional) Seed the database
# This can also be done via the Admin panel in the app
```

### Development

```bash
# Start the Next.js dev server (port 3000)
bun run dev

# Start the Kokoro TTS service (port 3005) — in a separate terminal
cd mini-services/kokoro-tts
pip install -r requirements.txt
python main.py
```

### Production

```bash
# Build for production
bun run build

# Start production server
bun run start
```

### Database Commands

```bash
bun run db:push       # Push schema to SQLite
bun run db:generate   # Generate Prisma client
bun run db:migrate    # Run migrations
bun run db:reset      # Reset database
```

---

## 🔊 Text-to-Speech (Kokoro-82M)

The app uses [Kokoro-82M](https://github.com/hexgrad/kokoro), an open-source neural TTS model, for high-quality AI voice synthesis.

### Available Voices (American English)

| Voice ID | Name | Gender |
|----------|------|--------|
| `af_heart` | Heart | Female |
| `af_bella` | Bella | Female |
| `af_nicole` | Nicole | Female |
| `af_sarah` | Sarah | Female |
| `af_nova` | Nova | Female |
| `af_sky` | Sky | Female |
| `am_adam` | Adam | Male |
| `am_michael` | Michael | Male |

### Architecture
1. **Primary**: Persistent Python subprocess (lower latency, ~0.5–1s)
2. **Alternative**: Standalone FastAPI service on port 3005 (OpenAI-compatible API)
3. **Fallback**: Browser's built-in `SpeechSynthesis` API (works offline)

---

## 🎮 Gamification

### XP Rewards

| Action | XP |
|--------|----|
| Read a topic | +25 |
| Complete a quiz | +30 |
| Perfect quiz score | +50 (bonus) |
| Complete a simulation | +40 |
| Bookmark a term | +5 |
| Daily login | +10 |
| Module knowledge check | +15 |
| Daily challenge | +50 |
| Focus session | +20 |

### Achievement Badges

| Badge | How to Earn |
|-------|-------------|
| 👣 First Step | Read your first topic |
| 🏁 Halfway There | Complete 4 of 8 roadmap topics |
| 🏆 Roadmap Master | Complete all 8 roadmap topics |
| 📝 Quiz Novice | Complete your first quiz |
| ⭐ Quiz Ace | Score 90%+ on a quiz |
| 🧠 Quiz Master | Complete 5 quizzes |
| 🦸 Scenario Hero | Complete your first simulation |
| 🎖️ Scenario Veteran | Complete 5 simulations |
| 🔥 3-Day Streak | Study 3 days in a row |
| 🔥 7-Day Streak | Study 7 days in a row |
| 💎 30-Day Streak | Study 30 days in a row |
| 📚 Bookworm | Bookmark 10 terms |
| 💊 Drug Expert | Review all drug cards |
| 🎯 Self-Aware | Complete the diagnostic assessment |
| ✅ Assessment Ready | Complete a full assessment checklist |
| ⏱️ Focus Champion | Complete 4 focus sessions in one day |

---

## 📴 Offline & PWA

### Service Worker Caching Strategy

| Cache Layer | Strategy | Max Entries | TTL |
|-------------|----------|-------------|-----|
| Static (`/_next/static/`) | Cache-first | — | 30 days |
| Dynamic (HTML/pages) | Network-first → cache fallback | 200 | 30 days |
| Media (equipment, infographics) | Cache-first | 200 | 30 days |
| Audio (MP3 podcasts) | Cache-first | 60 | 30 days |
| API (`/api/chat`) | Stale-while-revalidate | 100 | 30 days |

### Offline Features
- **Mutation Queue**: POST/PUT/DELETE requests are queued in IndexedDB and replayed on reconnect
- **Background Sync**: Auto-sync tags for progress, exam history, statistics
- **Periodic Sync**: Auto-updates cached content when idle
- **Pre-caching**: 45+ static assets, 12 audio tracks, equipment images, infographics
- **Request Deduplication**: Prevents duplicate in-flight network requests
- **Cache Management**: In-app UI to view cache size, clear caches, download all content

### Installing as PWA
1. Open the app in Chrome/Edge/Safari
2. Click "Install" when prompted, or use the browser's install option
3. The app launches in standalone mode (no browser chrome)
4. Full offline access to all cached content

---

## 🌐 Internationalization

All UI text and content support **English** and **Filipino (Tagalog)**:

- 200+ translation keys covering navigation, content, settings, and more
- Roadmap lessons with full Filipino translations
- Competency module translations
- Language toggle in header (EN/FIL)
- Automatic Filipino voice detection for TTS

---

## 🎨 Audio Reviewer Tracks

| # | Title | Category | Duration |
|---|-------|----------|----------|
| 1 | Patient Assessment and BLS Skills | BLS | ~5 min |
| 2 | EMS Assessment Podcast Simulation | Assessment | ~6 min |
| 3 | EMS NC II Assessment Q&A | Assessment | ~8 min |
| 4 | Vehicular Accident Response Simulation | Simulation | ~5 min |
| 5 | Quick First Aid Guide | First Aid | ~4 min |
| 6 | Road Safety Tips for EMS Drivers (EP1) | Safety | ~4 min |
| 7 | Road Safety Tips for EMS Drivers (EP2) | Safety | ~5 min |
| 8 | Proper Bandaging Techniques | First Aid | ~4 min |
| 9 | Assessment Guide | Assessment | ~5 min |
| 10 | EMS Competencies Overview | General | ~8 min |
| 11 | EMT Laws, Regulations & Ethics | General | ~7 min |
| 12 | EMT & Ambulance Equipment | General | ~8 min |

---

## 🗄️ Database Schema

10 Prisma models backed by SQLite:

| Model | Purpose |
|-------|---------|
| `RoadmapTopic` | Learning modules with sections, key points |
| `Question` | Quiz questions with options and explanations |
| `Acronym` | EMS acronyms and definitions |
| `Definition` | Term definitions with examples |
| `Drug` | Medication reference cards |
| `CompetencyModule` | Competency modules with procedures, flashcards, quizzes |
| `Scenario` | Practice decision scenarios |
| `EmergencyScenario` | Emergency simulations with vitals and steps |
| `AssessmentScene` | NC II assessment procedures |
| `RoleplayScenario` | Team-based role-play simulations |

---

## 🤖 AI Assistant

The built-in AI chatbot "Manny Collins" supports multiple providers:

| Provider | Models |
|----------|--------|
| **ZAI** (default) | z-ai-web-dev-sdk |
| **OpenAI** | GPT-4, GPT-3.5, etc. |
| **Anthropic** | Claude models |
| **Google** | Gemini models |
| **Custom** | Any OpenAI-compatible endpoint |

Configure in **Settings → AI Assistant** with your API key.

---

## 📊 Admin Panel

Access the admin panel via the sidebar (visible only when enabled):

- **CRUD Management** — Create, read, update, delete all 10 data models
- **Search & Pagination** — Filter records with text search
- **Data Export** — Export questions, acronyms, definitions as JSON or CSV
- **Database Seeding** — Populate DB from static TypeScript data files
- **Database Reset** — Clear all records

---

## 📱 Responsive Design

- **Mobile-first** layout with 44px minimum touch targets
- **Bottom navigation** on mobile (Home, Study, Quiz, Equipment, Menu)
- **Sidebar** navigation on desktop (collapsible on mobile)
- **Dark/Light mode** with system preference detection
- **Font size** options (Small, Medium, Large)
- **Reduced motion** support for accessibility

---

## 🔧 Configuration

### Environment Variables

```env
DATABASE_URL="file:./db/custom.db"
```

### Key Config Files

| File | Purpose |
|------|---------|
| `next.config.ts` | Next.js config (standalone output, Turbopack) |
| `tailwind.config.ts` | Tailwind CSS with custom EMS colors |
| `components.json` | shadcn/ui component configuration |
| `tsconfig.json` | TypeScript with `@/*` path alias |
| `Caddyfile` | Reverse proxy (port 81 → 3000) |
| `public/manifest.json` | PWA manifest |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│                   Browser                    │
│  ┌─────────┐  ┌──────────┐  ┌───────────┐ │
│  │ Next.js  │  │ Service  │  │ IndexedDB │ │
│  │   App    │  │ Worker   │  │  (Queue)  │ │
│  └────┬─────┘  └────┬─────┘  └───────────┘ │
└───────┼──────────────┼──────────────────────┘
        │              │
   ┌────┴────┐    ┌────┴────┐
   │ Caddy   │    │ Cache   │
   │ :81     │    │ Layers  │
   └────┬────┘    └─────────┘
        │
   ┌────┴────┐
   │ Next.js │  Port 3000
   │ Server  │
   └────┬────┘
        │
   ┌────┴──────────────────────┐
   │                           │
   │    ┌──────────────┐       │
   │    │   SQLite DB  │       │
   │    └──────────────┘       │
   │                           │
   │    ┌──────────────┐       │
   │    │  API Routes  │       │
   │    │  /api/tts    │───────┼──→ Kokoro TTS (port 3005)
   │    │  /api/chat   │───────┼──→ AI Providers
   │    │  /api/admin  │       │
   │    └──────────────┘       │
   │                           │
   └───────────────────────────┘
```

---

## 📜 License

This project is for educational purposes, aligned with TESDA EMS NC II competency standards for the Philippines.

---

<div align="center">

**Built with ❤️ for EMS students and practitioners**

*PIO DURAN EMS NC II Training — Review smarter, respond faster.*

</div>
#   p i o d u r a n - e m s  
 