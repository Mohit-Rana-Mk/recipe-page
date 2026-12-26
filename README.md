# Recipe Page

A responsive recipe page built with semantic HTML and plain CSS for the [Frontend Mentor Recipe page challenge](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm).

![Simple omelette recipe page preview](./preview.jpg)

## Live Demo

- **Live Site:** https://mohit-rana-mk.github.io/recipe-page/
- **Repository:** https://github.com/Mohit-Rana-Mk/recipe-page

## Built With

- Semantic HTML5
- Plain CSS3 with custom properties (`:root` variables)
- Responsive media query (`max-width: 40.625rem`)
- Locally hosted fonts (Young Serif & Outfit)

## Features

- Centered card layout on desktop (`736px` max width)
- Edge-to-edge hero image layout on mobile screens
- Accessible headings, section labels (`aria-labelledby`), and nutrition table row headers (`<th scope="row">`)
- Explicit image dimensions to prevent layout shift
- Styled list markers (`::marker`) and nutrition table dividers

## What I Learned

- Hosting custom fonts locally with `@font-face` and `font-display: swap`
- Using `rem` units and CSS custom properties to keep typography and colors consistent
- Structuring tables accessibly using `<th scope="row">` and `aria-describedby`
- Separating the hero image from padded content so mobile screens switch cleanly to full-width

## Files

- `index.html` - Semantic page structure
- `style.css` - Layout, colors, typography, and responsive styles
- `assets/` - Recipe image, favicon, and local font files

## Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/Mohit-Rana-Mk/recipe-page.git
   ```
2. Open `index.html` in any web browser.

---

Design by Mohit Kumar Rana as a winter training challenge ByteXL  
Roll no. 2420769 (B.Tech AI-DS) Batch 1
