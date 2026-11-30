# Kurt Leinard Balbuena – Creative Portfolio 2026

Static website export of the portfolio redesign (light purple/blue glassmorphism theme), desktop layout only. Phones show the same desktop layout scaled to fit the screen.

## Pages
- `index.html` – Home
- `brand-identity.html`, `logo-design.html`, `social-media.html`, `shirt-design.html`
- `digital-traditional-art.html`, `ui-ux-design.html`, `graphic-posters.html`
- `presentation-decks.html`, `merch-designs.html`, `stories.html`

All images live in `assets/`. No build step is needed: open `index.html` in a browser, or publish the folder as-is.

## Publish on GitHub Pages
1. Push this folder to a repository (the files at the repository root).
2. Go to **Settings → Pages**, set the source to the `main` branch and the `/ (root)` folder.
3. Your site will be live at `https://<your-username>.github.io/<repository>/`.

Fonts load from Google Fonts (Outfit). The "Download Resume" buttons open `assets/Kurt-Balbuena-Resume.pdf`. Replace that file to update your resume.

## Inquiry form
Every "Hire me!" button opens a short inquiry form (name, email, company, service, budget, timeline, project details). Submissions are sent to kurtleinard2@gmail.com through FormSubmit (formsubmit.co), a free service that needs no account or server.

**One-time activation:** the first time someone submits the form (submit a test yourself after publishing), FormSubmit emails kurtleinard2@gmail.com an activation link. Click it once; after that, every inquiry arrives in your inbox automatically. To keep your address out of the page source, FormSubmit's activation email also gives you a random alias. Replace the email at the end of `HIRE_ENDPOINT` in each page with that alias.

## Image viewer
Click (or press Enter on) any artwork, poster, shirt, merch piece or social post to view it larger. Use the arrows or the left/right keys to move between pieces and Esc to close.
