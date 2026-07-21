# Onboarding Checklist Dashboard

A responsive HR onboarding tracker built for **WSPPeople**, the internal HR & Intern Management system at WSP Tech. It visualizes a new hire's clearance status through an interactive checklist, progress ring, and status cards — styled to match the WSPPeople dashboard design system.

## Overview

This page tracks a candidate through six onboarding steps:

1. CV received
2. CNIC received
3. Offer letter sent
4. Account created
5. Project assigned
6. First task assigned

Each step can be toggled between **Pending** and **Cleared**, with the UI updating live across the checklist, stat cards, progress ring, and summary banner.

## Features

- **Interactive checklist** — click any step to mark it cleared or pending
- **Progress ring** — circular gauge showing overall completion percentage
- **Stat cards** — steps completed, current status, and documents on file (CV & CNIC)
- **Status banner** — summary strip that updates once onboarding is fully complete
- **Responsive layout** — adapts down to mobile screen widths
- **Single-file build** — plain HTML, CSS, and JavaScript, no build step or dependencies required

## Tech Stack

- HTML5
- CSS3 (custom properties, grid/flexbox layout)
- Vanilla JavaScript (DOM manipulation, no frameworks)
- Google Fonts (Poppins, Inter)

## Getting Started

No installation needed — it's a static, self-contained file.

1. Clone the repo:
   ```bash
   git clone https://github.com/AjwaZainab/Onboarding-Checklist.git
   ```
2. Open `onboarding-checklist.html` directly in your browser.

## Project Structure

```
Onboarding-Checklist/
└── onboarding-checklist.html   # Full page: markup, styles, and logic in one file
```

## Author

**Ajwa Zainab**
AI Product Builder Intern, WSP Tech
[GitHub](https://github.com/AjwaZainab)

## License

This project was built as part of an internship deliverable and is provided as-is for portfolio and internal use.