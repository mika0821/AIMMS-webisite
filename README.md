# AIMMS Website Redesign

Clean static redesign for the Armenian-International Mining and Metallurgy Society website.

## Files

- `index.html` — all page content and structure
- `css/styles.css` — responsive design, colors, layout, animations
- `js/script.js` — mobile menu, scroll effects, event filters, mailto contact form

## GitHub Pages setup

1. Create a new GitHub repository.
2. Upload `index.html`, the `css` folder, and the `js` folder.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/root**
5. Click **Save**.
6. Your website will appear at the GitHub Pages URL after GitHub finishes deploying.

## Editing

- Change main text in `index.html`.
- Change colors in `css/styles.css` under the `:root` variables.
- The contact form is static and opens an email draft, which works well on GitHub Pages without backend hosting.
