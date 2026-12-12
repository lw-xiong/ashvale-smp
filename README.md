# Ashvale SMP — Website

Static marketing site for **Ashvale SMP**, a Java & Bedrock cross-play Minecraft survival server.

| | |
|---|---|
| **Live site** | https://senecca.net/ |
| **GitHub Pages** | https://lw-xiong.github.io/ashvale-smp/ |
| **Server address** | `mc.senecca.net` |
| **Store** | https://shop.senecca.net/ |
| **Stack** | Plain HTML + CSS + JavaScript, no build step, no dependencies |
| **Pages** | Single page (`site/index.html`), GitHub Pages ready |

![Ashvale SMP hero](assets/screenshots/hero.png)

---

## What this site is

A one-page landing site for a friend Minecraft server. It tells players what the server is, what hardware it runs on, how to join from Java or Bedrock, and what the community rules are — then gets out of the way.

Everything ships as static files. There is no bundler, no framework, no `package.json`, and no runtime backend. Open `site/index.html` and it works.

## Features

- **Hero with live server address** — one click copies `mc.senecca.net` to the clipboard, with a toast confirmation.
- **Java & Bedrock join guide** — tabbed three-step instructions for each edition.
- **Server stats** — daily players, community size, and 24/7 uptime, animated on scroll.
- **Feature sections** — curated Vanilla+ mods, cross-platform play, active community.
- **Hardware panel** — CPU, RAM, and server region.
- **Community rules** — five short rules, scannable.
- **Dynamic favicon** — generated at runtime by cropping the horizontal logo into a square 64×64 icon.
- **Scroll reveal, stat counters, 3D card tilt** — small vanilla JS effects, no library.
- **Responsive** — desktop, tablet, and mobile layouts, with a collapsible mobile menu.

## Screenshots

| Desktop — features | Desktop — how to join |
|---|---|
| ![Features](assets/screenshots/features.png) | ![How to join](assets/screenshots/join-and-rules.png) |

| Mobile | Full page |
|---|---|
| <img src="assets/screenshots/mobile-hero.png" alt="Mobile hero" width="260"> | <img src="assets/screenshots/full-page.png" alt="Full desktop page" width="520"> |

## Repository layout

```
.
├── site/index.html              # The entire site — markup, styles, and scripts
├── assets/
│   ├── img/                # Site images, served locally (no external CDN)
│   │   ├── logo.png            # Horizontal logo (nav + hero)
│   │   ├── logo-footer.png     # Horizontal logo (footer)
│   │   ├── showcase.png        # Cherry Grove community screenshot
│   │   ├── avatar-frozenflakes.png
│   │   └── avatar-Abraxos_MC.png
│   └── screenshots/        # Site captures used by this README
│       ├── hero.png
│       ├── full-page.png
│       ├── features.png
│       ├── join-and-rules.png
│       ├── mobile-hero.png
│       └── mobile-full.png
└── README.md
```

## Local development

Any static file server works. From the repository root:

```bash
python3 -m http.server 8000
# then open http://127.0.0.1:8000/site/
```

Opening `site/index.html` directly from disk also works. Only the auto-generated favicon needs an HTTP origin, because the browser blocks canvas pixel reads on `file://` URLs — the site falls back to the uncropped logo in that case.

To publish changes:

```bash
git add -A
git commit -m "Update site"
git push
```

GitHub Pages rebuilds automatically from the default branch.

## Deploying to GitHub Pages

1. Push this repository to GitHub.
2. **Settings → Pages → Source**: deploy from the `main` branch, the `/site` folder.
3. The site appears at `https://<owner>.github.io/<repo>/`.

## Credits

- **Server owner** — moxx (Ashvale SMP).
- **Website** — built by [Abraxos_MC](https://github.com/lw-xiong).
- Minecraft is a trademark of Mojang Studios. This project is not affiliated with or endorsed by Mojang or Microsoft.
