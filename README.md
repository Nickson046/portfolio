# ⚡ Nickson Mugerwa — Personal Portfolio

> *"Technology is the future."*

A fully responsive personal portfolio website built with pure **HTML, CSS & JavaScript** — no frameworks, no dependencies, no build tools. Just one file.

---

## 🌐 Live Site

**[nickson046.github.io/portfolio-html](https://nickson046.github.io/portfolio-html)**

---

## ✨ Features

- **Hero Section** — 2-slide system with floating tech photo cards and a typing animation
- **About** — Bio with expandable read more, info cards
- **Skills** — Tabbed skill bars (Programming / Web / Tools / Concepts) + language proficiency + soft skills
- **Projects** — Searchable, filterable project list with expandable details
- **Timeline** — Click-to-expand journey entries
- **CV Download** — One-click PDF download section
- **Blog** — 4 tech articles with expandable full content
- **Contact** — Form with validation and success animation
- **Responsive** — Mobile menu, works on all screen sizes
- **Dark theme** — Editorial dark design with burnt orange accent

---

## 🗂️ Structure

```
portfolio-html/
 └── index.html     ← everything in one file
 └── README.md
```

To add your CV, place your PDF in the same folder and name it:
```
Nickson_Mugerwa_CV.pdf
```

---

## ✏️ How to Customize

| What | Where in index.html |
|---|---|
| Your name / intro | Hero section — search "NICKSON" |
| Typing roles | `const ROLES = [...]` in the script |
| Floating photos | `class="fcard"` — swap the `src` URLs |
| Your photo (slide 2) | `<img src="...">` in slide1 div |
| Projects | `const PROJECTS = [...]` in the script |
| Blog posts | `const BLOGS = [...]` in the script |
| Timeline entries | Timeline section in the HTML |
| Social links | Hero slide 2 + Contact section |
| CV file | Change `href` in CV section + add PDF to folder |
| Colors | `:root` CSS variables at the top |

---

## 🚀 Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to **Deploy from branch → master → / (root)**
4. Save — live in ~2 minutes

---

## 🛠️ Built With

- HTML5
- CSS3 (custom properties, grid, flexbox, animations)
- Vanilla JavaScript (no libraries)
- Google Fonts — Bebas Neue, DM Serif Display, DM Mono, Manrope

---

*Built by Nickson Mugerwa · 2025*