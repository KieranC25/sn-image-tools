# ServiceNow Image Tools

A browser-based tool for preparing images for ServiceNow Knowledge Base articles. Resize your own images or fetch high-quality brand logos - all processing happens client-side, so your images never leave your browser.

## Features

### Image Resizer
Upload and resize images to meet ServiceNow KB requirements (KB0696767):
- **Multiple input methods** - drag & drop, paste from clipboard (Ctrl/Cmd+V), or click to upload
- **ServiceNow presets** - Thumbnail (150×150), Medium (300×200), Large (600×600), Portal (840px), Legacy (960px)
- **Aspect ratio preserved** - images fit within presets without stretching
- **Pad to exact size** - optionally letterbox with auto-detected or custom background color
- **High-quality output** - Lanczos3 resampling via Pica library
- **Format compliance** - JPG, PNG, GIF only (as required by ServiceNow)
- **Filename sanitization** - auto-removes invalid characters
- **Upscale warnings** - alerts when enlarging images (not recommended)

### Brand Logo Fetcher
Search and download high-quality brand logos via the Brandfetch API:
- Search by brand name or domain
- Multiple logo variants (icon, logo, symbol)
- Light and dark theme options
- Same resize presets and export options as manual upload

### Export Options
- Download individual files
- Copy to clipboard
- Batch export to multiple sizes

## Quick Start

Open `index.html` in your browser. No build step, server or install is needed.

### Brand logo search
Brand search uses your own Brandfetch API key.

1. Get a free API key at [developers.brandfetch.com](https://developers.brandfetch.com)
2. Paste it into the "Brandfetch API Key" box

The key is saved in your browser's localStorage. The page sends it directly to Brandfetch's API; it never passes through the site that hosts the page.

## Tech Stack

| Component | Technology |
|-----------|------------|
| Frontend | Vanilla HTML/CSS/JavaScript, no build |
| Image Processing | [Pica](https://github.com/nodeca/pica) (Lanczos3 resampling) |
| Brand Logos | [Brandfetch API](https://brandfetch.com/developers), called from the browser |
| Hosting | Any static host; `_headers` is in Cloudflare Pages format |

## Project Structure

```
/
├── index.html              # Main application (single-page app)
├── _headers                # Security headers (CSP, etc.) for Cloudflare Pages
├── wrangler.toml           # Cloudflare Pages config
├── AGENTS.md               # Agent and contributor guidance
└── LICENSE                 # MIT licence
```

## Deployment

The site is static: publish `index.html` and `_headers`, not the repository root, so docs and Git metadata stay off the site. For Cloudflare Pages:

```bash
mkdir -p dist
cp index.html _headers dist/
npx wrangler pages deploy dist --project-name <your-pages-project>
```

No server code, environment variables or secrets are needed.

## Security

- **Privacy first** - All image processing happens in the browser; your images are never uploaded
- **No server-side keys or server code** - Brand search uses the visitor's own Brandfetch key, kept in their browser's localStorage and sent only to Brandfetch's API
- **Content Security Policy** - Network calls are limited to the site itself and Brandfetch's API, and images to the site, `data:`/`blob:` URLs and Brandfetch's hosts. Scripts may come from the page and unpkg.com (where Pica is loaded, pinned by an SRI hash). Inline script is allowed because the app is a single HTML file, and `wasm-unsafe-eval` (not `unsafe-eval`) is allowed for Pica's WebAssembly
- **Subresource Integrity** - The Pica CDN script is verified with an SRI hash
- **Safe DOM updates** - Text from the API is inserted with `textContent`, never as HTML
- **Input validation** - Strict allowlists for file types and filenames
- **Minimal storage** - The only stored value is your Brandfetch key in localStorage; the page sets no cookies and includes no analytics

## License

MIT. See [LICENSE](LICENSE).

## Contributing

Contributions welcome! Please read the existing code style and test your changes locally before submitting a PR.
