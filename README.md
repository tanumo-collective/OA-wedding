# Oliver & Angela — Wedding Invitation

Static site, migrated from the Cowork design project "MASTER - OA Invitation Website"
(page: *MASTER - Oliver & Angela Invitation*).

| File | What it is |
|---|---|
| `index.html` | The invitation page (Cowork design format, unchanged) |
| `support.js` | The small runtime that renders it (React now loaded from `vendor/` instead of unpkg) |
| `vendor/` | React 18.3.1, self-hosted (integrity-checked) |
| `assets/` | Web-compressed photos and monogram |

## Personal links
Each guest gets `https://<site>/?t=<their RSVP token>`. The page looks the party up and
saves RSVPs through the Google Apps Script set in `RSVP_ENDPOINT` inside `index.html`.

## Preview locally
    python3 -m http.server 8000   # then open http://localhost:8000/?t=<token>

## Deploy
GitHub → Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)`.
