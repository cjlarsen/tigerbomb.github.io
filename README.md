# tigerbomb.co

Static site for Tiger Bomb LLC, hosted on GitHub Pages. No build step: plain HTML and one CSS file.

```
index.html     Home: hero, apps, about, contact
support.html   FAQ per app (use as the App Store "Support URL")
privacypolicy.html   Privacy policy (use as the App Store "Privacy Policy URL")
404.html       Not-found page (catches old Squarespace links)
styles.css
CNAME          Custom domain for GitHub Pages
assets/
  logo.jpg, logo-sm.jpg      Logo (hero and page headers)
  favicon.png, apple-touch-icon.png
  og-image.jpg                Link preview image
  icons/       Drop app icons here (see below)
```

## Before you publish

- [x] **Azimuth App Store link.** Set to `id6773539916`.
- [ ] **Privacy policy.** Every per-app section in `privacypolicy.html` marked `<!-- VERIFY -->` is a reasonable guess. Check each one against how the app actually works and against its App Store privacy label. Pay most attention to Azimuth: if any data reaches the Vapor backend, say what's sent and why.
- [ ] **Support answers.** Check that the in-app wording in `support.html` (unit toggle, Restore Purchases) matches the apps.
- [x] **App icons.** 512×512 PNGs pulled from each App Store listing, saved as:
  - `assets/icons/azimuth.png`
  - `assets/icons/strength-coach.png`
  - `assets/icons/snooze-cruise.png`
  - `assets/icons/multi-bluetool.png`

  To update one, replace the file with a new 512×512 PNG of the same name.
- [ ] **Apparel link.** Remove the Amazon line in the About section if the shirts are no longer listed.

## Deploy to GitHub Pages

1. Repo: `cjlarsen/tigerbomb.github.io`. Pushing to `main` publishes the site.
2. Go to **Settings → Pages**, set Source to *Deploy from a branch*, and choose `main` / root.
3. The `CNAME` file sets the custom domain to `tigerbomb.co`. Turn on **Enforce HTTPS** once the certificate is issued (this can take up to an hour after DNS resolves).
4. Optional: verify the domain under your GitHub account's **Settings → Pages → Verified domains** so no one else can claim it.

## DNS

Make these changes wherever DNS for `tigerbomb.co` is managed today (probably Squarespace Domains). Remove the existing Squarespace A, AAAA, and `www` CNAME records first.

| Type  | Host | Value                  |
|-------|------|------------------------|
| A     | @    | 185.199.108.153        |
| A     | @    | 185.199.109.153        |
| A     | @    | 185.199.110.153        |
| A     | @    | 185.199.111.153        |
| AAAA  | @    | 2606:50c0:8000::153    |
| AAAA  | @    | 2606:50c0:8001::153    |
| AAAA  | @    | 2606:50c0:8002::153    |
| AAAA  | @    | 2606:50c0:8003::153    |
| CNAME | www  | `cjlarsen.github.io` |

Leave any MX records for `info@tigerbomb.co` alone, so email keeps working.

After DNS switches over, add or update the Support and Privacy URLs in App Store Connect for each app:

- Support: `https://tigerbomb.co/support.html`
- Privacy: `https://tigerbomb.co/privacypolicy.html`

The privacy page is named `privacypolicy.html` on purpose. Existing App Store listings already link to `tigerbomb.co/privacypolicy.html` (Strength Coach, Multi BlueTool) and `www.tigerbomb.co/privacypolicy` (Snooze Cruise). GitHub Pages serves the same file for both forms and redirects `www` and `http` to `https://tigerbomb.co`, so none of those links break. Don't rename it.

Then cancel the Squarespace website plan. If the domain is registered through Squarespace, cancel only the site and keep the domain.
