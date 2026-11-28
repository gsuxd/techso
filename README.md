# TECHSO — landing page

Static marketing site for **TECHSO, C.A.**, a Venezuelan oil-industry services company: maintenance, construction and specialised-personnel outsourcing for refineries and upstream operations. Founded in 2005 in Puerto La Cruz, with more than 500 specialised workers and projects delivered at Amuay-Cardón (Venezuela), Refinería Isla (Curazao) and Refinería de Cartagena (Colombia).

> **Live site:** `‹add the production URL here›`
> The site itself is in **Spanish** — that is its real audience (refineries and upstream operators in Venezuela). This README is in English.

---

## What the site does

A single-page corporate landing page with seven sections:

| Section | Content |
|---|---|
| **Hero** | Positioning statement, "21 años de trayectoria", primary CTA |
| **Reseña Histórica** | Company history since 2005, footprint, headcount |
| **Lo que hacemos** | The two service lines — maintenance & construction, and personnel outsourcing |
| **Proyectos** | Three flagship references, one per refinery |
| **Trayectoria reciente** | Six recent project entries |
| **A pie de obra** | On-site photo gallery |
| **Contacto** | Corporate contact block and an email CTA |

---

## Why it is a single HTML file

This is a deliberate decision, not a prototype that was never finished.

- **No build step.** The site is uploaded as-is. There is no toolchain to keep alive, no `node_modules` to rot, and no CI to babysit. For a marketing page that changes a few times a year, that is the whole maintenance budget — and it is zero.
- **Tailwind via CDN.** For a single page, the utility CSS is a one-off load cost, and it keeps the deploy a file copy rather than a pipeline.
- **No client-side framework.** The page is server-rendered HTML with no JavaScript application layer, so it stays fast on the mobile connections that most of this audience actually uses.
- **Responsive by construction.** Tailwind's breakpoints handle the two-column layouts collapsing to one on small screens, rather than hand-written media queries per section.

```
techso/
├── index.html      # the entire site — 208 lines
└── image/
    ├── banner.jpeg
    ├── logo.png
    └── landing/    # hero, history, projects, gallery
```

---

## Stack

| | |
|---|---|
| Markup | Semantic HTML5 |
| Styling | Tailwind CSS (CDN) |
| Scripts | None — the page is static |
| Contact | `mailto:` CTA with a pre-filled subject and body |
| Assets | Flat image folder served from the same origin |

---

## Deploying

The site is static, so deploying is copying the folder:

```bash
# any static host: S3 + CloudFront, Netlify, Cloudflare Pages, or plain nginx
rsync -av --delete ./ user@host:/var/www/techso/
```

There is nothing to build and nothing to configure on the server beyond pointing the document root at the folder.

---

## Notes

- This repository is the source of a client site. The client owns the content, the brand and the imagery.
- `image/` holds photography of the company's facilities, equipment and on-site work. Check with the client before making those assets public outside the site they already appear on.
- The contact address in the page is a personal Gmail (`jrsotogo11@gmail.com`). On a corporate site for an oil-industry client, a personal inbox in the CTA is both a professional smell and an exposure for whoever owns it — worth moving to a role address (`contacto@…`) before this is public.
