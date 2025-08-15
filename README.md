# mydraftly — Coming Soon Page

A minimal, responsive landing page you can deploy in minutes.

## What's inside
- `index.html` — the landing page
- `styles.css` — dark, clean UI
- `logo.svg` — simple wordmark
- `assets/og-image.png` — social share image

## Email capture (Formspree)
1. Go to https://formspree.io/
2. Create a new form → copy the endpoint (looks like `https://formspree.io/f/xxxxxxx`).
3. Open `index.html` and replace the `action` URL in the `<form>` tag.
4. Deploy — submissions will go to your email.

> Alternative: replace the form `action` with a Google Form POST or a `mailto:hello@mydraftly.com` if you prefer.

## Deploy on Vercel (phone-friendly)
1. Create a GitHub repo on your phone.
2. Upload these files (keep the folder structure).
3. Go to https://vercel.com → New Project → Import the repo.
4. Framework: "Other" (static). Build settings: none needed.
5. Deploy. You’ll get a live URL, then add your custom domain `mydraftly.com` in Project → Settings → Domains.

## Deploy on GitHub Pages
1. New repo → upload files.
2. Repo Settings → Pages → Source: `main` / root.
3. Wait for the URL to appear (e.g., `https://<username>.github.io/<repo>`).

## Customize
- Colors are in `styles.css` under CSS variables.
- Change tagline/title in `<head>` and `<h1>`.
- Replace `logo.svg` with your own if you like.