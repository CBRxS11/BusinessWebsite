# Perk Up Cafe Website

A responsive, multi-page website for **Perk Up Cafe**, a coffee shop at Robinsons Place Jaro, Iloilo City. Built from scratch with HTML5, CSS3, and Vanilla JavaScript as the final project for **CCS 222: Web Design and Development**.

> **Demo notice:** This is a student project. The contact form checks the visitor's input but is not connected to any backend. Nothing is sent or stored, and the site is not officially operated by the cafe. The review cards on the Home page contain sample placeholder text for demonstration purposes only.

**Live website:** https://perkup-cafe-eight.vercel.app/
**Repository:** https://github.com/CBRxS11/BusinessWebsite.git

## Business profile

- **Business:** Perk Up Cafe (coffee shop)
- **Location:** 2nd Floor Robinsons Place Jaro, Iloilo City, Philippines, 5000
- **Hours:** Monday to Sunday, 10:00 AM to 9:00 PM
- **Services:** Dine-in, in-store pickup
- **Online presence before this project:** https://www.facebook.com/profile.php?id=61558440020458
- **Target audience:** University students and remote workers, mall shoppers and families, local coffee lovers, and on-the-go commuters in Jaro, Iloilo City.
- **Website objectives:** Provide accessible location, hours, and contact information; showcase products and menu offerings with clear pricing; introduce the business's story, mission, vision, and values; and improve customer accessibility across desktop and mobile devices.

## Pages

| Page | Purpose |
| --- | --- |
| `index.html` | Home: purpose headline, call-to-action buttons (`View Our Menu`, `Visit Us`), location with Google Maps link, hours, services, Must Try! drinks, and demo community review cards |
| `products.html` | Featured specialties, full price menu with category filter (`All`, `Coffee`, `Non-Coffee`, `Smoothies`, `Juice`), printed menu image, and link to the contact page |
| `gallery.html` | 8-photo responsive gallery of the cafe, barista craft, and drinks |
| `about.html` | Our Story, plus interactive Mission, Vision, and Values cards |
| `contact.html` | Contact form (demo only), address with Google Maps link, hours, services, and Facebook link |

## JavaScript features

| Feature | File | What it does |
| --- | --- | --- |
| Mobile menu | `script.js` | The hamburger button opens and closes a sliding sidebar (`#sidebar`). It closes on an outside click, a link click, the `Escape` key, or when resizing above `700px`, and updates `aria-expanded` for screen readers. |
| Light / dark mode | `script.js` | Toggles `data-theme` (`light` / `dark`), updates `aria-pressed`, and remembers the choice in `localStorage` (key `perkup-theme`). |
| Menu filter | `products.js` | Filter buttons (`All`, `Coffee`, `Non-Coffee`, `Smoothies`, `Juice`) show or hide menu categories, hide empty columns, center a single visible column, and mark the active button with `aria-pressed`. |
| Form validation | `contact.js` | Validates full name, email, phone (optional, format `09XXXXXXXXX`), age (optional, `1` to `120`), subject, and message on `blur`, `input`, and `submit`. Displays inline errors, focuses the first invalid field, supports form reset, and shows a demo-only confirmation banner (`#form-success`) when valid. |
| Card reveal (bonus) | `about.js` | Mission, Vision, and Values cards (`.mvv-card`) toggle `.is-hovered` on hover to reveal their text. |

## Design

- **Colors (light):** page `#fffbed`, text and buttons `#174f45`, accent `#d2b386`, sidebar `#c4b398`, panels `#edd9ad`
- **Colors (dark):** page `#171d19`, text `#e5eee8`, accent `#293b32`, sidebar `#222e27`, panels `#26362d`
- **Typography:** `Arial, sans-serif`
- **Responsive breakpoints:** `900px`, `700px`, `600px`, `400px`, and `360px`
- **Accessibility:** one `<h1>` per page, alt text on images, labelled form fields, visible keyboard focus, `aria-expanded` / `aria-pressed` / `aria-invalid` states, and reduced-motion support

## Technologies

HTML5, CSS3, Vanilla JavaScript, deployed on Vercel. No frameworks, CSS frameworks, or JavaScript libraries are used.

## Project structure

```text
BusinessWebsite/
├── index.html
├── products.html
├── gallery.html
├── about.html
├── contact.html
├── script.js        (menu + theme, loaded on every page)
├── products.js      (menu filter)
├── about.js         (card reveal)
├── contact.js       (form validation)
├── styles/
│   ├── style.css    (shared header, sidebar, footer, theme, buttons)
│   ├── style-home.css
│   ├── style-products.css
│   ├── style-gallery.css
│   ├── style-about.css
│   └── style-contact.css
└── assets/
    ├── Featured/    (Must-Try drink photos)
    └── (other .jpg / .JPG cafe and drink images)
```

## Testing

- Verified across desktop and mobile viewports using browser developer tools at `1280px`, `900px`, `700px`, `600px`, `400px`, and `360px`.
- Tested keyboard navigation (`Tab`, `Escape` on sidebar) and ARIA states (`aria-expanded`, `aria-pressed`, `aria-invalid`).
- Tested contact form validation with empty, invalid, and valid inputs, as well as the Reset button.
- Verified all pages, navigation links, images, and interactive features on the live Vercel deployment (`https://perkup-cafe-eight.vercel.app/`).

## Credits and acknowledgments

- **Photos and logo:** Perk Up Cafe Robinsons Place Jaro Facebook Page. The cafe owner and the people in the group photo gave permission to use them.
- **Menu and business information:** Copied from the cafe's printed menu / confirmed with the owner.
- **Icons:** Perk Up Cafe Robinsons Place Jaro Facebook Page.
- **Fonts:** Arial (system font), no external fonts.
- **AI assistance:** AI tools (Claude by Anthropic and Gemini by Google) were used for planning, code review, explanations, debugging assistance, and presentation/script alignment. The team reviewed all code and can explain its implementation.

## Running locally

Open `index.html` in a browser. No build step is needed.
