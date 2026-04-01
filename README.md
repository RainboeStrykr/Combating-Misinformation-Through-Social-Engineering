# Combating Misinformation — SDG 16
### Social Engineering Class Presentation Website

A modern, dark-mode, interactive single-page website covering the role of social engineering in combating misinformation, aligned with **UN Sustainable Development Goal 16** (Peace, Justice & Strong Institutions).

---

## 🚀 Setup Instructions

### Option A — Open Directly (Recommended)
1. Download and unzip the project folder
2. Double-click `index.html` to open in any modern browser
3. No server, no dependencies, no installation required

### Option B — Local Server (for best video embedding)
```bash
# Python 3
python -m http.server 8080

# Node.js (if you have npx)
npx serve .
```
Then open `http://localhost:8080` in your browser.

---

## 📋 Website Structure

| Section | Content |
|---------|---------|
| **Hero / Landing** | Title, statistics, call-to-action |
| **01 — Introduction** | Information disorder taxonomy, SDG 16 goals, Wardle Framework |
| **02 — Psychology** | 6 cognitive biases, social engineering tactics, MIT study |
| **03 — Case Studies** | 4 tabbed cases: Rohingya, COVID-19, Elections, Ukraine + timelines + YouTube embeds |
| **04 — Defenders** | Ethical hackers, OSINT, platform teams, media literacy educators |
| **05 — Tools & Simulator** | 6 real tools + interactive fact-check simulator |
| **06 — Quiz** | 5-question misinformation detection quiz with explanations |
| **07 — Call to Action** | Steps for individuals, governments, and tech companies |
| **08 — References** | 9 primary sources with external links |

---

## ✨ Interactive Features

- **Fact-Check Simulator** — Enter any claim (or pick from samples) to receive a simulated verdict with real source citations
- **Misinformation Quiz** — 5 questions drawn from real disinfo campaigns; scored with detailed explanations
- **Case Study Tabs** — Switch between 4 real-world cases with timelines and embedded YouTube videos
- **Downloadable Checklist** — Generates and downloads a `.txt` file with the 10-step fact-checking checklist
- **Scroll Reveal Animations** — Sections animate in as you scroll
- **Mobile-Responsive Navigation** — Hamburger menu for mobile devices

---

## 🎨 Design System

| Element | Value |
|---------|-------|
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

## 🌐 External Dependencies (CDN — requires internet)

| Dependency | Purpose |
|-----------|---------|
| Google Fonts | Playfair Display, DM Sans, JetBrains Mono |
| Font Awesome 6 | Icons throughout the site |
| YouTube | Case study video clips |

> **Offline use:** The website works offline except for fonts, icons, and embedded videos. Consider downloading fonts locally if presenting without internet.

---

## 📚 Key Sources Referenced

- Vosoughi, Roy & Aral — *The Spread of True and False News Online* — Science, 2018
- Claire Wardle / First Draft — *Information Disorder Framework* — 2017
- UN Fact-Finding Mission on Myanmar — *Report on Rohingya* — 2018
- Oxford Internet Institute — *Global Inventory of Organised Social Media Manipulation* — Annual
- Cambridge University — *Inoculation Theory Research* (van der Linden et al.)
- WHO — *COVID-19 Infodemic Management*
- EU East StratCom Task Force — *EUvsDisinfo Database*

---

## 🛠 Browser Compatibility

Tested on: Chrome 120+, Firefox 121+, Safari 17+, Edge 120+

---

*Created for Social Engineering Class — SDG 16 Presentation*