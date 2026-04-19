# Combating Misinformation Through Social Engineering

> A social engineering class presentation exploring the role of misinformation in society, the psychology behind belief formation, real-world case studies, and defense strategies — aligned with **UN Sustainable Development Goal 16** (Peace, Justice & Strong Institutions).

---

## Author

| Name | Role |
|---|---|
| Abhiraj Bhowmick | Creator & Presenter |

---

## About

This is an interactive, dark-mode web presentation covering the full stack of misinformation detection and combat — from information disorder taxonomy and cognitive psychology to real-world case studies and actionable defense tools.

The presentation is built as a **single HTML file** with vanilla JavaScript, requiring no build step, server, or dependencies to run. It uses CSS scroll-driven animations, tabbed interfaces, and a simulated fact-check engine.

---

## Content Structure

| Section | Title | Key Topics |
|---|---|---|
| **Hero** | Landing | Title, SDG 16 alignment, statistics, CTA |
| **01** | Introduction | Information disorder taxonomy (Wardle), SDG 16 goals |
| **02** | Psychology | 6 cognitive biases, social engineering tactics, MIT study |
| **03** | Case Studies | 4 tabbed cases: Rohingya, COVID-19, Elections, Ukraine + timelines + YouTube embeds |
| **04** | Defenders | Ethical hackers, OSINT investigators, platform trust & safety teams, media literacy educators |
| **05** | Tools & Simulator | 6 real tools + interactive fact-check simulator |
| **06** | Quiz | 5-question misinformation detection quiz with explanations |
| **07** | Call to Action | Steps for individuals, governments, tech companies |
| **08** | References | 9 primary sources with external links |

---

## Key Concepts Covered

- **Information Disorder Framework** — Wardle's taxonomy: misinformation, disinformation, malinformation
- **Cognitive Biases** — Confirmation bias, availability heuristic, anchor effect, Dunning-Kruger, sunk cost fallacy, in-group/out-group bias
- **Social Engineering Tactics** — Emotional triggering, authority mimicry, consensus fabrication, scarcity exploitation
- **Inoculation Theory** — Prebunking techniques (van der Linden et al., Cambridge)
- **OSINT Investigation** — Reverse image search, metadata analysis, WHOIS lookups, archive mining
- **Platform Moderation** — Trust & safety teams, content moderation pipelines, algorithmic amplification
- **Fact-Checking Workflow** — Claim isolation, source verification, reverse-image search, fact-checker databases

---

## Interactive Features

| Feature | Section | What it does |
|---|---|---|
| **Fact-Check Simulator** | 05 | Enter any claim (or pick samples) → simulated verdict with source citations |
| **Misinformation Quiz** | 06 | 5 questions from real disinfo campaigns; scored with detailed explanations |
| **Case Study Tabs** | 03 | Switch between 4 real-world cases with timelines and embedded YouTube videos |
| **Downloadable Checklist** | 05 | Generates and downloads `.txt` file with 10-step fact-checking checklist |
| **Scroll Reveal Animations** | All | Sections animate in on scroll using Intersection Observer |
| **Mobile Navigation** | All | Hamburger menu for mobile devices with slide-out drawer |

All features are implemented with vanilla JavaScript — no frameworks, no build step.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Presentation | Vanilla HTML5 + CSS3 + JavaScript (ES6+) |
| Styling | Custom CSS with CSS variables |
| Fonts | Playfair Display, DM Sans, JetBrains Mono (Google Fonts) |
| Icons | Font Awesome 6 (CDN) |
| Video | YouTube embeds (iframe API) |
| No frameworks | jQuery, React, Vue — none |

---

## Getting Started

### Prerequisites

- Any modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection (for fonts, icons, and video embeds)

### Option A — Open Directly (Recommended)

1. Download and unzip the project folder
2. Double-click `index.html` to open in your browser
3. No server, no installation, no dependencies

### Option B — Local Server (for best video embedding)

```bash

# Python 3
python -m http.server 8080

# Node.js (if you have npx)
npx serve .
```

Then open `http://localhost:8080` in your browser.

---

## Project Structure

```
Combating-Misinformation-Through-Social-Engineering/
├── index.html              # Main presentation (single file, ~3000 lines)
├── README.md               # This file
├── slide_content.md        # Full text content reference
├── presentation_spec.md    # Design system & interaction specs
└── assets/                 # (empty — all assets via CDN)
```

---

## Design System

| Element | Value |
|---|---|
| **Theme** | Dark mode editorial |
| **Background** | `#080c14` (deep navy) |
| **Accent** | `#38bdf8` (electric blue) |
| **Warning** | `#f59e0b` (amber) |
| **Danger** | `#ef4444` (red) |
| **Display Font** | Playfair Display (Google Fonts) |
| **Body Font** | DM Sans (Google Fonts) |
| **Mono Font** | JetBrains Mono (Google Fonts) |
| **Icons** | Font Awesome 6 (CDN) |

---

## Key Sources Referenced

| Source | Publication |
|---|---|
| Vosoughi, Roy & Aral | *The Spread of True and False News Online* — Science, 2018 |
| Claire Wardle / First Draft | *Information Disorder Framework* — 2017 |
| UN Fact-Finding Mission on Myanmar | *Report on Rohingya* — 2018 |
| Oxford Internet Institute | *Global Inventory of Organised Social Media Manipulation* — Annual |
| Cambridge University (van der Linden et al.) | *Inoculation Theory Research* |
| WHO | *COVID-19 Infodemic Management* |
| EU East StratCom Task Force | *EUvsDisinfo Database* |

---

## Offline Use

The presentation works offline except for:

- Google Fonts (fall back to system serifs/sans-serifs)
- Font Awesome icons (fall back to text labels)
- YouTube video embeds (show placeholder thumbnails)

To present offline, download fonts locally or use a browser extension that caches resources.

---

*Created by Abhiraj Bhowmick*