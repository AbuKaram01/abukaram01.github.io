# Architecture

A static link-in-bio page: two HTML files and one stylesheet. No
JavaScript, no build step and no dependencies, so the files in the
repository are exactly the files that are served.

## Structure

```mermaid
flowchart LR
    B["Browser"] --> H["index.html · 404.html"]
    H --> C["assets/css/style.css"]
    H --> I["assets/img/"]
    C --> F["assets/fonts/ — Inter 400, 700"]
```

```
.
├── index.html       The page: profile header and link cards
├── 404.html         Not-found page; same styles, root-relative paths
├── .nojekyll        Serve files as they are; skip Jekyll
├── LICENSE
├── README.md
├── SECURITY.md
├── ARCHITECTURE.md
├── Notice/          Licenses of the font and the icons
└── assets/
    ├── css/style.css   Design tokens, layout, light and dark themes
    ├── fonts/          Inter Regular and Bold, self-hosted (WOFF2)
    └── img/            avatar.webp and .jpg, og-image.jpg,
                        apple-touch-icon.png, icon-512.png
```

`icon-512.png` is not referenced by either page.

## Pages

**`index.html`**

* **Head:** the Content Security Policy, title and description, canonical
  URL, Open Graph and Twitter card tags for link previews, a `theme-color`
  per color scheme, a `data:` favicon and the touch icon.
* **Icon sprite:** the GitHub, envelope and arrow icons are defined once
  as `<symbol>` and reused through `<use>`.
* **Profile header:** avatar, name, handle, tagline and two quick icons
  (GitHub, email).
* **Link list:** one card each for GitHub, Mastodon, Pixelfed and email.

**`404.html`** has the same policy and styles, `noindex`, and one card back
to the home page. It loads assets by root-relative path because a 404 can
be served from any URL depth.

## Design decisions

* **No JavaScript.** There is nothing to execute, break or exploit, and
  the policy `default-src 'none'` enforces it.
* **No third-party requests.** Self-hosted font, inlined SVG icons, local
  images. The page does not depend on any CDN being up.
* **Fast first paint.** WebP with a JPEG fallback through `<picture>`;
  the avatar has `fetchpriority="high"` and explicit dimensions, which
  avoids layout shift; fonts use `font-display: swap` over a system
  fallback stack.
* **Theming without script.** Colors are CSS custom properties. The dark
  theme follows `prefers-color-scheme`, with no toggle.
* **Accessible by default.** Landmarks (`main`, `header`, labelled `nav`),
  decorative SVGs hidden from assistive technology, visible
  `:focus-visible` outlines, and `prefers-reduced-motion` support.
* **One column, mobile first.** The content is capped at 28rem and
  centered with flexbox; `100dvh` accounts for collapsing mobile address
  bars.
* **All styling in one file.** The policy blocks inline styles, so every
  rule lives in `style.css`.

## Hosting

The same files are published in two places.

| Host | Source | Address |
|------|--------|---------|
| GitHub Pages | `origin`: `AbuKaram01/abukaram01.github.io`, branch `main` | `abukaram01.github.io` |
| Codeberg Pages | `codeberg`: `AbuKaram01/pages`, branch `main` | `abukaram01.codeberg.page` |

Publishing is a `git push` to both remotes. The canonical URL points at
the Codeberg address so search engines treat the two copies as one page.

## Changing the page

To add a link, copy one `link-card` anchor in `index.html`, reuse an icon
`<symbol>` or add one, and give the icon chip a color in `style.css`.
