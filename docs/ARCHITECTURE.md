# ARCHITECTURE

Last verified: working tree on main on top of commit 51dd6a5, 2026-11-29 (uncommitted). Labels: VERIFIED (checked by command or browser run) / INFERENCE / UNKNOWN.

## Components and data flow
```mermaid
flowchart LR
  subgraph Browser
    HTML[index.html + CSP meta] --> CSS[css/style.css]
    HTML --> P[js/projects.js<br>window.PROJECTS]
    P --> R[js/render.js<br>safeUrl, cards, photo, alignProfile]
    HTML --> PL[js/player.js]
    R --> M[js/motion.js<br>reveals, tickers, tilt]
  end
  GH[(GitHub Pages<br>same origin)] --> HTML
  GF[(Google Fonts)] -. styles + fonts only .-> CSS
```

## Trust boundaries
- Same origin (`bigg-whale.github.io`): all scripts, styles, images, audio. Trusted.
- Google Fonts: the only external third party. Limited by the CSP to stylesheets and font files.
- `window.PROJECTS`: author-controlled data, still treated as untrusted when rendered (text via `textContent`, URLs via `safeUrl`).
- No inbound data: the code reads nothing from the URL, storage, cookies or the network.

## Data contract: `window.PROJECTS` (array, in `js/projects.js`)
| Field | Type | Semantics |
|---|---|---|
| `num` | string, optional | small label above the title |
| `title` | string | defaults to "Untitled" |
| `hook`, `blurb`, `role` | string, optional | text paragraphs |
| `images` | string[] | relative paths or http(s) URLs; unsafe entries dropped; `[]` shows a placeholder. Outside hosts are blocked by the CSP |
| `video` | string | if set, replaces the image strip; first image becomes the poster |
| `bullets`, `tags` | string[] | lists |
| `links` | object | key → URL; `play` ("Play in browser", local relative path such as `mygame/`), `itch` and `github` have labels, other keys use the key as label; empty or unsafe URLs render nothing |
| `page` | string, optional | local path from the site root to the project's detail page (e.g. `projects/mygame.html`); adds a same-tab "View project →" button and links the title |
| `featured` | boolean | homepage only: the first `true` entry gets the large two-box layout; ignored on `projects/` |

`#projects` attributes: `data-mode` = `home` (default) or `all`; `data-root` = prefix for local paths (`images`, `video`, `page`, `links.play`), `""` on the homepage, `"../"` under `projects/`. Full URLs and absolute paths are not prefixed.

Postconditions of `render.js`: in `all` mode one grid `<article>` per project; in `home` mode the first featured project (large), then at most `HOME_EXTRA` = 2 further projects in list order (class `project-grid-solo` when exactly one), then a `.all-projects` link to `projects/` labelled with the total count; `#games-title` ("The work" when more than one project, home mode only) and `[data-count="projects"]` (plus its label, plural when not 1) follow the list length; `safeUrl` returns `""` or an absolute `http:`/`https:` URL (`file:` only when the page is on `file:`).

## motion.js behaviour
Exits early, leaving the static page, when `prefers-reduced-motion: reduce` is set or `IntersectionObserver` / `requestAnimationFrame` is missing. Otherwise adds `html.js-motion`, then `html.hero-in` after two frames. Scroll reveals use one `IntersectionObserver` and unobserve after firing. Tickers are driven by a single rAF loop, and skip work when off-screen. Tilt is fine-pointer only.

## Non-functional notes
- No state, so no consistency model.
- Accessibility: split headings carry an `aria-label` with the full text (a `<br>` counts as a space); decorative strips are `aria-hidden`.
- Page weight: homepage about 0.3 MB of images; the 0.96 MB audio loads only on play (`preload="none"`).
