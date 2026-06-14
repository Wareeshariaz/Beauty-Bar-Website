# WZ Beauty Bar Website

A simple multi-page beauty salon website built with HTML and CSS.

## Pages
- `home.html` — Homepage
- `services.html` — Services overview page
- `facials.html` — Facial services detail page
- `mani.html` — Mani-Pedi services detail page
- `hair.html` — Hair services detail page
- `makeup.html` — Makeup services detail page
- `deals.html` — Deals and offers page
- `Contactt.html` — Contact page
- `style.css` — Shared stylesheet

## Features
- Multi-page salon website structure with navigation menu
- Dedicated service detail pages for facials, mani-pedi, hair, and makeup
- `Back To Services` button on service detail pages for easy navigation
- Responsive layout using CSS flexbox for cards and image galleries
- Styled call-to-action buttons and decorative hero/gallery sections
- Fixed footer for consistent page structure
- Local development support with Python simple HTTP server

## Run locally
1. Open the project folder in your terminal.
2. Start a local server with Python:
   ```bash
   python -m http.server 8000
   ```
3. Open `http://localhost:8000/home.html` in your browser.

## GitHub push
1. Initialize Git if needed:
   ```bash
   git init
   ```
2. Add files and commit:
   ```bash
   git add .
   git commit -m "Initial beauty website project"
   ```
3. Add your GitHub repo remote and push:
   ```bash
   git remote add origin https://github.com/your-username/your-repo.git
   git branch -M main
   git push -u origin main
   ```

## Notes
- The `services.html` page now links to dedicated service pages.
- Each detailed service page includes a `Back To Services` button.
