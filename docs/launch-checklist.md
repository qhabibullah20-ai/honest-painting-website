# Launch checklist

Tick each item before the site goes live.

## Content (from the business owner)
- [ ] Logo (SVG or large PNG)
- [ ] Original job photos and videos, replacing any screenshots (keep the same file names in `site/images/` and `site/video/`)
- [ ] OK to show the Google reviews on the site
- [ ] Real schedule for the next 8 weeks

## Settings (top of the main script in `site/index.html`)
- [ ] `SCHEDULE`: real dates, `sample: false`
- [ ] `BOOKING_URL`: booking page link, or leave empty to hide booking buttons
- [ ] `FORM`: switch off `demo` once the form is connected

## Hosting and domain
- [ ] Netlify site connected to this repo (publish directory comes from `netlify.toml`)
- [ ] Netlify Forms on, with form notifications going to the owner's email
- [ ] Domain bought in the owner's name and pointed at Netlify, HTTPS on
- [ ] Remove the "Draft" lines in each page footer

## Final checks
- [ ] Every page at phone width (375px) and laptop width: no sideways scrolling
- [ ] Phone links dial the right number
- [ ] Test estimate request arrives in the owner's inbox
- [ ] Page titles, descriptions and business details match the Google Business Profile
- [ ] Google Business Profile links to the new domain
