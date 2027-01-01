# Mumbai University CGPA Calculator

A modern, production-ready CGPA calculator for Mumbai University Computer Engineering students (NEP 2020). Supports **Semester 3** and **Semester 4** with a configuration-driven architecture that makes adding future semesters trivial.

[![Deployed on Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black?logo=vercel)](https://cgpa-calculator-sem-3-git-main-sumit-singhs-projects-dc132a62.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-14-black?logo=next.js)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)](https://typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-38bdf8?logo=tailwindcss)](https://tailwindcss.com)

---

## Features

- **Multi-Semester Support** — Switch between Semester 3 and Semester 4 with a single click
- **Multi-Branch Support (Sem 3)** — Computer Engineering, Information Technology, EXTC
- **Component-based Input** — Separate fields for External, Internal, TW, OR, and Oral marks
- **Auto-focus Navigation** — Moves to the next field automatically when max digits are reached
- **Minimum Marks Validation** — Enforces MU-specific pass criteria per component
- **Real-time SGPA Calculation** — Live calculation as marks are entered
- **Subject-wise Breakdown Table** — Shows Marks, %, Grade, GP, Credits, and Cr×GP per subject
- **Percentage-based Grading** — Strict MU grading (O: ≥90%, A+: 80–89%, …, F: <40%)
- **Grade Distribution Summary** — Visual count of each grade earned
- **Visual Feedback** — Color-coded grades and inline failure warnings
- **Dark Mode Support** — Auto dark/light theme
- **Animated Starfield Background** — Premium visual experience
- **Responsive Design** — Works on desktop, tablet, and mobile

---

## Supported Semesters

### Semester 3 — Computer Engineering (22 Credits)

#### Theory Subjects
| Subject | Components | Max Marks | Credits |
|---------|-----------|-----------|---------|
| Engineering Mathematics – III | External (60) + Internal (40) + TW (25) | 125 | 3 |
| Discrete Structure and Graph Theory | External (60) + Internal (40) | 100 | 3 |
| Analysis of Algorithms | External (60) + Internal (40) | 100 | 3 |
| Computer Organization & Architecture | External (60) + Internal (40) | 100 | 3 |
| Open Elective | External (30) + Internal (20) | 50 | 2 |

#### Practicals / TW
| Subject | Components | Max Marks | Credits |
|---------|-----------|-----------|---------|
| AOA Lab | OR (25) + TW (25) | 50 | 1 |
| COA Lab | OR (25) + TW (25) | 50 | 1 |
| Full Stack Java Programming | OR (25) + TW (50) | 75 | 2 |
| Entrepreneurship Development | TW (50) | 50 | 2 |
| Environmental Science & Engineering | TW (50) | 50 | 2 |

> Also available for **Information Technology** and **EXTC** branches under Semester 3.

---

### Semester 4 — Computer Engineering (23 Credits)

#### Theory Subjects
| Subject | Components | Max Marks | Credits |
|---------|-----------|-----------|---------|
| Basics of Financial Services | External (30) + Internal (20) | 50 | 2 |
| Computational Theory | External (60) + Internal (40) | 100 | 3 |
| Database Management System | External (60) + Internal (40) | 100 | 3 |
| Operating System | External (60) + Internal (40) | 100 | 3 |

#### Practicals / TW
| Subject | Components | Max Marks | Credits |
|---------|-----------|-----------|---------|
| DBMS Lab | Oral (25) + TW (25) | 50 | 1 |
| Operating System Lab | Oral (25) + TW (25) | 50 | 1 |
| Introduction to Web Technologies | External (60) + Internal (40) | 100 | 3 |
| Web Technologies Lab | Oral (25) + TW (25) | 50 | 1 |
| Business Model Development | TW (50) | 50 | 2 |
| Design Thinking | TW (50) | 50 | 2 |
| Mini Project | Oral (25) + TW (50) | 75 | 2 |

---

## Grading Scale (Mumbai University — Strict)

| Grade | Percentage | Grade Points |
|-------|------------|--------------|
| O     | ≥ 90%      | 10           |
| A+    | 80–89%     | 9            |
| A     | 70–79%     | 8            |
| B+    | 60–69%     | 7            |
| B     | 55–59%     | 6            |
| C     | 50–54%     | 5            |
| D     | 40–49%     | 4            |
| F     | < 40%      | 0            |

> Grades are computed on **percentage**, not raw marks.  
> If a component is below the minimum passing mark, the subject is marked **Failed (F)** regardless of overall percentage.

### SGPA Formula

```
SGPA = Σ(Credit × Grade Point) / Σ(Credits)
```

---

## Minimum Marks Requirements

### Semester 3 — Computer Engineering
- OE External: min 12 / 30 | Internal: min 8 / 20
- Other Theory External: min 24 / 60 | Internal: min 16 / 40
- Maths TW: min 10 / 25
- AOA / COA Lab OR & TW: min 10 / 25 each
- FSJP OR: min 10 / 25 | TW: min 20 / 50
- ED / ESE TW: min 20 / 50

### Semester 4 — Computer Engineering
- BFS External: min 12 / 30 | Internal: min 8 / 20
- Other Theory External: min 24 / 60 | Internal: min 16 / 40
- Labs (Oral & TW): min 10 / 25 each
- BMD / DT TW: min 20 / 50
- Mini Project Oral: min 10 / 25 | TW: min 20 / 50

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript 5 (strict mode) |
| Styling | Tailwind CSS 3 |
| Font | Inter (Google Fonts) |
| Analytics | Vercel Analytics |
| Performance | Vercel Speed Insights |
| Hosting | Vercel |

---

## Project Structure

```
├── app/
│   ├── components/
│   │   ├── Calculator.tsx        # Main calculator — semester/branch selector,
│   │   │                         # subject inputs, grading reference panel,
│   │   │                         # subject breakdown table
│   │   ├── SubjectInput.tsx      # Individual subject input card
│   │   ├── Results.tsx           # SGPA results panel with grade distribution
│   │   └── StarfieldBackground.tsx # Animated starfield canvas
│   ├── grading.ts                # MU grading logic (calculateGrade, calculateSGPA)
│   ├── subjects.ts               # SEMESTER_CONFIG — single source of truth for
│   │                             # all subjects, credits, components, min marks
│   ├── types.ts                  # TypeScript interfaces (Subject, Semester, etc.)
│   ├── globals.css               # Global styles
│   ├── layout.tsx                # Root layout with starfield background
│   ├── page.tsx                  # Home page
│   └── sitemap.ts                # SEO sitemap
├── public/                       # Static assets
├── tailwind.config.ts            # Tailwind configuration
├── tsconfig.json                 # TypeScript configuration (strict)
└── package.json                  # Dependencies
```

---

## Architecture — Adding New Semesters

The app is **100% configuration-driven**. To add Semester 5 (or any future semester), edit only `app/subjects.ts`:

### Step 1 — Define the raw subjects array

```ts
const SEM5_COMPUTER_RAW = [
  {
    code: 'SUB1',
    name: 'Subject Name',
    credits: 3,
    components: [
      { name: 'External', minMarks: 24, maxMarks: 60 },
      { name: 'Internal', minMarks: 16, maxMarks: 40 },
    ],
  },
  // ... more subjects
];
```

### Step 2 — Register in SEMESTER_CONFIG

```ts
// In SEMESTER_CONFIG object inside subjects.ts:
sem5: {
  meta: {
    label: 'Semester 5',
    totalCredits: 24,
    branches: [{ key: 'computer', label: 'Computer Engineering' }],
  },
  branches: {
    computer: SEM5_COMPUTER_RAW.map(makeSubject),
  },
  practicalStartIndex: {
    computer: 5, // index where practicals begin in the array
  },
},
```

**That's it.** The semester selector UI, subject inputs, validation, SGPA calculation, and breakdown table all update automatically. No UI changes needed.

---

## Getting Started

### Prerequisites

- Node.js 18+
- npm

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/sumsin6996-dev/CGPA-Calculator-SEM-3.git
cd CGPA-Calculator-SEM-3

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env.local
# Edit .env.local and add your Google AdSense publisher ID (optional)

# 4. Start development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build

```bash
npm run build
npm start
```

---

## Usage

1. **Select your Semester** — click "Semester 3" or "Semester 4" at the top
2. **Select your Branch** (Semester 3 only) — Computer Engineering, IT, or EXTC
3. **Enter marks** for each subject component
4. The calculator validates minimum marks per component in real time
5. Grades, percentages, and SGPA are computed instantly
6. A **Subject-wise Breakdown Table** appears in the results panel showing full details
7. Click **Reset All** to clear and start over

---

## Contributing

Contributions are welcome! Please open an issue or submit a Pull Request.

When adding support for a new semester or branch, follow the configuration-driven pattern in `app/subjects.ts` — no UI changes should be needed.

---

## License

MIT License — free to use for personal and educational purposes.

---

## Author

Built by **Sumit Singh** for Mumbai University students (NEP 2020).

- [LinkedIn](https://www.linkedin.com/in/sumit-singh-860594328)
- [GitHub](https://github.com/sumsin6996-dev)

## Acknowledgments

- Mumbai University for the official grading system specifications
- Next.js team for the framework
- Tailwind CSS for utility-first styling
- Vercel for seamless deployment
