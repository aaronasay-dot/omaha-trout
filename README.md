# Trout

Omaha Made's trout guide: stocked lakes near Omaha with past and expected stocking dates, a Nebraska trout bucket list, and the basic rules.

A single static page (`index.html`). Every push to `main` deploys to Vercel through `.github/workflows/deploy.yml`, which needs a `VERCEL_TOKEN` repository secret (an Omaha Made Vercel token).

Live at https://trout.omahamade.com (OmahaMade Vercel team, project "omaha-trout").

Stocking data comes from Nebraska Game and Parks' published spring and fall schedules. Update the `LAKES` array in `index.html` each season.
