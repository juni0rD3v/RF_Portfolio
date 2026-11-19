# BSCS Student Portfolio (static website)

A responsive, accessible personal portfolio for a 4th-year Computer Science student.
Built with **HTML5, CSS3, Bootstrap 5, Bootstrap Icons and vanilla JavaScript**. No backend, no database, no build step.

```
portfolio/
├── index.html                 ← all content (text, projects, links)
├── README.md
└── assets/
    ├── css/style.css          ← design (colors, fonts, layout)
    ├── js/script.js           ← interactions and animations
    ├── images/                ← profile, about, project and capstone images
    └── documents/resume.pdf   ← your downloadable resume
```

---

## 1. Run it locally

**Easiest:** double-click `index.html` to open it in your browser.

**Recommended (behaves exactly like a real website):**

- **VS Code:** install the *Live Server* extension → right-click `index.html` → **Open with Live Server**.
- **Python:** open a terminal in the `portfolio` folder and run `python -m http.server 8000`, then visit <http://localhost:8000>.

> An internet connection is needed for Bootstrap, Bootstrap Icons and Google Fonts (loaded from CDNs).

---

## 2. Customize your information

Open `index.html` in any code editor. Every place you should change is marked with an `<!-- EDIT -->` comment.
Use **Find & Replace** (Ctrl/Cmd + H) for the quick wins:

| Replace | With |
|---|---|
| `Juan Dela Cruz` | Your full name |
| `JD` | Your initials (navbar logo, preloader, favicon) |
| `juan.delacruz@email.com` | Your email (also in the contact form's `data-email`) |
| `+63 917 123 4567` / `+639171234567` | Your phone (display / `tel:` link) |
| `https://github.com/` | Your GitHub profile or repository URLs |
| `https://www.linkedin.com/`, `https://www.facebook.com/` … | Your social profile URLs |
| `Metro Manila State University` | Your university |

**Typing animation titles:** edit the `data-words` list on the element with `id="typed"`. Keep the format:
`data-words='["Title One", "Title Two", "Title Three"]'`

### Skills
Each skill looks like this. Change the name, and set `data-level` from **0 to 100**:

```html
<div class="skill" data-level="85"><div class="skill-head"><span class="skill-name">Java</span><span class="skill-value"></span></div><div class="skill-track"><div class="skill-fill"></div></div></div>
```

The label is added automatically: **80+ = Advanced**, **60–79 = Intermediate**, **below 60 = Beginner**.
To add a skill, copy one line and paste it inside the same card.

### Projects
Each project is one `<div class="col-md-6 col-lg-4 project-item" data-category="...">` block. Copy a block to add a project, delete one to remove it.

- `data-category` controls filtering. Use one or more of: `web`, `desktop`, `mobile`, `database` (space-separated).
- To add a new filter, add a button such as `<button type="button" class="filter-btn" data-filter="ai" aria-pressed="false">AI / ML</button>` and use `ai` in `data-category`.
- Update the image, title, description, technology tags, and both button links (`View Project` → live demo, `GitHub` → repository).

### Capstone, education, experience, achievements
Edit the text directly in the matching section. Timeline entries are `<li class="timeline-item">` blocks; achievement cards are `<div class="col-sm-6">` blocks. Copy or delete them as needed.
Counters use `data-target` (e.g. `data-target="486"`); also update the number inside the tag so it shows correctly without JavaScript.

---

## 3. Replace images

Put your files in `assets/images/` using the **same names** (or update the `src` in `index.html`):

| File | Used for | Recommended size |
|---|---|---|
| `profile.jpg` | Hero photo | 800 × 800 (square) |
| `about.jpg` | About section | 1000 × 700 |
| `project-1.jpg` … `project-6.jpg` | Project cards | 1200 × 750 (16:10) |
| `capstone-1.jpg` … `capstone-3.jpg` | Capstone gallery | 1200 × 750 (16:10) |

Tips:
- Compress images before uploading (e.g. [squoosh.app](https://squoosh.app) or [tinypng.com](https://tinypng.com)); aim for **under 200 KB** each.
- Update each image's `alt` text to describe what it shows (important for accessibility and SEO).
- Screenshots are cropped to fit, so keep the important part near the center.

---

## 4. Replace your resume

Export your resume as PDF and save it as `assets/documents/resume.pdf` (overwrite the sample). All "Resume" buttons will download it automatically.

---

## 5. Make the contact form deliver messages

Because this is a static site, the form works in two ways:

1. **Default (no setup):** "Send Message" validates the form and opens the visitor's email app with the message pre-filled to the address in `data-email`.
2. **Direct delivery (recommended once online):**
   1. Create a free form at [formspree.io](https://formspree.io) (or Getform, Web3Forms, etc.).
   2. Copy your endpoint URL, e.g. `https://formspree.io/f/abcdwxyz`.
   3. Paste it into the form: `<form id="contactForm" ... data-endpoint="https://formspree.io/f/abcdwxyz">`.

   Messages are then sent in the background with a success message. Update the note above the form to match.

---

## 6. Change colors and fonts

All design tokens are at the top of `assets/css/style.css`:

```css
:root {
  --bg: #070b17;        /* page background */
  --accent: #22d3ee;    /* main accent (cyan) */
  --accent-2: #60a5fa;  /* blue */
  --accent-3: #a78bfa;  /* violet */
  ...
}
```

To change fonts, swap the Google Fonts link in `index.html` and update `--font-body` / `--font-head`.

---

## 7. Publish it for free

- **GitHub Pages:** push the folder to a repository → *Settings → Pages* → deploy from the `main` branch. Your site will be at `https://<username>.github.io/<repo>/`.
- **Netlify / Vercel:** drag and drop the `portfolio` folder onto their dashboard.

---

## Built-in features

Sticky navbar with active-section highlight · mobile hamburger menu (closes on link tap, Escape or outside tap) · typing animation · scroll-reveal animations · animated skill bars with level labels · animated counters · project filtering · capstone screenshot gallery · validated contact form · back-to-top button · preloader with a no-JS fallback · skip link, visible focus rings, ARIA labels and alt text · respects **reduced-motion** settings · no horizontal scrolling on any screen size.
