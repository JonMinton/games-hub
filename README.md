# games-hub

Landing page for https://games.jonminton.net/ — routes to the three "boomer" browser games (boomer, boomerworld, boomercave), which are hosted on their own github.io URLs.

Single static `index.html`, no build step. Served by GitHub Pages from the `main` branch root; the custom domain is set via the `CNAME` file here plus a CNAME record in Netlify DNS (which manages jonminton.net).
