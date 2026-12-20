# QR Maker - No-Signup QR Code Generator

Generate a QR code for a link, text, a phone number or an email address in the browser. No sign-up, no tracking, nothing uploaded.

**[Live demo](https://rajankumarsaw.github.io/qr-code-generator/)**

![QR Maker screenshot](qr-code-generator.png)

## Features

- QR codes for a URL, plain text, a phone number (`tel:`) or an email address (`mailto:`)
- Custom foreground and background colours
- A logo in the centre of the code, with a size slider
- Size in pixels, quiet-zone margin and error-correction level (L, M, Q, H)
- Live preview, PNG download and a copyable data URL for embedding
- One static page that works offline

## Tech stack

- Plain HTML, CSS and JavaScript in a single `index.html`
- [qrious](https://github.com/neocotic/qrious) for QR generation
- No build step and nothing to install

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Author

**Rajan Kumar Saw** - B.Tech CSE (IoT), Government Engineering College Khagaria

- GitHub: [@rajankumarsaw](https://github.com/rajankumarsaw)
- LinkedIn: [rajankumarsaw](https://www.linkedin.com/in/rajankumarsaw)
- Portfolio: [rajankumarsaw.github.io/portfolio](https://rajankumarsaw.github.io/portfolio/)
