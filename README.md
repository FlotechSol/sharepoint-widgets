# Flotech SharePoint widgets

Small, self-contained embeds for the FLOTECHSOLUTIONS SharePoint home page.

## World-clock strip

A 40px-tall bar of live times for Brisbane (QLD), Perth (WA), Shanghai (China), Salt Lake City (Utah) and London (UK). Times update every 15 seconds. A weekday appears next to the time only when that city's calendar day differs from Brisbane.

No external dependencies. Stays on one line from about 600px to 1000px wide (the SharePoint content column on a 1024px-wide screen is roughly 640–700px).

Live URL:

https://flotechsol.github.io/sharepoint-widgets/clock-strip/

### Embed code

```html
<iframe src="https://flotechsol.github.io/sharepoint-widgets/clock-strip/" width="100%" height="40" style="border: none; width: 100%; height: 40px; display: block; overflow: hidden;" scrolling="no" title="Flotech world clocks"></iframe>
```

### Allow the domain in SharePoint (site collection admin)

Official steps: https://support.microsoft.com/en-us/sharepoint/sites-pages/allow-or-restrict-the-ability-to-embed-content-on-sharepoint-pages

1. Open the site-collection root: https://flotechsol.sharepoint.com/sites/FLOTECHSOLUTIONS
2. Settings (gear) → Site settings. If Site settings is not listed, choose Site information → View all site settings.
3. Under Site Collection Administration, open HTML Field Security.
4. Choose **Allow contributors to insert iframes only from the following domains**.
5. Add `flotechsol.github.io` (no `https://`, no path) and select OK.

Then edit the home page, add an Embed web part in the same one-column section as the Flotech HUB banner (above the banner), paste the iframe code, remove the built-in World clock web part, and republish.
