# Security Policy

## Supported versions

Only the deployed site, the latest commit on `main`, is supported.

## Reporting a vulnerability

Do not open a public issue.

1. Use **Security → Report a vulnerability** on the
   [repository](https://github.com/AbuKaram01/abukaram01.github.io/security/advisories/new), or
2. email **abukaram01@proton.me**.

Include the URL, browser, reproduction steps and impact.

| Step | Target |
|------|--------|
| Acknowledgement | 7 days |
| Assessment and plan | 14 days |
| Coordinated disclosure | 90 days, sooner once a fix ships |

## Scope

**In scope:** the files in this repository (HTML, CSS, fonts, images), the
Content Security Policy, and every link on the page, for example one that
points somewhere it should not.

**Out of scope:**

* GitHub Pages and Codeberg Pages themselves. Report those to GitHub and
  Codeberg.
* The sites the page links to.
* Attacks that need an already-compromised browser or device.

## Security model

* **No JavaScript.** A Content Security Policy of `default-src 'none'`
  blocks scripts, frames, connections and objects. Only same-origin
  stylesheets, fonts and images load, plus `data:` images for the inline
  favicon. Inline styles are blocked too, so all styling lives in
  `assets/css/style.css`.
* **No third-party requests.** The font is self-hosted, the icons are
  inlined SVG and the images are local. Loading the page contacts no host
  but the one serving it.
* **No forms, no base tag.** `form-action 'none'` and `base-uri 'none'`
  rule out form hijacking and `<base>` injection.
* **No tracking.** The site sets no cookies, uses no storage and runs no
  analytics. The hosts may log requests under their own policies.
* **Safe external links.** Links that open a new tab carry
  `rel="noopener noreferrer"`. The Mastodon link also carries `rel="me"`
  for profile verification.
* **Nothing to build or depend on.** There is no package manager, build
  step or dependency, so there is no supply chain to compromise. The files
  in the repository are the files that are served (`.nojekyll` turns off
  Jekyll processing).
* **HTTPS.** Both hosts serve the site over HTTPS.

## Known limitations

* The policy is delivered in a `<meta>` tag because static hosting does
  not allow custom headers. Directives that only work as headers
  (`frame-ancestors`, `sandbox`, reporting) are unavailable, so another
  site can frame the page. It holds no sensitive action, so the impact is
  limited to visual deception.
* Response headers such as HSTS and `X-Frame-Options` are set by the
  hosting platforms, not by this repository.
* The contact email address is public on the page and can be harvested
  for spam.
* The same files are published on two hosts. The site is only as secure
  as the maintainer's GitHub and Codeberg accounts.

## Disclosure

Reporters are credited unless they ask otherwise. Good-faith research that
follows this policy is welcome.
