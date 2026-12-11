# Gritloom

Keep your trading day in view. A simple record book for Ghana's traders and artisans.

| Path | What it is |
|---|---|
| `index.html` | Landing page |
| `app/` | The Gritloom app (data stays in the phone's browser storage) |
| `restock/` | Trustline Procurement restock order page (opens WhatsApp) |
| `register/` | Register interest form (sends by WhatsApp or email, stores nothing) |
| `contact/` | Contact page: WhatsApp, call, email, message form |
| `privacy/` | Plain-language privacy notice |
| `assets/` | Shared style for the simple pages |

Plain HTML, CSS and JavaScript. No build step. To try it locally, run
`python3 -m http.server` in this folder and open http://localhost:8000.

Gritloom does not hold, move, process or verify money.
