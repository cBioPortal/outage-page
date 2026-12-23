# outage-page

A single static page shown while cBioPortal is unavailable.

GitHub Pages serves `index.html`. Cloudflare sends visitors here while the
origin is unreachable.

The page is self-contained: no external fonts, stylesheets, scripts or images,
because anything it linked to would have to be online for the page to render.

To change the wording, edit `index.html` and push. Cloudflare caches the page,
so re-save the custom error page in the dashboard, or re-send it through the
API, to pick the change up.
