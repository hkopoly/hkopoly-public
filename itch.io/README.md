# itch.io page

What goes where on [hkopoly.itch.io/hkopoly](https://hkopoly.itch.io/hkopoly). Push this repo first, because the description loads its pictures from `images/` on the `main` branch.

## Edit game

| Field | Value |
|-------|-------|
| Short description | 免費香港版大富翁，玩玩吓朋友都變晒你租客。唔使下載、唔使註冊，一個人都玩得。 |
| Uploads | `hkopoly-itch.zip` (built locally, not in git), played in the browser |
| Description | Paste `desc.html` in the editor's HTML view |
| Cover image | `assets/cover.png` (630 x 500) |
| Screenshots | `assets/screenshot-1.png` to `screenshot-5.png`, in this order. Remove the old purple ones |

## Edit theme

| Setting | Value |
|---------|-------|
| Background | `#f2d9a6` |
| Background image | `assets/page-background.png`, centred |
| Content background (BG2) | `#fbf1dc`, fully opaque |
| Text | `#2a1c14` |
| Link | `#a3151f` |
| Button | `#c9202a` |
| Embed background image | `assets/embed-background.png` |
| Font | LXGW Marker Gothic if itch.io lists it, otherwise LXGW WenKai TC |

## Notes

- itch.io removes `display`, `font-size`, `font-weight`, `line-height`, `text-decoration` and one-sided borders from the description. Use only padding, margin, background, color, width and text-align.
- `index.html` and `street.svg` go in the zip. Rebuild it after changing either.
- Give a changed picture in `images/` a new file name if the old one stays cached.
