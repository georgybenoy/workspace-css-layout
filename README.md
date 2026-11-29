# Webpage Layout

A clean, beginner-friendly responsive webpage layout built exclusively with **semantic HTML5** and **vanilla CSS3** — no JavaScript and no external UI frameworks.

## Overview

This project demonstrates how standard webpage sections are structured and arranged using modern CSS layout fundamentals (`Flexbox`, `CSS Grid`, and the `Box Model`) across desktop, tablet, and mobile viewports.

## Features

- **Header**: Blue banner (`#2563eb`) with centered heading (`Webpage Layout`) and subtitle.
- **Navigation Bar**: Dark navy bar (`#1e293b`) with horizontally centered Flexbox navigation links (`Home`, `About`, `Skills`, `Contact`) and keyboard `:focus-visible` outlines.
- **Main Section**: Light grey (`#f1f5f9`) two-column Flexbox layout:
  - **Main Content (Left)**: Introductory text and three white CSS Grid cards (`HTML`, `CSS`, `Flexbox`) with borders and subtle shadows.
  - **Sidebar (Right)**: Light blue (`#dbeafe`) panel listing core layout concepts.
- **Footer**: Dark navy footer (`#1e293b`) pinned to the bottom of the viewport with copyright text.
- **Responsive Design**: Stacks columns vertically and adjusts cards (`3 → 2 → 1` columns) below `820px` and `560px` without horizontal scrolling.

## Files

- [index.html](index.html) — Semantic HTML5 structure (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`).
- [style.css](style.css) — Vanilla CSS3 styles demonstrating Flexbox, CSS Grid, box-model sizing (`box-sizing: border-box`), and media queries.
- [README.md](README.md) — Project documentation and deployment guide.

## CSS Concepts Demonstrated

- **Box Model**: Global `box-sizing: border-box`, consistent container `max-width: 1100px`, margins, padding, borders, and subtle shadows.
- **Flexbox**: Vertical page shell (`body`), centered horizontal navigation (`.nav-list`), and two-column main/sidebar split (`.main-layout`).
- **CSS Grid**: Responsive three-card row (`.cards-grid`) using `repeat(3, minmax(0, 1fr))`.
- **Media Queries**: Tablet (`max-width: 820px`) and mobile (`max-width: 560px`) layout adjustments.

## Previewing Locally

Open [index.html](index.html) directly in a browser, or run a local static server:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deploying to GitHub Pages

1. Push `index.html`, `style.css`, and `README.md` to the `main` branch on GitHub.
2. Open the repository **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose branch **`main`** and folder **`/ (root)`**, then click **Save**.
