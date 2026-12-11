# Handover to the business owner

The business owner should own their website, domain and hosting. This repository holds only the website, so handing it over takes a few minutes.

## 1. Domain
The domain should already be registered in the owner's name and paid by them. If not, transfer it to their account at the registrar.

## 2. Repository
1. On GitHub: Settings, General, Danger Zone, **Transfer ownership**.
2. Enter the owner's GitHub username and the repository name to confirm.
3. The owner accepts the transfer from the email GitHub sends.
4. Collaborators can stay on with the owner's OK (for ongoing updates).

## 3. Hosting (Netlify)
1. Invite the owner to the Netlify team, or use **Transfer site** to move it into their own Netlify team.
2. Reconnect the repository in Netlify after the GitHub transfer (Site configuration, Build and deploy, Link repository).
3. Check that form notifications go to the owner's email.

## 4. Booking and other accounts
Make sure any booking tool (e.g. Cal.com) and Google Business Profile are under the owner's own login.

## 5. Making updates later
Edit the files in `site/` (text lives in the HTML; settings at the top of the main script in `site/index.html`). Every push to `main` goes live on Netlify within a minute or two.
