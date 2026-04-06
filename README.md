# 🎓 Amity University — Timetable Management System

Professional timetable generator for the Department of Computer Science & Engineering.

---

## ✨ Features

- **Multi-section support** — Generate separate timetables for Sections A, B, C (or more)
- **Multiple faculty per subject** — Assign one or more teachers to any subject
- **Joint classes** — Pin two sections to the same time slot automatically
- **Auto-Library** — All free slots are automatically filled with Library (Self Study)
- **One subject per day** — Scheduler ensures no subject repeats on the same day
- **Clash prevention** — Faculty, room, and section clash detection built-in
- **Print-ready** — Print all section timetables in one click

---

## 📁 Project Structure

```
amity-timetable/
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── vercel.json
├── public/
│   └── favicon.svg
└── src/
    ├── main.jsx                          # Entry point
    ├── App.jsx                           # Root component & wizard state
    ├── index.css                         # Tailwind + global styles
    ...
```

---

## 🚀 Setup & Run

### Prerequisites
- Node.js 18+ installed

### Steps

```bash
# 1. Install dependencies
npm install

# 2. Start development server
npm run dev
```

App will open at **http://localhost:5173**

### Build for production

```bash
npm run build
# Output in /dist folder
```

---

## 🗺️ How to Use

| Step | What to do |
|------|-----------|
| **Step 1** | Set working days (Mon–Fri) and configure daily time slots |
| **Step 2** | Add rooms, subjects, faculty members, and class sections |
| **Step 3** | Map faculty to subjects — assign multiple faculty, set joint classes |
| **Step 4** | Set constraints and click **Generate All Timetables** |

After generation, switch between **Section tabs** to view each section's timetable.

---

## 📖 Scheduler Rules

1. No faculty double-booked across sections in the same slot
2. No room assigned to two classes simultaneously  
3. Same subject appears at most **once per day** per section
4. Joint classes share the **same day + time slot** across sections
5. All remaining free slots are auto-filled with **Library (Self Study)**

---

## 🎨 Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | React 18 |
| Build tool | Vite 5 |
| Styling | Tailwind CSS 3 |
| Language | JavaScript (ES Modules) |
| Icons | Inline SVG (no dependency) |

---

*© Amity University — Timetable Management System · Even Semester 2024–25*
