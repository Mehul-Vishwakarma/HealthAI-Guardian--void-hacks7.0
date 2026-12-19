# HealthAI Guardian

A React + TypeScript health-assistant **prototype** built at VOID Hacks 7.0.
Gemini 2.5 Flash powers the chat and voice output; red-flag symptom detection
is rule-based; vitals, risk scores, MRI analysis and face analysis are
simulated on the client. There is no backend and no database.

**Live demo:** https://healthguardianai-two.vercel.app/
**Repository:** https://github.com/Mehul-Vishwakarma/HealthAI-Guardian--void-hacks7.0

> This is a hackathon prototype, **not a diagnostic tool** and not production
> software. Medical disclaimers are shown in the app. Do not use it for real
> medical decisions.

## What is real, and what is simulated

| Feature | Implementation |
|---|---|
| Auth | Demo only — any email + password of 6+ characters, stored in `localStorage`. Nothing is sent to a server. |
| AI chat | `gemini-2.5-flash` via `@google/genai` (`src/services/gemini.ts`) |
| Voice output | Text-to-speech via `gemini-2.5-flash-preview-tts` (speech input + TTS output — not speech-to-speech) |
| Red-flag detection | Rule-based keyword matching in `src/data/medicalKnowledge.ts` |
| Symptom checker | Local heuristic analysis with educational disclaimer |
| Vitals / predictive scores | Simulated values from `src/lib/mockData.ts` — no ML model |
| MRI analysis | Simulated labels/confidence after upload; no imaging model |
| Face analysis | Real image/camera capture, then simulated analysis |
| Health plans | Static tables |

There are no Scikit-learn or other trained clinical models in this repo.

## Stack

React 18, Vite 7, TypeScript 5.8, Tailwind CSS / shadcn-ui, React Router 6,
TanStack Query, Recharts, `@google/genai`.

## Run locally

```bash
git clone https://github.com/Mehul-Vishwakarma/HealthAI-Guardian--void-hacks7.0.git
cd HealthAI-Guardian--void-hacks7.0
npm install
cp .env.example .env   # then set VITE_GEMINI_API_KEY (see below)
npm run dev
```

### API key warning

`VITE_GEMINI_API_KEY` is inlined into the client bundle — anyone can extract
and reuse it. That is acceptable only for a free-tier demo. For anything real,
put the key behind a server-side proxy and rate-limit it. Never commit `.env`.

## Scripts

| Script | Purpose |
|---|---|
| `npm run dev` | Vite dev server |
| `npm run build` | Production build to `dist/` |
| `npm run build:dev` | Development-mode build |
| `npm run preview` | Preview the production build |
| `npm run lint` | ESLint |
| `npm run typecheck` | `tsc -b --noEmit` |

## Routes

`/` · `/auth` · `/dashboard` · `/symptoms` · `/analytics` · `/plans` ·
`/chat` · `/mri` · `/face-analysis` · `/cognitive-games` · `/stress-relief`

## Author

Mehul Vishwakarma — B.Tech CSE (AI & ML), SRIT Jabalpur (2023–2027)

- GitHub: https://github.com/Mehul-Vishwakarma
- LinkedIn: https://www.linkedin.com/in/mehulvishwakarma/
- Portfolio: https://mehulvishwakarma.vercel.app/
- Email: mehulvinodv@gmail.com

## License

No `LICENSE` file is included in this repository; all rights are reserved by
the author unless otherwise stated.
