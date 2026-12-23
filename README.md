# outage-page

A single static page shown while cBioPortal is unavailable.

Cloudflare fetches `index.html` from GitHub Pages and serves it as the zone's
custom error page for 5xx errors, so it appears on every proxied hostname in
`cbioportal.org` whenever the origin cannot be reached.

The page is self-contained: no external fonts, stylesheets, scripts or images,
because anything it linked to would have to be online for the page to render.
It keeps the `::CLOUDFLARE_ERROR_500S_BOX::` placeholder, which Cloudflare
replaces with the error code and ray ID.

To change the wording, edit `index.html` and push. Cloudflare caches the page,
so re-save the custom error page in the dashboard, or re-send it through the
API, to pick the change up.
