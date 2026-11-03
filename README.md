# AI Health Companion (هم‌راه سلامت هوشمند)

<div align="center">

![AI Health Companion Logo](public/logo.png)

**Your Intelligent Health & Wellness Partner**

[![Next.js](https://img.shields.io/badge/Next.js-16.2.0-black?logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Prisma](https://img.shields.io/badge/Prisma-6.9-2D3748?logo=prisma&logoColor=white)](https://www.prisma.io/)
[![NextAuth.js](https://img.shields.io/badge/NextAuth.js-4.24-FF6F61?logo=nextauth&logoColor=white)](https://next-auth.js.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[🇬🇧 English](#-ai-health-companion-هم‌راه-سلامت-هوشمند) • [🇮🇷 فارسی](README.fa.md) • [📖 Documentation](#-documentation) • [🚀 Quick Start](#-quick-start) • [🤝 Contributing](#-contributing)

</div>

---

## 🌟 Overview

**AI Health Companion** is a comprehensive, Persian-first health and wellness platform that combines **AI-powered health insights**, **personalized tracking**, **medical record management**, and **telehealth integration** to empower users in their health journey.

### 🎯 Why AI Health Companion?

| Problem | AI Health Companion Solution |
|---------|------------------------------|
| Fragmented health data across apps | **Unified health dashboard** — vitals, labs, medications, appointments |
| Generic health advice | **AI-personalized insights** based on your history & goals |
| Language barrier for Persian speakers | **Full Persian RTL support** with medical terminology |
| No longitudinal health view | **Trend analysis** with charts & anomaly detection |
| Medication adherence challenges | **Smart reminders** with interaction checking |

---

## ✨ Features

### 🏥 **Health Dashboard**
- **Vitals tracking**: BP, heart rate, glucose, weight, SpO₂, temperature
- **Lab results** with reference ranges & trend visualization (Recharts)
- **Medication manager** with dosage, schedule, refill alerts
- **Appointment calendar** with Jalali dates & reminders

### 🤖 **AI Health Assistant**
- Symptom analysis with differential suggestions
- Lab result interpretation in plain Persian
- Drug interaction checker
- Personalized lifestyle recommendations
- Health risk assessment questionnaires

### 📊 **Analytics & Insights**
- **Longitudinal trends** (30d/90d/1y/All) with anomaly detection
- **Correlation analysis** (e.g., sleep ↔ glucose, activity ↔ BP)
- **Goal tracking** with progress rings & streaks
- **Export reports** (PDF/CSV) for doctor visits

### 💊 **Medication Management**
- Multi-dose schedules with Persian time formats
- Interaction warnings (drug-drug, drug-food, drug-condition)
- Refill reminders with pharmacy locator
- Adherence analytics & reports

### 🩺 **Medical Records**
- **FHIR-compliant** data model via Prisma
- Document upload (PDF/Image) with OCR text extraction
- Immunization records with schedule
- Allergy & condition registry
- Emergency access card (QR code)

### 🌍 **Persian-First Experience**
| Feature | Implementation |
|---------|----------------|
| **RTL Layouts** | Tailwind RTL + CSS logical properties |
| **Typography** | Vazirmatn for Persian, Inter for Latin |
| **Calendar** | Jalali (Persian) with Gregorian sync |
| **Numerals** | Persian digits (۱۲۳) in all displays |
| **Medical Terms** | Persian medical terminology dictionary |
| **Voice Input** | Persian speech-to-text for symptoms |

---

## 🏗️ Architecture

### Tech Stack

| Layer | Technology | Version |
|-------|------------|---------|
| **Framework** | Next.js (App Router) | 16.2.0 |
| **Runtime** | React | 19 |
| **Language** | TypeScript | 5.7 (Strict) |
| **Styling** | Tailwind CSS | 3.4 |
| **Database** | PostgreSQL + Prisma ORM | 6.9 |
| **Auth** | NextAuth.js (Credentials + OAuth) | 4.24 |
| **Charts** | Recharts | 2.15 |
| **Animation** | Framer Motion | 11.0 |
| **State** | Zustand | 5.0 |
| **Validation** | Zod | 3.x |
| **Testing** | Vitest + Playwright | 3.0 / 1.49 |
| **Deployment** | Vercel + Neon/PostgreSQL | - |

### Database Schema (Prisma)

```prisma
// Core models
model User {
  id            String    @id @default(cuid())
  email         String    @unique
  name          String?
  passwordHash  String?
  role          Role      @default(PATIENT)
  profile       Profile?
  vitals        Vital[]
  medications   Medication[]
  appointments  Appointment[]
  labResults    LabResult[]
  documents     Document[]
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
}

model Vital {
  id        String   @id @default(cuid())
  userId    String
  type      VitalType // BP_SYSTOLIC, BP_DIASTOLIC, HEART_RATE, GLUCOSE, WEIGHT, SPO2, TEMPERATURE
  value     Float
  unit      String
  recordedAt DateTime
  source    String   @default("MANUAL") // MANUAL, DEVICE, IMPORT
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model Medication {
  id          String   @id @default(cuid())
  userId      String
  name        String
  dosage      String
  frequency   String   // JSON: { times: ["08:00", "20:00"], days: [1,2,3,4,5,6,7] }
  startDate   DateTime
  endDate     DateTime?
  instructions String?
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model Appointment {
  id          String   @id @default(cuid())
  userId      String
  title       String
  provider    String
  type        AppointmentType // CHECKUP, SPECIALIST, LAB, IMAGING, TELEHEALTH
  scheduledAt DateTime
  duration    Int      @default(30) // minutes
  status      AppointmentStatus @default(SCHEDULED)
  notes       String?
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

// ... LabResult, Document, Profile, etc.
```

### Project Structure

```
ai-health-companion/
├── prisma/
│   ├── schema.prisma           # Database schema
│   └── migrations/             # Migration history
├── public/                     # Static assets
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── (auth)/             # Auth routes (sign-in, sign-up, onboarding)
│   │   ├── (dashboard)/        # Protected dashboard
│   │   │   ├── dashboard/      # Main health dashboard
│   │   │   ├── vitals/         # Vitals tracking
│   │   │   ├── medications/    # Medication manager
│   │   │   ├── appointments/   # Calendar & appointments
│   │   │   ├── labs/           # Lab results
│   │   │   ├── records/        # Medical records
│   │   │   ├── ai/             # AI health assistant
│   │   │   └── settings/       # Profile & preferences
│   │   ├── api/                # API routes
│   │   │   ├── vitals/         # CRUD for vitals
│   │   │   ├── medications/    # CRUD + interactions
│   │   │   ├── appointments/   # Calendar API
│   │   │   ├── ai/             # AI analysis endpoints
│   │   │   └── auth/           # NextAuth endpoints
│   │   ├── globals.css         # Global styles
│   │   ├── layout.tsx          # Root layout
│   │   └── page.tsx            # Landing page
│   ├── components/
│   │   ├── ui/                 # shadcn/ui components
│   │   ├── charts/             # Recharts wrappers
│   │   ├── forms/              # Form components (React Hook Form + Zod)
│   │   └── health/             # Domain-specific components
│   ├── lib/
│   │   ├── prisma.ts           # Prisma client singleton
│   │   ├── auth.ts             # NextAuth config
│   │   ├── ai/                 # AI service (OpenAI/Claude)
│   │   ├── validation/         # Zod schemas
│   │   └── utils/              # Persian utilities (dates, numerals)
│   ├── hooks/                  # Custom React hooks
│   ├── store/                  # Zustand stores
│   └── types/                  # TypeScript types
├── .env.example
├── package.json
├── tsconfig.json
├── next.config.ts
├── tailwind.config.ts
└── vitest.config.ts
```

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** v22+
- **npm** 10+ (or pnpm/yarn)
- **PostgreSQL** database (local or cloud: Neon, Supabase, Railway)
- **OpenAI/Claude API key** for AI features
- **OAuth credentials** (Google, GitHub) for social login

### Installation

```bash
# Clone the repository
git clone https://github.com/mohammadhossein-asadi/ai-health-companion.git
cd ai-health-companion

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local
# Edit .env.local with your credentials

# Set up database
npm run db:generate  # Generate Prisma client
npm run db:push      # Push schema to database

# Start development server
npm run dev
```

### Environment Variables

```env
# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_APP_NAME="AI Health Companion"

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/health_companion

# NextAuth
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your-super-secret-key-min-32-chars

# OAuth Providers
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
GITHUB_CLIENT_ID=...
GITHUB_CLIENT_SECRET=...

# AI Service
OPENAI_API_KEY=sk-...
# OR
ANTHROPIC_API_KEY=sk-ant-...

# Email (Resend)
RESEND_API_KEY=re_...
EMAIL_FROM="AI Health Companion <noreply@health.ai>"

# Optional: File storage (AWS S3 / Cloudflare R2)
S3_ACCESS_KEY_ID=...
S3_SECRET_ACCESS_KEY=...
S3_BUCKET=health-companion-uploads
S3_REGION=us-east-1
```

### Database Commands

```bash
# Generate Prisma client after schema changes
npm run db:generate

# Push schema changes (development)
npm run db:push

# Create migration (production)
npm run db:migrate --name "add_vital_types"

# Open Prisma Studio
npx prisma studio

# Reset database (careful!)
npm run db:reset
```

---

## 🛠️ Development

### Available Commands

```bash
# Development
npm run dev          # Start dev server with Turbopack
npm run build        # Production build
npm run start        # Start production server

# Code Quality
npm run lint         # ESLint (Next.js config)

# Database
npm run db:generate  # Generate Prisma client
npm run db:push      # Push schema to DB
npm run db:migrate   # Create & run migration
npm run db:studio    # Open Prisma Studio

# Testing
npm test             # Run Vitest tests
npm run test:watch   # Watch mode
npm run test:e2e     # Playwright E2E tests
```

---

## 🧪 Testing

```bash
# Unit tests
npm test

# E2E tests
npm run test:e2e

# Coverage
npm test -- --coverage
```

**Test Coverage:**
- Vital calculation utilities
- Medication schedule parsing
- Persian date/number formatting
- AI prompt/response handling
- API route validation (Zod)
- Auth flows (NextAuth)

---

## 📚 Documentation

| Document | Description |
|----------|-------------|
| [Architecture](docs/ARCHITECTURE.md) | System design & data flow |
| [Database Schema](docs/DATABASE_SCHEMA.md) | Prisma models & relationships |
| [AI Integration](docs/AI_INTEGRATION.md) | Prompts, models, safety |
| [Medical Standards](docs/MEDICAL_STANDARDS.md) | FHIR, LOINC, ICD-10 mapping |
| [Persian UX](docs/PERSIAN_UX.md) | RTL, medical terminology |
| [Deployment](docs/DEPLOYMENT.md) | Vercel + Neon setup |

---

## 🚀 Deployment

### Vercel + Neon (Recommended)

```bash
# 1. Push to GitHub
git push origin main

# 2. Import in Vercel
# - Connect GitHub repo
# - Add all env vars from .env.example
# - Set DATABASE_URL to Neon connection string

# 3. Run migrations on Neon
# In Vercel: Settings > Functions > Build Command: npm run build && npm run db:migrate deploy
```

### Docker

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY prisma ./prisma/
RUN npx prisma generate
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

---

## 🔒 Security & Privacy

- **HIPAA-aware** architecture (BAA-ready infrastructure)
- **End-to-end encryption** for sensitive medical documents
- **Row-level security** via Prisma middleware
- **Audit logging** for all medical record access
- **Consent management** for data sharing
- **Automatic data retention** policies
- **Penetration testing** via GitHub CodeQL

See [SECURITY.md](SECURITY.md) for details.

---

## 🤝 Contributing

We welcome contributions! Please read our [Contributing Guide](CONTRIBUTING.md) first.

### Medical Software Guidelines

- All health calculations **must include unit tests**
- AI responses **must include disclaimers** (not medical advice)
- Persian medical terms **must be verified** by native speakers
- Accessibility **WCAG 2.1 AA** minimum

---

## 📋 Roadmap

### ✅ Completed (v2.0)

- [x] Next.js 16 + React 19 + TypeScript
- [x] Prisma + PostgreSQL with full schema
- [x] NextAuth.js authentication
- [x] Vitals tracking with charts
- [x] Medication management
- [x] Appointment calendar (Jalali)
- [x] Persian RTL + Vazirmatn
- [x] AI health assistant (basic)

### 🔄 In Progress (v2.1)

- [ ] Lab results with LOINC codes
- [ ] Drug interaction engine
- [ ] Document upload + OCR
- [ ] PDF report generation
- [ ] FHIR export/import

### 📅 Planned (v3.0+)

- [ ] Mobile app (React Native)
- [ ] Wearable integration (Google Fit, Apple Health)
- [ ] Telehealth video consultations
- [ ] Family/caregiver access
- [ ] Clinical trial matching
- [ ] Genomic data integration
- [ ] AI-powered early warning system

---

## 📄 License

**MIT License** — See [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments

- **Prisma** — Type-safe database ORM
- **NextAuth.js** — Authentication for Next.js
- **Recharts** — Composable charting library
- **Framer Motion** — Animation library
- **Vazirmatn Font** — Persian typography by Rastikerdar
- **Tailwind CSS** — Utility-first styling

---

## 📞 Support & Community

- **Documentation**: [docs/](docs/)
- **Issues**: [GitHub Issues](https://github.com/mohammadhossein-asadi/ai-health-companion/issues)
- **Discussions**: [GitHub Discussions](https://github.com/mohammadhossein-asadi/ai-health-companion/discussions)
- **Email**: support@health.ai

---

<div align="center">

**Built with ❤️ for Persian-speaking health-conscious individuals worldwide**

[🇬🇧 English](README.md) • [🇮🇷 فارسی](README.fa.md) • [⭐ Star us on GitHub](https://github.com/mohammadhossein-asadi/ai-health-companion)

</div>