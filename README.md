# Sport, Policy & Society in Qatar — The Corniche Walk

An interactive digital publication archive showcasing Dr. Mahfoud Amara's peer-reviewed research on sport, policy, and society in Qatar. The page uses the Doha Corniche waterfront as a navigational metaphor, placing nine key publications along the promenade with the Doha skyline as backdrop.

**Live page:** [View on GitHub Pages](#) *(update with your deployment URL)*

---

## Overview

This project is part of Dr. Amara's **Digital Research Ecosystem** — a suite of interactive, public-facing academic platforms that bridge traditional scholarship and digital knowledge dissemination.

| Platform | Focus |
|----------|-------|
| [The Peninsula Archive](https://mahfoudm33.github.io/Dr-Mahfoud-Amara-in-the-Peninsula-/) | Media presence in the Arabian Peninsula |
| [Arab World Publications](https://mahfoudm33.github.io/Dr-Mahfoud-Amara-Publications-Arab-World/) | Publications on the Arab world |
| [Sport in Islam & Muslim Communities](https://mahfoudm33.github.io/Sport-in-Islam-and-Muslim-Communities-Project/) | Religion, sport, and society |
| [The Academic Stadium (Algeria)](https://mahfoudm33.github.io/Dr-Mahfoud-Amara-Publications-Algeria/) | Sport, society & culture in Algeria |
| **The Corniche Walk (Qatar)** | **Sport, policy & society in Qatar** |
| [Personal Webpage](https://mahfoudm33.github.io/Dr-Mahfoud-Amara-webpage-/index.html) | Academic profile and contacts |

---

## Publications Included

The archive features 9 Qatar-focused publications spanning 2005–2024:

| Year | Type | Title | Outlet |
|------|------|-------|--------|
| 2005 | Article | A 'Modernization' Project from Above? Asian Games – Qatar 2006 | *Sport in Society* |
| 2010 | Article | Transnational Network Formation through Sports Related Regional Development Projects in the Arabian Peninsula | *International Journal of Sport Policy* |
| 2018 | Chapter | Physical Activity and Practice in the Arab World | *Routledge Handbook of Physical Activity Policy and Practice* |
| 2021 | Chapter | Place and Space of Global Sport in the Gulf Region | Springer, *Urban Challenges in the Globalizing Middle-East* |
| 2021 | Chapter | Sport at Home, Sport in the World: Evaluating Qatar's Sports Strategy from Above and Below | Springer |
| 2021 | Chapter | Sport and Development in Qatar | Routledge |
| 2022 | Chapter | Culture and the World Cup: The Case of Qatar | Routledge, *The Business of the FIFA World Cup* |
| 2024 | Edited Volume | The 2022 FIFA World Cup in Qatar | Routledge |
| 2024 | Chapter | Why Qatar's Hosting of the 2022 FIFA World Cup Matters | Edward Elgar |

---

## Thematic Filters

Publications are tagged and filterable by five research themes:

- **Sport Policy & Governance** — national sport strategies, institutional architecture, Qatar National Vision 2030
- **Mega-events & FIFA World Cup** — hosting politics, legacy, geopolitical significance
- **Physical Activity & Urban Space** — everyday movement, sport infrastructure, place-making
- **Identity & Nation-building** — cultural diplomacy, Arab-Islamic values, modernisation narratives
- **Media & Discourse** — framing, representation, postcolonial critique of Western media coverage

---

## Features

- **Interactive Corniche walkway** — 9 publication markers positioned along a stylised Doha waterfront promenade
- **Doha skyline silhouette** — CSS-rendered cityscape with West Bay towers, Aspire Tower, and Museum of Islamic Art references
- **Sidebar detail panel** — each marker opens a panel with authors, full summary, theoretical contribution, and DOI/publisher link
- **Thematic filtering** — toggle filters to highlight publications by research theme
- **CSV export** — download the full bibliography as a structured CSV file
- **Qatar flag** — accurate SVG rendering (maroon with white serrated band)
- **Responsive design** — adapts to desktop, tablet, and mobile viewports

---

## Accessibility

The page implements comprehensive accessibility features following WCAG 2.1 guidelines:

- **Skip link** — keyboard users can bypass the decorative scene and jump directly to the publication panel
- **Screen-reader publication list** — a visually hidden, fully navigable text list duplicates all 9 publications as accessible buttons
- **Keyboard navigation** — all markers and filters respond to Tab, Enter, and Space keys with `role="button"` and `tabindex="0"`
- **ARIA attributes** — `aria-label` on all interactive elements, `aria-pressed` on filter pills, `aria-live="polite"` on the detail panel
- **Focus indicators** — visible `:focus-visible` outlines on all interactive elements
- **Decorative content hidden** — skyline, sea, promenade, and sun elements carry `aria-hidden="true"`
- **Reduced motion** — `@media (prefers-reduced-motion: reduce)` disables all animations for users with vestibular sensitivity
- **Programmatic focus management** — focus moves to the panel body when a publication loads

---

## Technology

- **Single HTML file** — no build tools, frameworks, or dependencies required
- **Pure CSS rendering** — skyline, sea, and promenade are built entirely with CSS gradients, shapes, and layering
- **Vanilla JavaScript** — all interactivity (markers, filters, sidebar, CSV export) uses plain JS with no libraries
- **Google Fonts** — Cormorant Garamond (display), DM Sans (body), Share Tech Mono (status bar)
- **GitHub Pages compatible** — static deployment, no server-side requirements

---

## Deployment

1. Create a new GitHub repository (e.g., `Dr-Mahfoud-Amara-Publications-Qatar`)
2. Copy `qatar-corniche.html` into the repository as `index.html`
3. Enable GitHub Pages in repository Settings → Pages → Source: main branch
4. Update the ecosystem navigation links in other platforms to point to the new URL

---

## File Structure

```
/
├── index.html          # Complete interactive page (single file)
└── README.md           # This file
```

---

## Research Context

This archive represents one dimension of Dr. Amara's scholarship on Qatar, situated within a broader research programme examining sport as a site of power, identity formation, and geopolitical strategy in the MENA region. The publications collected here trace a two-decade intellectual trajectory — from the foundational analysis of the 2006 Asian Games as a state-led modernisation project, through the critical assessment of Qatar's sport development architecture, to the definitive scholarly volume on the 2022 FIFA World Cup.

The work is characterised by a commitment to decentring dominant Western epistemologies and foregrounding locally grounded, context-sensitive interpretations of sport in Arab and Muslim societies.

---

## Author

**Dr. Mahfoud Amara, PhD, FHEA**
Associate Professor in Sport Social Sciences & Management
College of Sport Sciences, Qatar University

- ORCID: [0000-0002-1418-6710](https://orcid.org/0000-0002-1418-6710)
- Faculty page: [qufaculty.qu.edu.qa/mamara](http://qufaculty.qu.edu.qa/mamara/)

---

## Licence

This project is an academic knowledge dissemination tool. Publication metadata, summaries, and theoretical contributions are authored by Dr. Mahfoud Amara. Full texts are accessible via the DOI/publisher links provided. The HTML/CSS/JS code is freely reusable for non-commercial academic purposes.
