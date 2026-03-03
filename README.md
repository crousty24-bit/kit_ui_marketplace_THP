# La Table — UI Kit

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Font Awesome](https://img.shields.io/badge/Font_Awesome-528DD7?style=for-the-badge&logo=fontawesome&logoColor=white)
![Google Fonts](https://img.shields.io/badge/Google_Fonts-4285F4?style=for-the-badge&logo=google&logoColor=white)
![No Framework](https://img.shields.io/badge/Framework-None-success?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

> A design system for a peer-to-peer cooking class marketplace — the Airbnb of home cooking.

---

## 📖 Overview

**La Table** is a complete UI kit built for a marketplace connecting amateur and professional chefs with people who want to learn how to cook. The visual identity draws inspiration from French gastronomy magazines: warm, elegant, and appetizing.

This project was built entirely in **vanilla HTML/CSS**, with no external framework (no Bootstrap, no Tailwind), as part of a design system and atomic design learning exercise.

---

## 🎨 Art Direction

| Element | Choice |
|---|---|
| **Mood** | French gastronomy magazine |
| **Heading font** | Playfair Display (elegant serif) |
| **Body font** | DM Sans (humanist sans-serif) |
| **Primary color** | Terracotta `#C75B3A` |
| **Secondary color** | Forest green `#2D5016` |
| **Background** | Warm ivory `#F7F3EE` |

---

## 🗂️ Project Structure
```
la-table-ui-kit/
├── index.html        # Full UI kit (single file)
└── README.md
```

---

## ⚛️ Kit Contents

The kit follows **Atomic Design** principles and covers 7 categories of atoms and molecules:

### 1. 🎨 Colors
- 2 brand colors (primary, secondary)
- 3 gray shades (dark, medium, light)
- 4 state colors (warning, danger, success, info)
- Utility classes `.primary`, `.text-primary`, etc.

### 2. 🔤 Typography
- Full heading scale `<h1>` to `<h6>`
- Paragraph, `.lead`, `<blockquote>`
- Ordered and unordered lists

### 3. 🔘 Buttons
- 6 color variants (primary, secondary, warning, danger, success, info)
- 3 styles (filled, outline)
- 3 sizes (sm, normal, lg)

### 4. 🖼️ Iconography
- **Font Awesome 6** icon library
- 24 themed icons across 2 categories: cooking & interface

### 5. 📝 Forms
- Text, email, password, search inputs
- Select & options
- Textarea
- Radio buttons & checkboxes
- Validation states (valid / invalid)

### 6. 📋 Lists
- List-group with icons and badges
- 5 badge styles
- 4 alert types (success, warning, danger, info)

### 7. 🃏 Cards
- Card with photo + title + paragraph + button
- Card without photo
- Card with text overlay on image
- Horizontal card with avatar
- Full-image card with overlay

---

## 🚀 Getting Started

No installation required. Simply open the file in a browser:
```bash
# Clone the repo
git clone https://github.com/your-username/la-table-ui-kit.git

# Open in browser
open index.html
```

Or directly with VS Code:
```bash
# Using the Live Server extension
code . && live-server
```

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| **HTML5** | Semantic structure |
| **CSS3** | Styles, animations, CSS variables |
| **CSS Custom Properties** | Design token system |
| **Google Fonts** | Playfair Display + DM Sans |
| **Font Awesome 6** | Iconography |

> ⚠️ No CSS framework (Bootstrap, Tailwind, etc.) was used.

---

## 💡 Notable Technical Choices

**CSS Custom Properties** — All design values (colors, typography, spacing, shadows, border radii) are defined as CSS variables in `:root`, enabling full theme customization from a single place.

**Consistent box model** — A global `box-sizing: border-box` reset is applied for predictable layout behavior across all browsers.

**Responsive by default** — Grids use `auto-fill` with `minmax()` to adapt natively to small screens, without unnecessary media queries.

---

## 📐 CSS Conventions

Utility classes follow the same convention as Bootstrap:
```css
.primary        /* background-color */
.text-primary   /* color */
.btn            /* base button */
.btn-primary    /* primary color button */
.btn-outline-*  /* outline variant */
.btn-sm / .btn-lg  /* sizes */
```

---

## 🔮 Possible Improvements

- [ ] Split into `styles.css` for multi-page projects
- [ ] Add molecules (navbar, footer, hero section)
- [ ] Add organisms (listing page, course detail, chef profile)
- [ ] Dark mode support via `prefers-color-scheme: dark`
- [ ] JS transitions and micro-interactions

---

## 👤 Author

Built as part of a design system exercise — **The Hacking Project**.
