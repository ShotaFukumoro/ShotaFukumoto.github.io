# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Project Overview

This is a **static HTML/CSS personal GitHub Pages site** — a single-page landing page modeled after the [Progate](https://prog-8.com) programming education platform. It was likely created as a learning exercise in web development.

- **Hosted at**: `https://ShotaFukumoto.github.io`
- **Language**: Japanese content (Progate is a Japanese platform)
- **Type**: Static site, no build tools, no frameworks, no JavaScript logic

## Repository Structure

```
ShotaFukumoto.github.io/
├── index.html       # The single HTML page
├── stylesheet.css   # All custom styles
├── top.png          # Hero section background image (1024x576, 682 KB)
└── README.md        # Minimal repo description
```

## Technology Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Markup     | HTML5 (semantic elements)           |
| Styling    | CSS3 (custom, no framework)         |
| Icons      | Font Awesome 4.7.0 (CDN)            |
| JavaScript | None                                |
| Build Tool | None — plain static files           |
| Deployment | GitHub Pages (auto-deploy from repo)|

## Development Workflow

There is no build or install step. To work on the project:

1. Edit `index.html` or `stylesheet.css` directly.
2. Open `index.html` in a browser to preview changes locally.
3. Commit and push to `master` (or `main`) — GitHub Pages deploys automatically.

No `npm install`, no `make`, no compilation required.

## HTML Conventions

- **Class naming**: Wrapper/section-based naming — e.g., `.top-wrapper`, `.lesson-wrapper`, `.btn-wrapper`, `.container`
- **Layout pattern**: Each major section uses a `*-wrapper` outer div with an inner `.container` for max-width centering
- **Semantic structure**: `<header>`, `<section>`, `<footer>` for main regions; `<ul>/<li>` for nav items and card grids
- **External images**: Progate's hosted assets are referenced via absolute URLs (`prog-8.com`)

## CSS Conventions

- **Reset**: `* { box-sizing: border-box; }` at the top
- **Layout**: Flexbox for the header nav; `float: left` for course card grids
- **Responsive breakpoints** (mobile-first):
  - `max-width: 1000px` — grid collapses from 4 to 2 columns
  - `max-width: 750px` — font size reductions
  - `max-width: 670px` — full mobile layout (single column, hamburger-style)
- **Colors**:
  - Primary green: `#239b76`, `#5dca88`
  - Facebook blue: `#3b5998`
  - Light background: `#f7f7f7`
- **Hover effects**: Use `opacity` transitions on buttons and nav links

## Page Sections

| Section           | Class              | Description                                 |
|-------------------|--------------------|---------------------------------------------|
| Header (fixed)    | `header`           | Logo + nav (Lessons, Sign Up, Login)        |
| Hero              | `.top-wrapper`     | Background image, tagline, CTA buttons      |
| Course Grid       | `.lesson-wrapper`  | 4 course cards (HTML/CSS, jQuery, Ruby, PHP)|
| Promo Message     | `.message-wrapper` | Promotional copy + CTA button               |
| Footer            | `footer`           | Logo and tagline                            |

## Making Changes

### Adding a new course card
Add a new `<li>` inside `.lesson-wrapper ul` in `index.html`, following the existing card structure with an icon, title, and description.

### Changing colors or fonts
Edit `stylesheet.css` directly — all styles are in one file with no variables or preprocessors.

### Adding a new page
Create a new `.html` file at the root level and link to it from `index.html`. Add matching styles to `stylesheet.css` or a new CSS file.

## Git Workflow

- **Default branch**: `master` (GitHub Pages deploys from here)
- **Feature branches**: Use descriptive names; merge via PR or direct push
- **Commit style**: Short imperative messages (matches existing history, e.g., "Create stylesheet.css", "Update index.html")

## What to Avoid

- Do not introduce JavaScript unless explicitly requested — the site intentionally has no JS.
- Do not add a build system (webpack, Vite, etc.) unless the project scope changes significantly.
- Do not change the CDN-hosted Font Awesome version without testing icon compatibility.
- Do not remove `box-sizing: border-box` from the CSS reset — it is relied upon throughout.
- Do not add large image assets without compressing them first (current `top.png` is already 682 KB).
