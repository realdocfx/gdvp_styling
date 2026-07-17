# gdvp_styling

**The single source of truth for GDVP's Netscape / NCSA-Mosaic visual identity.**

`#c0c0c0` Win95 chrome, `#fff/#808080/#404040` outset/inset bevels, Times New
Roman body, Courier New mono, classic blue/violet/red links, navy code, and
phosphor-green accents — defined here once and consumed by every surface in the
organisation.

## Files

| File | Purpose | Consumed by |
|------|---------|-------------|
| `tokens.css` | The palette + type + bevel primitives (`:root` custom properties). Load **first**. | everything |
| `mosaic.css` | Component library for HTML surfaces — `.card`, `.btn`, `.appbar`/`.subnav` (admin nav), `.dash-*` (dashboard shell), tables, the manual + rendered-markdown skins. | license server templates |
| `mkdocs-skin.css` | `.md-typeset` overlay for the MkDocs Material Knowledge Base and the CMS live-preview pane. Load **after** Material. | Knowledge Base build, CMS SPA |

Every file is plain, self-contained CSS — no build step, no preprocessor.

## How it is consumed

- **License server** (`gdvp-server-web`): mounted at `/styling` and linked from
  `base.html` (`tokens.css` + `mosaic.css`).
- **CMS SPA** (`gdvp-cms-web`): imported by `main.tsx` (`tokens.css` +
  `mkdocs-skin.css`); its Win95 atoms read the token custom properties.
- **Knowledge Base** (MkDocs): `tokens.css` + `mkdocs-skin.css` copied into the
  site's `stylesheets/` and listed in `mkdocs.yml` `extra_css`.

It is vendored into consumers as a **git submodule** so the pinned commit is
explicit and updates are reviewed like any other dependency bump.

## Editing rules

- Change **colours/type/bevels in `tokens.css` only** — never hard-code a hex in
  a consuming repo. If you need a new colour, add a token here first.
- Keep it **light-only and square** (`--radius: 0`): the aesthetic is 1994, not
  2014. No rounded corners, no dark mode, no web fonts.
