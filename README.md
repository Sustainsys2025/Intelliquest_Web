# Intelliquest Tech Solutions — Website

Enterprise AI services website for **Intelliquest Tech Solutions**, based in Cambridge, UK.

## Pages

| Page | File | Description |
|------|------|-------------|
| Homepage | `index.html` | Hero section, core services grid, engineering process, CTA |
| Services | `services.html` | Engagement models, detailed service breakdowns (fine-tuning, evals, RAG, deployment) |
| About | `about.html` | Mission, values, technical expertise, Cambridge location |
| Contact | `contact.html` | Contact form, email/location details, embedded Google Map |

## Tech Stack

- **HTML5** — semantic, accessible markup
- **CSS3** — custom properties, grid, flexbox, responsive breakpoints
- **Fonts** — [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) (headings) + [DM Sans](https://fonts.google.com/specimen/DM+Sans) (body) via Google Fonts
- **No JavaScript frameworks** — pure static HTML/CSS (except mobile menu toggle)

## Colour Palette

| Token | Hex | Usage |
|-------|-----|-------|
| `--bg` | `#E8E2DA` | Page background |
| `--fg` | `#1A1D23` | Body text |
| `--accent` | `#2563EB` | Links, buttons, highlights |
| `--muted` | `#D1C9BD` | Cards, input backgrounds |
| `--border` | `#C5BDB0` | Borders, dividers |

## Running Locally

No build step required. Open any `.html` file directly, or serve with:

```bash
# Python
python3 -m http.server 8080

# Node
npx serve .
```

Then visit `http://localhost:8080`.

## Deployment

This is a static site — deploy to any hosting provider:

- **GitHub Pages** — push to `main`, enable Pages in repo settings
- **Netlify / Vercel** — connect repo, zero config needed
- **Replit** — import as a static site

## Project Structure

```
website/
├── index.html        # Homepage
├── services.html     # Services page
├── about.html        # About page
├── contact.html      # Contact page
├── styles.css        # Shared stylesheet
└── README.md         # This file
```

## Contact

**Intelliquest Tech Solutions**
Cambridge, UK
intelliquest.tech@gmail.com
