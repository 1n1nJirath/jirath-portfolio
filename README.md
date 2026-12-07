# Jirath Kanaraksanti — SA / BA / PM & AI Workflow Solutions Portfolio

Personal portfolio website built with **React (Vite) + Tailwind CSS + Lucide Icons**, featuring **EN / TH bilingual switching**, interactive **System Architecture Diagrams**, **Data Contracts**, **Risk Matrices**, a live playable game demo integration on **itch.io**, a standalone **2-Page A4 Executive Resume (`/resume.html`)**, and an ATS-friendly printable **1-Page CV Modal**.

## Features
- **Bilingual Support (`EN | TH`):** Instant switching between English and professional Thai tailored for Thai HR & Tech Hiring Managers.
- **Interactive System Architecture Diagrams (4 Projects):**
  1. **HornBill ERP System:** 7-Step Interactive State Machine, Gemini OCR Pipeline, and Error Handling & Rate-Limit Auto-Discovery Loop.
  2. **Monito AnurakSciCU:** Online Mode (Streamlit ↔ PBKDF2 Auth ↔ Google Sheets CMS), Hamiltonian Cycle Closed-Loop Solver, and Zero-Internet `openpyxl` Forest Fallback.
  3. **Mystery of the Forest: Hidden Village:** Game Loop, Async Scene Loader, Branching Narrative Contradiction Validator, live playable demo on [itch.io](https://1n1ndaggfoo.itch.io/mystery-of-the-forest-hidden-village), and source repository on [GitHub](https://github.com/1n1nJirath/Mystery-of-the-Forest-Hidden-Village).
  4. **The Krampus Eve:** Host-Authoritative Realtime Multi-Screen Sync, 90%+ Supabase Realtime Egress Optimization, and 53/53 passing Vitest unit tests ([Live App](https://krampus-eve-party.vercel.app)).
- **Print-Ready Resumes:**
  - **2-Page A4 Executive Resume:** Accessible at `/resume.html` (`Ctrl+P` → `Jirath_Kanaraksanti_Resume.pdf`).
  - **1-Page Bilingual CV Modal:** Accessible from the navbar (`EN` / `TH`).
- **Security Hardening:** Configured HTTP Security Headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, `HSTS`) in `vercel.json` and scraper-safe contact handling.

---

## Local Development & Verification

```powershell
cd <PORTFOLIO_DIR>
npm install
npm run dev
```

Verify production build:
```powershell
npm run build
npm run preview
```

---

## Publish to GitHub & Deploy on Vercel

```powershell
cd <PORTFOLIO_DIR>
git init
git branch -M main
git add .
git commit -m "feat: update portfolio"
git remote add origin https://github.com/1n1nJirath/jirath-portfolio.git
git push -u origin main
```

Deploy via Vercel CLI (or import `1n1nJirath/jirath-portfolio` in the Vercel Dashboard):
```powershell
npm install -g vercel
vercel login
vercel --prod
```
