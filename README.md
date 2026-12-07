# 📸 Cameraman Pro — Wedding & Studio Management SaaS

[![Live App](https://img.shields.io/badge/Live_Demo-cameraman--pro--2aa2b.web.app-0878F9?style=for-the-badge&logo=firebase&logoColor=white)](https://cameraman-pro-2aa2b.web.app/)
[![SHARV Demo](https://img.shields.io/badge/SHARV_Demo_Page-View_Full_Info-F5C64C?style=for-the-badge)](https://sharv-systems.web.app/demos/cameraman-pro)
[![React 18](https://img.shields.io/badge/React-18.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.2-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Capacitor Android](https://img.shields.io/badge/Mobile-Capacitor_Android_APK-3DDC84?style=for-the-badge&logo=android&logoColor=black)](https://capacitorjs.com)

> **Flagship Business SaaS & Vibe Editing platform under the [SHARV SYSTEMS](https://sharv-systems.web.app) ecosystem.**
>
> End-to-end photography & wedding video mixing lab operations suite—combining public client booking storefronts, multi-event wedding package management, camera gear tracking, client photo selection, team scheduling, and Android APK distribution.

---

## ✨ Key Capabilities

### 1. 🎉 Multi-Event Wedding Package Bookings (`Bookings`, `BookingDetails`)
- Manage complete multi-day wedding packages (e.g. *Haldi*, *Mehndi*, *Wedding*, *Reception*) inside a single unified booking instead of scattered entries.
- Dedicated shoot dates, timings, coverage deliverables, and transparent quotation tracking.

### 2. 🎥 Studio Equipment & Gear Management (`EquipmentDetails`, `Inventory`)
- Track cameras, lenses, **DJI Drones**, tripods, cranes, and LED live wall setups cleanly across concurrent wedding events.

### 3. 🖼️ Client Photo Selection & Public Storefront (`PublicHome`, `PhotoSelectionPage`)
- Clean client-facing studio homepage (`PublicHome`) showcasing real work samples, services, and booking contact—kept strictly separate from staff/admin management UI.
- Dedicated client photo selection workflows (`PhotoSelectionPage`, `StudioPhotoSelection`) for album shortlisting.

### 4. 📊 Operations, Finance & AI Voice Assistant (`Dashboard`, `ModernDashboard`, `Expenses`, `Calendar`, `Team`)
- Unified Light & Dark theme system (`ThemeContext`) with persistent preferences.
- Built-in expense ledger, studio team management, calendar scheduling, and **Babu AI** voice/agent helpers (`src/lib/babuAgent.ts`, `voiceService.ts`, `predictiveEngine.ts`).

---

## 🏗️ Architecture & Tech Stack

```text
Public Client Storefront (PublicHome) ──┐
                                         ├──► React 18 + TypeScript + Vite
Protected Studio Admin (/dashboard) ────┘         │
                                                  ├──► Tailwind CSS + Three.js + GSAP
Android Mobile Wrapper (@capacitor/android) ──────┤
                                                  └──► Firebase Auth + Cloud Firestore + Hosting
```

| Category | Packages & Services |
| :--- | :--- |
| **Frontend** | `react` 18.2, `react-router-dom` 6, `typescript`, `vite` 5 |
| **Styling & Motion** | `tailwindcss` 3.4, `clsx`, `tailwind-merge`, `lucide-react`, `gsap`, `three` |
| **Backend & Security** | `firebase` 10 (`Auth`, `Firestore`, `Analytics`), `firestore.rules` |
| **Mobile (Android)** | `@capacitor/core`, `@capacitor/android`, `@capacitor-firebase/authentication` |
| **UX Utilities** | `react-hot-toast`, `date-fns` |

---

## 📁 Project Structure

```text
Cameraman Pro/
├── src/
│   ├── pages/                 # Dashboard, Bookings, EquipmentDetails, Calendar, Expenses, Team, PublicHome...
│   ├── components/            # Modular UI & mobile components
│   ├── contexts/              # ThemeContext & auth providers
│   ├── lib/                   # firebase.ts, aiService.ts, babuAgent.ts, voiceService.ts, reportService.ts
│   ├── styles/                # designSystem.ts & theme tokens
│   └── App.tsx
├── android/                   # Capacitor Android project & APK build pipeline
├── docs/                      # Design system, theme migration, and implementation guides
├── firebase.json              # Firebase Hosting + Firestore rules config
├── firestore.rules            # Firestore Security Rules
└── package.json
```

---

## 🚀 Quickstart

```bash
# 1. Clone & install dependencies
git clone https://github.com/rkv3232-cell/Cameraman-Pro.git
cd Cameraman-Pro
npm install

# 2. Configure environment variables
# Add Firebase / AI keys in .env

# 3. Start local dev server
npm run dev

# 4. Build production bundle & deploy
npm run build
npx -y firebase-tools@latest deploy --only hosting,firestore:rules
```

---

<p align="center">
  <strong>Cameraman Pro</strong> · Part of the <a href="https://sharv-systems.web.app">SHARV SYSTEMS</a> Ecosystem · <a href="https://sharv-systems.web.app/demos/cameraman-pro">View Interactive Demo Page</a>
</p>
