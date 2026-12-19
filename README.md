# AbuKaram01 — Personal Link-in-Bio Page

A lightweight, dependency-free alternative to Linktree. No JavaScript, no trackers, no ads — just a static page whose code and content I fully own and control.

**Live sites:**
* [GitHub Pages](https://abukaram01.github.io)
* [Codeberg Pages](https://abukaram01.codeberg.page)

---

## Why this exists

I used to point people to a Linktree. It worked, but it meant my front door — the one link I hand out everywhere — was sitting behind a company whose free-tier limits, pricing, and policies I don't control and can't predict.

So I replaced it with a page whose code and content I own outright: a plain static site, hosted on [GitHub Pages](https://pages.github.com) and [Codeberg Pages](https://codeberg.org), that I can edit, move, or rebuild at any time without asking anyone's permission.

---

## What "dependency-free" actually means here

It's not just about not using Linktree. The page is built so it doesn't quietly depend on third-party services when it loads:

- **Zero external dependencies** — the icons are inlined SVGs and the font is self-hosted in this repo. No Google Fonts, no Font Awesome CDN. If any third-party CDN or font service went down tomorrow, this page wouldn't notice.
- **Zero JavaScript** — nothing to execute, nothing to break, nothing to exploit.
- **Optimized assets** — the profile photo is served as compressed WebP/JPEG (roughly 10x smaller than the original), so the page stays fast without relying on an image CDN.
- **Verified links** — the Mastodon link uses `rel="me"` so it appears as a verified link on my Mastodon profile.

---

## Project structure

```
.
├── .nojekyll
├── 404.html
├── index.html
├── LICENSE
├── README.md
└── assets/
    ├── css/
    │   └── style.css
    ├── fonts/
    │   ├── inter-400.woff2
    │   └── inter-700.woff2
    └── img/
        ├── apple-touch-icon.png
        ├── avatar.jpg
        ├── avatar.webp
        └── og-image.jpg
```

---

## License

[MIT](LICENSE) — feel free to fork this as a starting point for your own independent link-in-bio page.
