# DSCR Pro

> The DSCR calculator real estate investors actually use.

Plug in 4 numbers. Get a bank-ready DSCR. Compare 3 financing scenarios. Walk into the lender's office with confidence.

[**Live Demo →**](https://princepius.github.io/dscrpro/) · [Report Bug](https://github.com/princepius/dscrpro/issues) · [Request Feature](https://github.com/princepius/dscrpro/issues)

![Status](https://img.shields.io/badge/status-MVP-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Stack](https://img.shields.io/badge/stack-vanilla%20HTML%20%2B%20Tailwind-purple)

## What it does

Calculate Debt Service Coverage Ratio in 30 seconds. Compare scenarios. Bank-ready report.

## Features

- Lightning-fast: results in seconds, not minutes
- Glassmorphism UI: modern, premium feel
- Mobile-responsive: works on phone, tablet, laptop
- Self-contained: zero build step, drop in any static host
- Free tier: usable without signup

## Tech stack

- **Frontend:** Vanilla HTML + Tailwind CSS (CDN) + Inter / JetBrains Mono fonts
- **Backend:** TBD — candidates: Next.js + Vercel, Lovable, or Supabase
- **Hosting:** GitHub Pages (current) → Vercel (production)
- **Payments:** Stripe (planned)

## Roadmap

- [ ] Backend API (auth, data persistence, payment)
- [ ] Stripe Checkout integration
- [ ] Real data integrations (bank feeds, resume parsing, etc.)
- [ ] Mobile app (PWA → React Native)
- [ ] Public launch + SEO landing pages
- [ ] First $1K MRR

## Running locally

```bash
git clone https://github.com/princepius/dscrpro.git
cd dscrpro
open index.html    # macOS
xdg-open index.html # Linux
start index.html   # Windows
```

That's it. No build, no install, no dependencies. Just a single HTML file with Tailwind via CDN.

## Contributing

PRs welcome. For major changes, open an issue first to discuss what you'd change.

## License

[MIT](LICENSE) © 2025 princepius
