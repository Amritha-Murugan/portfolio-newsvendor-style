# Amritha M — portfolio (Newsvendor design)

A single-page portfolio for Amritha M, M.Sc. Data Sciences, Logistics and Supply Chain student at Amrita Vishwa Vidyapeetham, Coimbatore.

The hero is an interactive newsvendor chart: drag the cost of an empty shelf and the cost of a spoiled unit, and the recommended order quantity moves. It's the ordering rule from her EvoBoost paper in Array (Elsevier), 2026: https://doi.org/10.1016/j.array.2026.101457

## Files
- `index.html` — the whole site: HTML, CSS and a small script, no build step or libraries
- `amritha-headshot.jpg` — profile photo

## Motion
Loading counter, word-by-word headline, a curve that draws itself, scroll-lit paper steps and project cards that stack as you scroll. Scroll-linked effects use CSS scroll-driven animations (Chrome, Edge, Safari 26+); other browsers show the finished layout. All motion is off when the visitor has reduced motion turned on.

## Publish with GitHub Pages
1. Open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose the **main** branch and the **/ (root)** folder, then select **Save**.
4. After a minute the site is live at `https://<username>.github.io/<repo-name>/`.
