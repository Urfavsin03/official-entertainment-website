# officialentertainment.co design

Read this before changing any page. Each page carries the same tokens in its
`:root`; keep them identical across index.html, books.html and services.html.

## Look

- Dark, quiet, grown. A record label's site, not a SaaS landing page.
- The artwork (Built From Nothing poster, book covers, comic recap) is the
  loud part. Everything around it stays calm.

## Colors

| Token | Value | Use |
| --- | --- | --- |
| `--bg` | #0b0d0b | page |
| `--surface` | #121512 | cards |
| `--line` | rgba(236,240,232,.09) | borders |
| `--text` / `--text-2` / `--muted` | #eef0ea / #b6bcb2 / #868d83 | text |
| `--accent` | #9bff4d | main buttons and links, sparingly |
| `--gold` | #d4b45b | prices only |

## Type

- System sans, 16px / 1.55 body. Monospace only for small details like prices.
- Weights 400 to 600. h1 is the only big text; h2 24 to 30px.
- Normal case everywhere. No tracked all-caps labels, no "01 /" numbering.

## Shapes

- Radius 12px on cards and images, 4px on small chips.
- One column on phones, 16px side gutter, no sideways scroll.

## Never

- Gradients, glows, glass blur, floating blobs.
- A second accent color.
- Emoji, exclamation marks, hype words ("revolutionary", "unleash").
- Buttons that don't say where they go. Write "Get it on Gumroad", not "Explore".
- Changing a price, link or fact without checking the source (`config/` in
  Official-ai-host, the Gumroad/Stripe page, the store listing).
