# Burger Club — Restaurant Website

A responsive, single-page restaurant landing website for **Burger Club**, built with pure HTML5, CSS3, and vanilla JavaScript. The site features a dark green and warm cream aesthetic, an interactive menu with per-item quantity controls, an About Us section highlighting core culinary standards, and a Contact Us form.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Website Sections & Navigation](#website-sections--navigation)
- [Screenshots](#screenshots)
- [Installation & Setup Instructions](#installation--setup-instructions)
- [How to Run the Project](#how-to-run-the-project)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Project Overview

**Burger Club** (`resturant-Website`) is a static front-end web project located inside the `Project2/` directory. It is designed as a single-page restaurant showcase featuring four main sections connected through anchor-based navigation (`#sec2`, `#sec3`, `#sec4`):

1. **Hero / Home** — Brand introduction, call-to-action, featured imagery, and icon thumbnails.
2. **Menu** — A 3-column product grid of 6 menu items with live JavaScript quantity counters.
3. **About Us** — Brand story paired with 4 key quality highlights.
4. **Contact Us** — An inquiry form for customer messages.

The project requires **no build tools, package managers, or backend servers** and runs directly in any modern web browser.

---

## Key Features

- **Single-Page Anchor Navigation**: Top navigation bar with brand title (`BURGER`), anchor links (`Home`, `Menu`, `About`, `Contact Us`), and a `Log In` button.
- **Interactive Menu Quantity Counters**: Each menu card includes `+` and `-` buttons powered by vanilla JavaScript (`Project2/index.html`) to increment or decrement the item quantity (enforcing a minimum quantity of `1`).
- **Cohesive Visual Theme**:
  - Primary background: Deep forest green (`#12372a`)
  - Primary text & borders: Soft cream (`#f9f7b6e2`)
  - Accent & pricing highlights: Warm yellow (`#fcff66d4`)
  - Contact card surface: Translucent dark charcoal (`#2a2a2a9e`)
- **Smooth Hover Micro-Interactions**: Card lift effects (`translateY(-10px)`), highlight shifts (`translateX(-10px)`), and inverted button fills with `0.3s` transitions.
- **Responsive Layout**: Includes a `@media (max-width: 950px)` breakpoint that adapts the hero layout, collapses the 3-column menu grid into a single column, and stacks the About Us and Contact sections for smaller screens.

---

## Technologies Used

| Technology | Purpose |
| --- | --- |
| **HTML5** | Semantic page structure (`<section>`, `<form>`, navigation) and inline script |
| **CSS3** | Flexbox, CSS Grid, custom color palette, hover transitions, and `@media (max-width: 950px)` responsiveness |
| **JavaScript (ES6)** | DOM manipulation (`querySelectorAll`, click handlers) for per-card quantity counters |

> **Note:** `Project2/index.css` specifies `"sansita swashed"` for headings and brand typography, falling back to `sans-serif` if the font is not installed locally. No external CDNs, frameworks, or third-party libraries are used.

---

## Project Structure

```text
resturant-Website/
├── .gitattributes          # Git text/LF normalization configuration
├── README.md               # Project documentation
└── Project2/               # Website source files and media assets
    ├── index.html          # Main single-page HTML structure and inline counter script
    ├── index.css           # Stylesheet (layout, colors, typography, responsive rules)
    ├── bg.png              # Hero section main burger image
    ├── icon1.png           # Hero bottom thumbnail 1
    ├── icon2.png           # Hero bottom thumbnail 2
    ├── icon3.png           # Hero bottom thumbnail 3
    ├── icon4.png           # Hero bottom thumbnail 4
    ├── c1.jpeg             # Menu item image: Beef Burger
    ├── c2.jpeg             # Menu item image: Chicken Burger
    ├── c3.avif             # Menu item image: Combo
    ├── c4.jpeg             # Menu item image: Fried Chicken
    ├── c5.webp             # Menu item image: Salade
    └── c6.jpeg             # Menu item image: Fries
```

---

## Website Sections & Navigation

The website is structured as a single HTML document (`Project2/index.html`) divided into four `<section>` blocks:

| Section | ID / Class | Navigation Link | Description |
| --- | --- | --- | --- |
| **Hero / Home** | `.section1` | `Home` (`#`) | Displays the `BURGER` navbar, `welcome` / `Burger Club` headline, tagline, `Go To Menu` CTA, `bg.png` hero image, and 4 thumbnail icons (`icon1.png`–`icon4.png`). |
| **Menu** | `#sec2` / `.section2` | `Menu` (`#sec2`) | Displays 6 menu cards in a responsive grid (`3` columns on desktop, `1` column on mobile `<= 950px`), each with an image, title, price, `-`/`+` quantity counter, and `Buy` link. |
| **About Us** | `#sec3` / `.section3` | `About` (`#sec3`) | Two-column layout featuring the `About us` heading, tagline (*"Not the only ones, but definitely the best."*), description, `LEARN MORE` button, and 4 numbered quality cards. |
| **Contact Us** | `#sec4` / `.section4` | `Contact Us` (`#sec4`) | Centered contact card (`Get in touch with us`) with `Name`, `Email`, and `Message` inputs and a `SUBMIT` button. |

### Menu Items Included

| Item | Price | Image Asset |
| --- | --- | --- |
| Beef Burger | `50$` | `Project2/c1.jpeg` |
| Chicken Burger | `50$` | `Project2/c2.jpeg` |
| Combo | `70$` | `Project2/c3.avif` |
| Fried Chicken | `60$` | `Project2/c4.jpeg` |
| Salade | `20$` | `Project2/c5.webp` |
| Fries | `10$` | `Project2/c6.jpeg` |

---

## Screenshots

> Add screenshots of the live site here once captured.

| Desktop View (Hero & Menu) | Mobile Responsive View |
| --- | --- |
| `![Hero Section Placeholder](screenshots/hero.png)` | `![Mobile View Placeholder](screenshots/mobile.png)` |

| About Us Section | Contact Us Section |
| --- | --- |
| `![About Section Placeholder](screenshots/about.png)` | `![Contact Section Placeholder](screenshots/contact.png)` |

---

## Installation & Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/khaledelsaeed24-bit/resturant-Website.git
   ```
2. **Navigate into the project directory:**
   ```bash
   cd resturant-Website
   ```

No dependency installation (`npm install`, etc.) is required.

---

## How to Run the Project

### Option 1: Open Directly in a Browser
Open `Project2/index.html` directly in your web browser (double-click the file or drag it into Chrome, Edge, or Firefox).

### Option 2: Run with a Local Development Server (Recommended)
Using a local server avoids potential browser restrictions on relative assets:

- **VS Code Live Server**: Right-click `Project2/index.html` and select **Open with Live Server**.
- **Python 3**:
  ```bash
  cd Project2
  python -m http.server 8000
  ```
  Then visit `http://localhost:8000` in your browser.

---

## Future Improvements

Based on the current implementation, potential next steps include:

- **Google Fonts Import**: Link `"Sansita Swashed"` via Google Fonts in `Project2/index.html` so the intended display font renders consistently across all devices.
- **Shopping Cart & Checkout**: Connect the `Buy` buttons and quantity counters to a cart drawer or order summary calculating total prices.
- **Mobile Navigation Menu**: Add a hamburger menu toggle for screens `<= 950px` where `.list` is currently hidden.
- **Form Submission & Validation**: Wire the Contact Us form (`type="button"` -> `type="submit"`) to client-side validation and a backend or form service.
- **Link & Page Completion**: Connect `Go To Menu` (`href="#sec2"`), `Log In`, and `LEARN MORE` buttons to their target sections or dedicated pages, and replace the placeholder Lorem ipsum text in `About us` with final brand copy.
- **SEO & Accessibility**: Update `<title>Document</title>` to `Burger Club` and add descriptive `alt` attributes to all images.

---

## Author

- **Khaled Elsaeed** — [@khaledelsaeed24-bit](https://github.com/khaledelsaeed24-bit)
