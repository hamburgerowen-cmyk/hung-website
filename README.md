# hung.

**holy sh*t, i'm hung.**

The pre-launch waitlist site for hung., a clean electrolyte drink in blue raspberry. It's a single static page: no build step, no server, no paid hosting.

## What's in here

| File | What it is |
|---|---|
| `index.html` | The whole site: layout, 3D can and pack viewer, ingredients, waitlist |
| `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png` | Browser and phone icons |
| `og-image.png` | The 1200×630 preview image shown when the link is shared |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

React, Three.js and the Inter font load from public CDNs (cdnjs and jsDelivr), so no install is needed. All paths are relative, so the site works at `username.github.io/hung-website/` and on a custom domain.

## Deploy on GitHub Pages (free)

1. Put these files in the root of a public repository (for example `hung-website`).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, then click **Save**.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/hung-website/`.

Every commit to `main` redeploys automatically. HTTPS is included.

## Waitlist: Google Forms → Google Sheets (free)

GitHub Pages has no backend, so the waitlist posts straight to a Google Form, which stores each signup as a row in a Google Sheet.

**One-time setup**

1. Create a Google Form with five **Short answer** questions: `Email`, `First name`, `Pack`, `First can`, `Marketing consent`. Turn off "Collect email addresses" and sign-in requirements.
2. In the form's **Responses** tab, click **Link to Sheets** to create the spreadsheet.
3. Open the form's menu (⋮) → **Get pre-filled link**, type something in every field, click **Get link**, and copy it. It looks like:
   `https://docs.google.com/forms/d/e/FORM_ID/viewform?entry.111=...&entry.222=...`
4. In `index.html`, find the `WAITLIST` block and paste in the `FORM_ID` and each `entry.` number:

```js
const WAITLIST = {
  formId: '1FAIpQLSe...',
  entries: { email: '111', first_name: '222', pack: '333', first_can: '444', consent: '555' }
};
```

5. Commit. Submit a test signup on the live site and check that a row appears in the Sheet.

Until the form is connected, the waitlist button tells visitors to email drinkhungco@gmail.com instead, so no signup is silently lost.

These IDs are public by design (they're in every Google Form link). Don't put API keys, passwords or private tokens in this repository; it's public.

## Social sharing

The `og:` and `twitter:` tags in `index.html` point at the live site address. If the address changes (say, a custom domain), update the URL in those tags.

## Custom domain (optional, ~$10–25/year)

Buy a domain from any registrar (Cloudflare, Namecheap…), then in **Settings → Pages → Custom domain**, enter it and follow GitHub's DNS instructions. Tick **Enforce HTTPS** once it's available. You keep the domain if you ever move hosts.

## Note

GitHub Pages suits a pre-launch brand site like this one. Once hung. is selling product, move checkout to a commerce platform. The code here is plain HTML and can go anywhere.
