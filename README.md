# Blake’s Diecast Customs (Formspree + WhatsApp)

This repo is ready for GitHub Pages.

## Setup
1. Create a repo on GitHub (public).
2. Upload these files to the repo root (or extract the ZIP contents).
3. In GitHub, enable Pages (branch: main, folder: /root). The site will be at:
   https://<your-username>.github.io/<repo-name>/

## Formspree
- Sign up at https://formspree.io
- Create a form and get a Form ID (looks like `f/abcd1234`)
- In `index.html` replace `YOUR_FORM_ID` in the form `action` URL with your Formspree ID:
  `action="https://formspree.io/f/YOUR_FORM_ID"`

## How it works
- **Submit via Email** sends the form to Formspree (and then to your email).
- **Send via WhatsApp** builds a message from the filled fields and opens WhatsApp with the message ready to send to +1 (425) 350‑9128.

## Files
- index.html — main website
- /gallery — place your images here

