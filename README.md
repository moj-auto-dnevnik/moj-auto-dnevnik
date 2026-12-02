# Moj Auto Dnevnik — Official Website

A fully static, self-contained website for the Android and iOS application **Moj Auto Dnevnik**.

- Pure HTML5, CSS3, and vanilla JavaScript.
- No build step, no framework, no backend, no database.
- All assets (Inter fonts, app icon, promotional graphic, CSS, JS) are bundled locally inside `assets/`.
- Works fully offline — open `index.html` in any browser.

## Pages

- `index.html` — Home
- `privacy-policy.html` — Privacy Policy
- `terms-of-use.html` — Terms of Use
- `faq.html` — Frequently Asked Questions (with client-side search)
- `support.html` — Support
- `contact.html` — Contact
- `404.html` — Not-found page

## Local preview

Just open `index.html` in your browser. That's it.

For a proper local server (recommended so that relative paths behave the same as on hosting):

```bash
# Python 3
python3 -m http.server 8000

# Node
npx http-server -p 8000

# PHP
php -S localhost:8000
```

Then visit http://localhost:8000/

## Deploying

The site is a plain static folder. Any static host works:

- **GitHub Pages** — push the contents of `website/` to a branch (e.g. `main`) and enable Pages on that branch/root. The `404.html` file is served automatically for unknown paths.
- **Netlify** — drag-and-drop the `website/` folder into the Netlify dashboard, or connect a repo with `website/` as the publish directory.
- **Vercel** — import the repo and set `website/` as the output directory (Framework preset: *Other*).
- **Cloudflare Pages** — set build command empty, output directory `website/`.
- **Any web host** — upload the contents of `website/` via SFTP/FTP.

## Structure

```
website/
├── index.html
├── privacy-policy.html
├── terms-of-use.html
├── faq.html
├── support.html
├── contact.html
├── 404.html
├── robots.txt
├── sitemap.xml
├── README.md
├── LICENSE
└── assets/
    ├── css/
    │   ├── styles.css
    │   └── pages.css
    ├── js/
    │   ├── main.js
    │   └── faq.js
    ├── fonts/
    │   ├── inter-400.woff2
    │   ├── inter-500.woff2
    │   ├── inter-600.woff2
    │   ├── inter-700.woff2
    │   └── inter-800.woff2
    ├── icons/
    │   ├── icon-512.png
    │   ├── icon-192.png
    │   ├── favicon.png
    │   ├── favicon-32.png
    │   ├── favicon-16.png
    │   └── apple-touch-icon.png
    └── images/
        ├── feature-graphic.png
        └── feature-graphic@2x.png
```

## Contact

**Developer:** Moj Auto Dnevnik
**Email:** mojautodnevnik@gmail.com

## License

Website source code is released under the MIT License (see `LICENSE`).
The Moj Auto Dnevnik name, icon, and promotional graphic are trademarks/assets
of the application publisher and are used here for the official application website.

## Pred objavu — zamena privremene adrese

Sve SEO adrese (og:image, canonical, hreflang, sitemap.xml, robots.txt) koriste privremenu adresu `https://moj-auto-dnevnik.github.io/moj-auto-dnevnik`. Kad prava adresa bude poznata, zameni je jednom komandom iz foldera sajta:

```bash
grep -rl "moj-auto-dnevnik.github.io/moj-auto-dnevnik" . --include="*.html" --include="*.xml" --include="*.txt" | xargs sed -i "s|https://moj-auto-dnevnik.github.io/moj-auto-dnevnik|https://PRAVA-ADRESA|g"
```

Slika za deljenje linka: `assets/og-share.jpg` (1200×630).


## Website update — December 2, 2026 (v27)

Based on the publisher-supplied v26 ZIP dated November 26, 2026. Google Play price is 1,99 €; App Store price is 2,39 €, as supplied by the publisher. All six store buttons show the correct store-specific price, localized in Serbian Latin, English and German. Removed one-time purchase/no subscription/no ads promotional claims, the shared price, and outdated release labels; Wi-Fi capabilities remain documented without an old version heading. The purchase FAQ uses the separate prices and notes that the store confirms country-specific pricing. Public release remains Android 1.4 and iOS 1.4. Existing legal dates, policies, media, scripts and styling are preserved. Only index.html and README.md changed. The supplied v26 ZIP is the rollback. No mobile app changes, store-price changes or publication were performed.

Verification: all seven HTML pages reviewed in SR/EN/DE on desktop and phone layouts; store prices and links checked, image loading and gallery reviewed. The website is static: no package install, mobile build or server service is required. Physical devices, actual store checkout and store compliance are not certified by this website update.
