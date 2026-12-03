# Wanderly Travels – Travel Agency Website

A responsive, single-page travel agency website built with **only HTML5 and CSS3** (no JavaScript).
It is a web development capstone project for the theme **Travel**.

## Theme
Wanderly Travels is a fictional travel agency that sells tour packages across India and Asia.
Visitors can browse packages, read a sample itinerary, check reviews, and send an inquiry.

## Project Structure
```
wanderly-travel/
├── index.html      # all page content (semantic HTML5)
├── style.css       # all styling (Flexbox, Grid, variables, media queries)
├── images/         # lightweight SVG illustrations + logo
└── README.md
```

## Features
- **Semantic HTML:** `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `blockquote`, `fieldset`
- **Skip to main content** link and `aria-label`s for accessibility
- **Hero banner** with title, tagline, call-to-action buttons and a slide-up keyframe animation
- **Navigation** with a dropdown menu and a CSS-only hamburger menu on mobile
- **Why choose us** feature cards
- **Tour packages** in a CSS Grid with a **sidebar filter** (visual only)
- **Itinerary tabs** (Day 1 – Day 4) built with radio buttons + CSS
- **Customer reviews** cards
- **FAQ accordion** using `<details>` and `<summary>`
- **Inquiry form** with labels, placeholders, `required`, email/phone/date/number fields
- **Footer** with contact links and SVG social icons
- Hover effects, gradients, shadows and `transition: all 0.25s ease`
- CSS variables in `:root` for colours, fonts and spacing; relative units (`rem`, `%`)
- Respects `prefers-reduced-motion`

## Responsive Breakpoints
| Screen | Width | What changes |
|---|---|---|
| Large desktop | ≥ 1400px | Bigger root font and wider container |
| Desktop | ≥ 1024px | Full layout (sidebar + 3-column cards) |
| Laptop / small tablet | ≤ 1024px | 2-column features and footer |
| Tablet | ≤ 768px | Single-column grids, hamburger menu, stacked header |
| Mobile | ≤ 600px | Single-column form and footer, full-width buttons |
| Small phone | ≤ 480px | Smaller headings and spacing |
| Tiny phone | ≤ 360px | Smaller root font size |

## How to Run
1. Download or copy the `wanderly-travel` folder.
2. Double-click `index.html` to open it in any browser (Chrome, Edge, Firefox).
3. Optional: host it free on **GitHub Pages** (Settings → Pages → choose the `main` branch).

> Google Fonts need an internet connection. Without it, the site falls back to Georgia / Arial.

## Notes
- The form and filters are visual only (no backend/JavaScript), as allowed by the assignment.
- Images are small SVG files, so the site loads fast and stays sharp on every screen.

## Author
Your Name – Roll No. – Your College
