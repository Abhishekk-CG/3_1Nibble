# Scholarly — Scholarship Finder & Readiness Platform

A 22-page static multi-page web application built with **HTML5, CSS3, basic vanilla JavaScript (DOM manipulation), JSON datasets, and browser LocalStorage**.

## Highlights

- **22 Individual HTML Pages**, each with its own dedicated CSS file in `css/` and JS file in `js/`, plus shared design tokens in `css/common.css` and shared helpers in `js/common.js`.
- **Mint-Green Design System**: `#D7F5E4`, `#B9F2E8`, `#F7FAF7`, `#FFFFFF`, `#151A18`, `#737C77`, `#E4EBE6`, with Sora (headings), Manrope (UI labels), and Inter (body prose).
- **Dashboard with 4 Interactive Pure-SVG Charts**:
  - Scholarship Distribution (Pie Chart)
  - Application Status (Donut Chart)
  - Eligibility Overview (Bar Chart)
  - Preparation Progress (Progress Chart)
- **Transparent Eligibility Engine**: Condition-by-condition breakdown (`Meets requirement`, `Does not meet requirement`, `Needs verification`, `Missing information`) — no fake match percentages.
- **Scholarship Readiness Center**: Tracks scheme-specific documents, income certificate renewal, student bank account / DBT verification checkboxes, and identity name consistency without ever requesting Aadhaar numbers, bank numbers, passwords, or OTPs.
- **Local JSON + LocalStorage**: Initial sample scholarships live in `data/*.json` (read-only). Browser `localStorage` stores student profile edits, saved items, comparison selections, checklists, reminders, notifications, and application tracker statuses.

## Folder Structure

```text
/
├── index.html
├── pages/          (21 individual HTML pages)
├── css/            (common.css + 22 page CSS files)
├── js/             (common.js + 22 page JS files)
├── data/
│   ├── scholarships.json
│   ├── documents.json
│   └── demo-notifications.json
├── assets/
│   └── logos/scholarly-mark.svg
└── README.md
```

## Notes

- All scholarship records are clearly labelled **sample demonstration data**. Always verify current rules, deadlines, and amounts on official scholarship portals.
- The AI Scholarship Assistant (`pages/ai-assistant.html`) is a clearly labelled **Demo Interface** with no external AI API connected.
- Readiness tracking supports preparation only and does not guarantee scholarship approval or payment.
