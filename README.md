# Free Invoice Generator — single HTML file, no signup, no server

A free, open-source **invoice generator** that runs entirely in your browser. Fill in the form, press **Download PDF**, done. No account, no backend, no tracking — your invoice data never leaves your device.

**Live demo (this repo, GitHub Pages):** https://salmuhairi27.github.io/free-invoice-generator/

**Use it online:** [Clerkwise free invoice generator](https://revenue-engine.s-almuhairi27.workers.dev/?ref=github) — the hosted version also includes a [quote & estimate generator](https://revenue-engine.s-almuhairi27.workers.dev/quote?ref=github), a [receipt generator](https://revenue-engine.s-almuhairi27.workers.dev/receipt?ref=github) and a free invoice & expense tracker for Excel / Google Sheets.

## Features

- Line items with quantity × rate, automatic subtotal, tax % and total
- 8 currencies: USD, EUR, GBP, AED, SAR, INR, CAD, AUD (formatted with `Intl.NumberFormat`)
- Live preview that prints as a clean, watermark-free PDF (browser "Save as PDF")
- Draft auto-saved in your browser's `localStorage` (when served over http/https); **Clear** removes it
- One self-contained `index.html`: no build step, no dependencies, no external requests
- Works offline once opened; mobile-friendly layout

## Run it yourself

1. Download [`index.html`](index.html) (or clone this repo).
2. Open it in any modern browser. That's it.

To host it, upload `index.html` to any static host (GitHub Pages, Cloudflare Pages, Netlify, your own server).

## How to write a good invoice

Include your details and the client's, a unique invoice number, invoice and due dates, itemised lines, tax if applicable, the total due and how to pay you. A full walkthrough: [How to write an invoice](https://revenue-engine.s-almuhairi27.workers.dev/how-to-write-an-invoice?ref=github). Related guides: [invoice template for freelancers](https://revenue-engine.s-almuhairi27.workers.dev/invoice-template-freelancers?ref=github), [quote vs invoice](https://revenue-engine.s-almuhairi27.workers.dev/quote-vs-invoice?ref=github), [receipt vs invoice](https://revenue-engine.s-almuhairi27.workers.dev/receipt-vs-invoice?ref=github).

## Privacy

The page makes no network requests. Nothing you type is uploaded anywhere.

## Disclaimer

General-purpose tool, not tax or legal advice. If you are registered for VAT/GST, check which fields your country requires on a tax invoice.

## License

[MIT](LICENSE) © Clerkwise
