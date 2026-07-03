# zekunwang website

Personal website for Zekun Wang — a single self-contained `index.html` (inline CSS/JS, no framework, no build step).

## Preview locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Structure

| Path | What it is |
|---|---|
| `index.html` | The whole site — markup, styles, and a small reveal-on-scroll script |
| `assets/zekun.jpg` | Hero portrait (Long Island City) |
| `assets/zekun-face.jpg` | Square head-and-shoulders crop (used as the social-preview image) |
| `assets/Zekun-Wang-Resume.pdf` | Wired to the Résumé links — overwrite to update |
| `favicon.svg` | Indigo→teal "ZW" tab icon |
| `drafts/` | Local-only design explorations (v1–v16), gitignored |

## Remaining placeholders

The two photos in the **Life** section still come from picsum.photos, marked with a
`<!-- PLACEHOLDER PHOTOS -->` comment in `index.html`. Drop real photos in `assets/`
(e.g. `assets/life-1.jpg`, ideally landscape ~900×600 or larger) and update the two `src`
attributes.

The hero photo is a 758×1024 screenshot; swapping in the original full-resolution photo
at the same path (`assets/zekun.jpg`) will make it crisper on Retina displays — no code
changes needed.

## Deploy (GitHub Pages)

```sh
git add -A && git commit -m "Personal website" && git push origin main
```

Then on GitHub: **Settings → Pages → Source: Deploy from a branch → `main` / (root)**.
The site will be served at `https://raccoonwang.github.io/zekunwangwebsite/`.
Any static host (Netlify, Vercel, Cloudflare Pages) works the same way — no build command.
