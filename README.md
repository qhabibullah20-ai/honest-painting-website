# Honest Painting LLC website

Website for Honest Painting LLC, a family-owned painting company in Oshkosh, WI.
Plain HTML, CSS and JavaScript: no build step, no framework, no dependencies.

**Status:** draft, not live yet. See [docs/launch-checklist.md](docs/launch-checklist.md).

## Layout

```
site/                       everything that goes online
  index.html                home page (styles and scripts inside)
  interior-painting.html    service pages
  exterior-painting.html
  commercial-painting.html
  images/                   job photos (WebP)
  video/                    job clips (MP4)
docs/
  launch-checklist.md       what must be done before going live
  handover.md               how to hand the site to the business owner
netlify.toml                hosting settings (publishes the site/ folder)
```

## View it

Open `site/index.html` in any browser. Nothing to install.

## Common edits

At the top of the main `<script>` in `site/index.html`:

| Setting | What it does |
| --- | --- |
| `SCHEDULE` | "Now booking" text, the 8-week availability bar and its "Updated" date. Set `sample: false` once dates are real. |
| `BOOKING_URL` | Link to the online booking page. Empty hides the booking buttons. |
| `FORM` | Where estimate requests go. `mode: 'demo'` only shows a thank-you screen. |

Photos: replace a file in `site/images/` with one of the same name.

## Deploy

Connect this repository to Netlify. `netlify.toml` already sets the publish folder, so there is no build command. Each push to `main` deploys.

## Ownership

This repository contains only this website, so it can be transferred to the business owner in one step. See [docs/handover.md](docs/handover.md).
