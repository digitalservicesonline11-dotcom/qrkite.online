# QRKite (`qrkite.online`)

**Live Website:** [https://qrkite.online](https://qrkite.online)

QRKite is a fast, web-based QR code generation platform and educational resource hub. Built as a lightweight static frontend powered by React, it offers instant QR code creation alongside dedicated tools for restaurant menus, Wi-Fi sharing, and over 20 in-depth guides on QR code best practices.

---

## Key Features

- **Core QR Code Generator (`index.html`):** Create custom QR codes with styling templates, color schemes, and logo support.
- **Dedicated Specialized Generators:**
  - **Menu QR Code Generator (`menu-qr-code-generator.html`):** Tailored for restaurants, cafes, and hospitality businesses.
  - **Wi-Fi QR Code Generator (`wifi-qr-code-generator.html`):** Generate scannable network credentials and printable Wi-Fi cards for guests or Airbnb rentals.
- **QR Blog & Resource Hub (`qrblog.html` & `articles/`):** 20+ comprehensive guides covering print sizing, error correction, static vs. dynamic QR codes, vCards, security, and design tips.
- **SEO & AI-Agent Ready:** Includes `sitemap.xml`, `robots.txt`, `llms.txt`, and an MCP server card (`.well-known/mcp/server-card.json`) for search engine and LLM discoverability.

---

## Project Structure

```text
public_html/
├── index.html                      # Main QR code generator landing page
├── menu-qr-code-generator.html     # Restaurant menu QR tool
├── wifi-qr-code-generator.html     # Wi-Fi network QR tool
├── qrblog.html                     # Blog index page
├── about.html                      # About QRKite
├── privacy.html                    # Privacy Policy
├── terms.html                      # Terms of Service
├── cookies.html                    # Cookie Policy
├── 404.html                        # Custom 404 error page
├── .htaccess                       # Apache server configuration & routing rules
├── robots.txt                      # Search crawler directives
├── sitemap.xml                     # XML sitemap
├── llms.txt                        # LLM-friendly site documentation
├── ads.txt                         # Authorized digital sellers file
├── assets/                         # Bundled JS (React, Framer Motion, QR libs) & CSS
├── articles/                       # 20+ HTML guides and tutorial screenshots
└── .well-known/
    ├── security.txt                # Security contact policy
    └── mcp/
        └── server-card.json        # Model Context Protocol metadata
```

---

## Tech Stack

- **Frontend:** React, Framer Motion, HTML5, CSS3
- **QR Engine:** Client-side QR code rendering (`vendor-qrcode`)
- **Hosting:** Static web hosting with Apache `.htaccess` support

---

## Deployment

This repository contains the production-ready static build inside `public_html/`:

1. Upload the contents of `public_html/` directly to the web root of your hosting provider (ensure hidden files like `.htaccess` and `.well-known/` are included).
2. Verify that HTTPS is enforced and clean URLs/redirects defined in `.htaccess` are active on [qrkite.online](https://qrkite.online).
