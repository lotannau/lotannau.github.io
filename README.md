# Lotanna Udoji: portfolio site (public-safe version)

A static site: plain HTML and CSS, with no build step. GitHub Pages serves these files as they are.

This version replaces the one first uploaded to GitHub. The government case studies no longer show exact control timings, internal figures or most real system screens.

## Recommended: start a fresh repository

Deleting files from a repository doesn't erase them. Every earlier version stays in the repository's history, which anyone can browse on a public repository, so the old screenshots and figures would still be reachable. A fresh repository avoids that.

1. **Delete the old repository.** Open it on GitHub, go to **Settings**, scroll to **Danger Zone** and choose **Delete this repository**. The live site goes offline until step 4.
2. **Create a new public repository**, for example `portfolio`.
3. **Upload everything in this folder** to the root of the new repository (**Add file → Upload files**, then **Commit changes**). `index.html` must sit at the top level. Make sure the hidden `.nojekyll` file goes up too.
4. **Turn on Pages:** go to **Settings → Pages**, choose **Deploy from a branch**, then branch **main** and folder **/ (root)**, and click **Save**.
5. **Reconnect your domain:** in **Settings → Pages → Custom domain**, enter the same domain and click **Save**. Your DNS records don't change: the A records and the `www` CNAME still point to GitHub. Do this soon after step 1, so nobody else can claim the domain on GitHub in the meantime.
6. **Turn HTTPS back on:** tick **Enforce HTTPS** once it appears. It can take a while.

## If you'd rather keep the same repository

This updates what the live site shows, but the old files stay in the repository's history.

1. **Upload and replace these files:** `index.html`, `about.html`, `stock-management.html`, `stock-acknowledgement.html`, `heavy-commercial-vehicles.html`, `wura.html`, `icir.html` and `styles.css`.
2. **Upload these two images,** in the same folders as here: `img/stock/delivered-alert.webp` and `img/hcv/print-receipt.webp`. They're the same files as before, so uploading again does no harm.
3. **Delete these files:**
   - `img/card-stock.webp`, `img/card-ack.webp`, `img/card-hcv.webp`
   - `img/stock/available-stock.webp`, `img/stock/assign-stock.webp`, `img/stock/dashboard-map.webp`, `img/stock/order-details.webp`, `img/stock/order-stock.webp`, `img/stock/assign-banner.webp`
   - `img/hcv/validation-found.webp`, `img/hcv/vehicle-weight.webp`
4. **Leave the rest as it is:** the other images are unchanged.

## Afterwards

If search engines indexed the old pages, they'll update on their own over time.
