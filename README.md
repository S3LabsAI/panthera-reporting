# Panthera Agency Reporting

Static reporting hub for Panthera Agency (Brooklyn Park, MN), deployed on Vercel.

The root URL (`/`) is the report hub, with one card per report. Each report links back to the hub.

## Repository layout

```
public/            # everything in here is deployed and publicly reachable
  index.html       # report hub (served at /)
  reports/
    mn-auto-campaign-configuration-2026-11-12.html   # /reports/mn-auto-campaign-configuration-2026-11-12
    mn-home-campaign-configuration-2026-11-12.html   # /reports/mn-home-campaign-configuration-2026-11-12
  robots.txt       # asks crawlers not to index the reports
vercel.json        # output directory, clean URLs, security + noindex headers
```

## Vercel project settings

Zero-build static site. Framework Preset **Other**, no build or install command, Output Directory `public` (set in `vercel.json`), Root Directory `./`.

Short links: `/mn-auto-configuration` and `/mn-home-configuration` redirect to the current configuration reports.
