# EA Melbourne — club website

A simple static website (HTML + CSS + a little JavaScript) for Effective Altruism at the
University of Melbourne. No build tools, no frameworks, no running costs.

## Pages
- `index.html` — Home
- `about.html` — About
- `team.html` — Team / committee
- `gallery.html` — Photo gallery
- `contact.html` — Contact form + details

## Folders
- `css/style.css` — all styling. Colours are set at the top as variables (`--brand`, etc.).
- `js/main.js` — mobile menu + footer year.
- `images/` — logo and photos. Placeholder images are SVGs; replace them with real files.

## Replacing placeholder content
- **Logo:** replace `images/logo.svg` (or add `images/logo.png` and update the `<img src>` in each page's header/footer).
- **Team:** in `team.html`, copy a `.team-card` block per person; set the name, role, bio, and photo.
- **Gallery:** in `gallery.html`, swap each `images/gallery-placeholder.svg` for a real photo and edit the caption.
- **Colours:** edit the variables at the top of `css/style.css` to match the logo.

## Contact form (free)
The form uses [Formspree](https://formspree.io) free tier:
1. Make a free account, create a form, copy the endpoint (e.g. `https://formspree.io/f/abcdwxyz`).
2. In `contact.html`, replace `YOUR_FORM_ID` in the form `action` with that ID.
Submissions are then emailed to the address on your Formspree account.

## Hosting (free, runs 24/7)
Recommended: **GitHub Pages**.
1. Create a GitHub repository and push these files.
2. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/root`.
3. Site goes live at `https://<username>.github.io/<repo>/` within a minute or two.

No payment is required for any of the above.
