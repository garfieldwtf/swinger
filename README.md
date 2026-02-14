# Swinger — Single-file API Explorer

Swinger is a beautiful, client-side, single-file Swagger-like API explorer. Drop the HTML file in a browser to quickly test APIs, demo endpoints, or embed into static sites — no build step required.

Github Pages: https://garfieldwtf.github.io/swinger/swinger.html
---

## Features

- Single self-contained HTML file (no build or dependencies)  
- Sidebar with sample endpoints and quick selection  
- Request editor for method, base URL, path, query params, headers, and JSON body  
- Send requests (GET, POST, PUT, PATCH, DELETE) using fetch (CORS applies)  
- Pretty response viewer with status badge, response headers, formatted JSON and lightweight syntax highlighting  
- Keyboard shortcut: Ctrl/Cmd + Enter to send  
- Dark, modern, responsive UI and customizable via CSS variables

---

## Included

- swinger.html — the full single-file app (open in your browser)

---

## Quick Start

1. Clone or download this repository.
2. Open `swinger.html` in your browser (double-click or open via File → Open).
3. Edit the Base URL, select an endpoint from the sidebar or enter your own path, adjust headers/body, and click **Send** (or press Ctrl/Cmd + Enter).

---

## Default Behavior

- The app includes a default header entry: **Content-Type: application/json**.  
- If no Content-Type header is provided, the app ensures `Content-Type: application/json` is set when sending a JSON body.  
- Requests are performed from the browser — standard CORS and network restrictions apply.

---

## Customize

- Sample endpoints: edit the `sampleEndpoints` array in `swinger.html`.  
- Default Base URL: change the value of the `baseUrl` input element in the HTML.  
- Default headers: edit the initial header KV row in the `headerList` section.  
- Styling: tweak CSS variables at the top of the embedded stylesheet (colors, radius, sidebar width).

---

## Security & Privacy

- Swinger runs entirely client-side in your browser. No data is sent to external services by the app itself.  
- When you send requests, those requests go to the target API from your browser — follow your organization’s security/CORS policies.

---

## License

MIT — see LICENSE (or treat this file as MIT)  

---

## Acknowledgements

Inspired by Swagger / Swagger UI for a compact, single-file developer UX.
