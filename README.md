# keshav-soft-ui
# Keshav Soft - Bootstrap 5 Professional UI

![Project Status](https://img.shields.io/badge/Status-Completed-success)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-purple)
![Responsive](https://img.shields.io/badge/Responsive-Yes-green)

## 📖 Project Overview
This repository contains the source code for **Keshav Soft**, a responsive corporate website built during my internship. The objective was to explore **Bootstrap 5** documentation and "remix" components into a modern, professional user interface, moving beyond simple copy-pasting.

The project simulates a real-world tech company website, featuring a cohesive design system, semantic HTML structure, and organized asset management.

---

## 🚀 Key Features
* **Responsive Design:** A fluid layout that adapts perfectly to Mobile, Tablet, and Desktop screens using the Bootstrap Grid System.
* **Custom Navbar:** Implemented a "Glassmorphism" effect with a blurred background for a modern aesthetic.
* **Interactive UI:**
    * **Hero Section:** A custom split-layout design (Text Left / Image Right) using local assets.
    * **Hover Cards:** Feature cards in the "Why Choose Us" section that lift up with shadow effects upon interaction.
* **Multi-Page Architecture:** Includes consistent Home, About, and Contact pages sharing a global navigation and footer.
* **Offline-Ready Assets:** All images are stored locally in an `assets/` folder, ensuring the site functions without external dependencies.

---

## 🛠️ Technologies Used
* **HTML5:** Utilized semantic tags (`<header>`, `<main>`, `<section>`, `<footer>`) for better accessibility and SEO.
* **CSS3:** Added custom styling for glass effects, transitions, and typography (Google Fonts: Poppins).
* **Bootstrap 5:** Leveraged the Grid System, Utilities (Spacing, Color, Typography), and Components (Navbar, Cards).
* **Git & GitHub:** Used for version control and hosting the live application via GitHub Pages.

---

## 📂 Project Structure
```text
/keshav-soft
│── index.html          # Home Page (Hero & Features)
│── about.html          # About Page (Team & Mission)
│── contact.html        # Contact Page (Form & Map)
│── README.md           # Project Documentation
│── css/
│   └── style.css       # Global Custom Styles
└── assets/
    └── img/            # Local Image Repository
        ├── home-hero.jpg
        ├── about-team.jpg
        ├── team-alex.jpg
        └── (other assets...)
