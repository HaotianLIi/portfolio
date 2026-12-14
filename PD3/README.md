# Haotian Li – Portfolio, Project Deliverable 3

CST3106 Internet Architecture and Web Development
Author: Haotian Li (040961243)

My portfolio from Deliverable 2, updated with the Hospital Triage app from Assignment 3. Open `index.html` in a browser to view it.

## Pages

| File | What it is |
|---|---|
| `index.html` | Home. Hospital Triage is now the first project. |
| `projects.html` | All projects, with Hospital Triage added. |
| `triage.html` | New. How the triage app works: how it is used, my part in the team, the three layers, the API, the database, key technologies, challenges. |
| `yatzy.html` | The Yatzy game, from Deliverable 2. |
| `skills.html` | Updated with databases, React, TypeScript, architecture and delivery (lectures 10 to 13). |
| `styles.css` | One stylesheet for all pages. |

The triage app's code is in the team's [emergency-waitlist repository](https://github.com/HaotianLIi/emergency-waitlist). The Yatzy code is in my [yatzy repository](https://github.com/HaotianLIi/yatzy).

## Design System

Same as Deliverable 1. My English name is Franky, after Franky from One Piece, and the portfolio is built around that name: a dark hero with "FRANKY" in big letters, then lighter sections for the rest.

### Color Palette

- Midnight: `#0E1325` (hero, contact and footer background, main text)
- Cobalt: `#3346F5` (diagonal shapes, Experience section, buttons, links)
- Cyan: `#7FDCE6` (outlines and highlights on dark backgrounds only)
- Haze: `#A9B0C7` (secondary text on dark)
- Slate: `#5B6275` (secondary text on light)
- Paper: `#F4F5F7` (Projects background)
- White: `#FFFFFF` (About background)
- Line: `#D9DCE4` (borders)

I checked the text colours with the WebAIM contrast checker. They all pass AA.

### Typography

- Headings: "Big Shoulders Display", Impact, sans-serif
- Body text: "Manrope", "Segoe UI", Arial, sans-serif
- Notes: "Caveat", cursive (only for the two handwritten notes)
- Code: system monospace

### Components

From Deliverable 1: header, nav, hero, page hero, about, project row, experience, buttons, stack chips, contact, footer.

From Deliverable 2: skip link, doc section, screenshots, flow, tech grid, steps, data table, code block.

## What changed in Deliverable 3

The Triage page is built only from the components above. No colour, font or component was changed. Two small rules were added to `styles.css`:

| Added | What it does |
|---|---|
| `.table-wrap + p` | Space between a table and the paragraph under it |
| `.nowrap` | Keeps a short label such as `ERW-239` on one line in a table |

The nav is now Home, About, Work, Yatzy, Triage, Skills, Contact.

## Mock-ups

Triage page (desktop)

![Triage page on desktop](mockups/triage-desktop.png)

Triage page (phone)

<img src="mockups/triage-mobile.png" alt="Triage page on a phone" width="300">

Skills page

![Skills page on desktop](mockups/skills-desktop.png)

## Credits

- Hospital Triage app: team project with Manzar Shahaan and Jamal Stlewis
- Franky image: One Piece © Eiichiro Oda / Shueisha, Toei Animation
- Fonts: [Google Fonts](https://fonts.google.com/)
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
