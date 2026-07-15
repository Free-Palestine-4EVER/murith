# muirth

Static clone of **www.murith.ch** (Pompes funèbres A. Murith SA, Genève) — a fully self-contained copy of the Wix site, with all images, fonts and styles hosted locally so it runs with **no Wix subscription**.

## Structure
- `index.html` — home page
- `<page>/index.html` — each inner page (obseques, cerceuils, fleurs, transports, formalites, produits, salons, prevoyancefuneraire, notrehistoire, contact, murith-care-everywhere, politique-de-confidentialite)
- `post/<slug>/index.html` — blog posts
- `assets/` — all images, fonts and media

## Hosting
Deploy the repository root as a static site.

- **Vercel:** import the repo → Framework preset **Other** → deploy. Clean URLs work out of the box. Point the `murith.ch` domain at the Vercel project.
- **GitHub Pages:** enable Pages on the `main` branch, root. Use a **custom domain** (murith.ch) so root-relative links resolve.

## Note
The contact form previously posted to Wix's backend. In this static copy it needs a form endpoint (e.g. Formspree / Web3Forms / a Vercel function) to send submissions — phone and email in the header work as-is.
