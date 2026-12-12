# Orka-3 Website

A responsive, multi-section website created for **Orka 3**, a local family owned fish and seafood shop in Kursumlija, Serbia, offering quality frozen and freshly fried fish prepared to order. 

* **Live Website**:** https//dijanavicentijevic.github.io/orka-3/ **
* **Project Presentation:** [View Presentation](presentation/presentation.html) *(source:`presentation/presentation.qmd`)**

---

## Project Overview

### Website Sections & Features
* **Navigation & Hero Banner:** Navigation bar with smooth anchor links and a full-viewport hero introduction.
* **About Us:** Highlights the shop's core strengths. Carefully selected frozen seafood, daily freshness, and convenient frying service.
* **Our Offer & Frying Service:** Custom notebook inspired two-column menu displaying frozen fish prices alongside an on-demand frying service box.
* **Photo Gallery:** Interactive JavaScript image carousel showcasing the shop and freshly fried specialties, responsive across desktop (3 slides), tablet (2 slides), and mobile (1 slide).
* **Customer Reviews & Interactive Rating:** Customer testimonials and a functional review submission form and an interactive 5-fish rating selector.
* **Visit & Contact:** Embedded Google Map, physical address (*Vuka Karadžića 38, Kuršumlija, Serbia*), clickable phone numbers (`tel:` links) for advance orders, and weekly working hours.

---

## Technologies Used
* **HTML5:** Semantic structure (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and accessible form elements.
* **CSS3:** Responsive layout built with Flexbox, CSS Grid, `@media` queries, transitions, and Google Fonts (*Playfair Display* and *Montserrat*).
* **JavaScript (Vanilla JS):** Interactive gallery carousel controls, dynamic fish-icon rating state, and client-side form feedback.
* **External Services:** Google Maps Embed API and Google Fonts.
* **Hosting:** GitHub Pages.

---

## Repository Structure

```text
├── index.html                    # Main HTML page including JavaScript for gallery carousel & fish rating
├── styles.css                    # Main stylesheet with responsive media queries
├── presentation/                 # Separate folder for Reveal.js presentation
│   ├── presentation.qmd          # Quarto source file
│   └── presentation.html         # Rendered Reveal.js HTML presentation
├── LICENSE                       # MIT License
└── README.md                     # Project documentation
```

---

## AI Usage Disclosure

During the development of this project, **Gemini (Google AI)** was used selectively as a learning and troubleshooting aid, not to generate the website, which was written and designed by me. Specifically, I consulted AI on a few occasions to:
* Learn how to implement specific custom visual details, such as embedding custom fish SVG icons into the gallery carousel buttons.
* Occasionally debug minor CSS layout and mobile responsiveness issues.
