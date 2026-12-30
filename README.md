# Matthew Toy: Personal Website

Static, zero-build personal site ready for **GitHub Pages**, separated into **CX & Work** (including agentic commerce) and **Leadership as a Praxis**.

## Included Files

- `index.html`: Single-file website with embedded `application/ld+json` `Person` schema, `Human | Agent` view toggle, `⌘K` command palette, Traditional vs. Agentic Journey diagram, and Tuckman's Team Development Curve.
- `llms.txt`: Plain-text machine-readable profile placed at your site root so AI agents and crawlers can parse your background cleanly.
- `README.md`: Deployment guide and quick-edit map.

## Publish to GitHub Pages

1. Create a public GitHub repo (e.g., `<your-username>.github.io` or `matthew-toy`).
2. Upload `index.html`, `llms.txt`, and `README.md`, then click **Commit changes**.
3. Open **Settings → Pages → Build and deployment**, select **Deploy from a branch**, pick **`main`** and **`/ (root)`**, and click **Save**.
4. Refresh after ~1–2 minutes to open your live HTTPS link.

### Quick-Edit Map (`index.html`)

| Section | Approx. Line |
| --- | --- |
| Person JSON-LD Schema | Line 11 |
| Hero / About Bio | Line 214 |
| Two Tracks Split Cards | Line 235 |
| Path Timeline | Line 283 |
| Home Writing List | Line 373 |
| Places Section | Line 438 |
| CX & Work View + Agentic Journey | Line 496 |
| Leadership View + Tuckman Curve | Line 555 |
| Personal View + 75% Explorer | Line 713 |
| Resume View | Line 771 |
| CX Work Items Data (JS) | Line 965 |
| Leadership Items Data (JS) | Line 1022 |
| Essays & Book Notes Data (JS) | Line 1052 |
| llms.txt Payload (JS) | Line 1119 |
| Agentic Journey Steps (JS) | Line 1260 |
| Tuckman Stage Details (JS) | Line 1544 |
