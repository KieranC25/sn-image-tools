# ServiceNow Image Tools: agent guidance

This repository is a single-page image preparation tool for ServiceNow Knowledge Base articles. `index.html` contains the interface, the image processing and the Brandfetch calls; there is no server code. Keep the vanilla HTML/CSS/JavaScript structure and the no-build workflow. The README describes the features and KB0696767 presets.

## Development and deployment

- Open `index.html` directly to develop and test, brand search included. Run `npx wrangler pages dev .` only to test the `_headers` CSP.
- Never deploy the repository root (`wrangler.toml` points at `dist/`). Stage only `index.html` and `_headers` as the Pages output. This keeps repo docs and Git metadata off the public site.

## Behaviour to preserve

- Treat presets as maximum-width/maximum-height bounding boxes. Preserve aspect ratio; only pad to exact dimensions when the user selects that option. Keep the same preset behaviour in both columns.
- Keep KB inputs to JPG, PNG and GIF, sanitise output filenames to letters, numbers, hyphens and underscores, and warn before upscaling. The global paste handler must ignore text inputs and textareas.
- Use Pica for final resampling. Canvas is used to prepare and export images, not as the final resize algorithm. A GIF input is exported as PNG because Canvas cannot export GIF.
- Read current dimensions when a debounced resize executes, and rerun if inputs change during an active resize. Test wide and tall images and rapid dimension changes after image-processing edits.
- No server code and no API keys on the server. The page calls `https://api.brandfetch.io/v2` directly with the visitor's own key in an `Authorization: Bearer` header; the key never goes to the hosting site. Do not add a proxy, Pages Function, server-side key or environment variable.
- Brandfetch's API and CDN send `Access-Control-Allow-Origin: *`. Load logo images with `crossOrigin = 'anonymous'`, both the logo-variant thumbnails and the full-size image drawn to canvas, so the canvas is not tainted and cached copies stay CORS-usable.
- A 401 or 403 from Brandfetch means the key was rejected: show it in the key box status, not as a generic error. `/v2/search` answers without a valid key, so a bad key first fails at `/v2/brands`.
- Keep the CSP narrow: `connect-src` to `'self'` and `https://api.brandfetch.io`, `img-src` to the page and Brandfetch hosts.
- Put untrusted text into the DOM with `textContent`, not `innerHTML`. Keep SRI on the Pica CDN script; regenerate its hash when changing the script URL or version.
- Show Brandfetch's error message when a request fails, inserted as text.
- Keep `_headers` compatible with Pica's WASM loading. Verify the CSP in a browser after changing it.

## Documentation

Update this file when repo-specific commands or lasting rules change.
