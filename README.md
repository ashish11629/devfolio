# Ashish Kumar Roy — Portfolio

A single-page portfolio site for Ashish Kumar Roy, a CSE (Product
Engineering) student at Kalvium x LPU exploring AI, software development,
and product building. Built with plain HTML and CSS — no build step, no
framework.

**Live site:** https://ashish11629.github.io/portfolio
*(replace with your actual deployed URL once you set up GitHub Pages, Netlify, or Vercel)*

## What's inside.

- `index.html` — the entire site: semantic markup, embedded CSS, and content.

## Structure

- `<header>` — name and primary navigation (About / Projects / Contact), laid
  out with Flexbox, sticky to the top of the viewport.
- `<main>`
  - `<section id="about">` — name, tagline, short bio, and a quick-facts list.
  - `<section id="projects">` — project cards laid out with CSS Grid.
- `<footer>` — contact links (email, GitHub, LinkedIn).

## Design system

Colors, type, spacing, and layout values are defined once as CSS custom
properties (`:root { --paper, --ink, --moss, --ochre, ... }`) and reused
throughout the stylesheet, so the palette or type scale can be changed from
one place.

- **Type:** Fraunces (display serif, headings) + Space Grotesk (body/UI),
  loaded from Google Fonts.
- **Color:** a warm paper background with deep ink text, moss green for
  links, and an ochre accent for emphasis.

## Responsiveness

- Mobile-first: the project grid is a single column by default.
- `@media (min-width: 640px)` — project grid moves to 2 columns.
- `@media (min-width: 900px)` — project grid moves to 3 columns, and the
  About section splits into a two-column layout (bio + facts).
- `img { max-width: 100%; height: auto; }` keeps any images from overflowing
  their containers at any screen size.
- `@media (prefers-reduced-motion: reduce)` disables smooth scrolling for
  users who've asked for reduced motion.

## Current content

- **Projects:** Calculator and To-Do List — two beginner-friendly practice
  projects (HTML/CSS/JS). Update the `href` in each project card's "Code"
  link once you push the actual repos to
  [github.com/ashish11629](https://github.com/ashish11629).
- **Contact:** email (`ashishkr.26300730@kalvium.com`) and GitHub are live.
  LinkedIn is omitted for now — add it back into the `.contact-list` in the
  `<footer>` once you have a profile URL.

## Customizing further

1. Add a third project card, or swap either existing one, by copying an
   `<article class="project-card">` block in `#projects`.
2. If you add a third project, restore the 3-column desktop layout by adding
   `grid-template-columns: repeat(3, 1fr);` to `.project-grid` inside the
   `@media (min-width: 900px)` block.
3. Update the "Live site" URL at the top of this file once deployed.

## Deploying

Any static host works, since this is a single HTML file with no build step:

- **GitHub Pages:** push to a repo, enable Pages on the `main` branch.
- **Netlify / Vercel:** drag-and-drop the folder or connect the repo.
