# Lotanna Udoji: portfolio site

A static site: plain HTML and CSS, with no build step and nothing to install. Upload these files to a GitHub repository and GitHub Pages will serve them as they are.

## What's in here

- `index.html`: the homepage
- `about.html`
- `stock-management.html`, `stock-acknowledgement.html`, `heavy-commercial-vehicles.html`, `wura.html`, `icir.html`: the project pages
- `styles.css`: all the styling
- `img/`: every image the site uses, and nothing else
- `.nojekyll`: tells GitHub Pages to serve the files as they are. This file is hidden on most computers, so make sure it gets uploaded.

The font (IBM Plex Sans) loads from Google Fonts, so there are no font files to host.

## Put it on GitHub Pages

1. Create a new repository on GitHub, for example `portfolio`. Make it **Public**, because GitHub Pages is free for public repositories.
2. Upload everything in this folder to the root of the repository. `index.html` must sit at the top level, not inside a subfolder.
   - In the browser: **Add file → Upload files**, drag in the whole contents of this folder, then **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then branch **main** and folder **/ (root)**, and click **Save**.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/portfolio/`.

## Connect your domain

Do these steps in this order.

1. In the repository, go to **Settings → Pages → Custom domain**. Enter your domain, for example `lotannaudoji.com`, and click **Save**. GitHub adds a `CNAME` file to the repository for you.
2. At the company you pay for the domain, open its DNS settings and add:

   | Type | Name / Host | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | YOUR-USERNAME.github.io |

   Remove any default A records or "parking" records your provider added for `@`. Optionally, for IPv6, also add AAAA records for `@`: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153` and `2606:50c0:8003::153`.
3. Wait for DNS to update. It's often minutes, but it can take up to 24 hours.
4. Back in **Settings → Pages**, tick **Enforce HTTPS** once it's available. It can take a while to appear.

## Updating the site later

Edit a file, or upload a replacement with the same name in the same place, and commit. GitHub Pages republishes within a minute or two.
