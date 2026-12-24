<div align="center">

# GymSlip

### Free gym fee slip & receipt generator

**Create a professional gym receipt in seconds. No signup. No server. Works offline.**

[![License: MIT](https://img.shields.io/badge/license-MIT-2B7FFF.svg)](LICENSE)
[![No dependencies](https://img.shields.io/badge/dependencies-0-059669.svg)](#)
[![Works offline](https://img.shields.io/badge/works-offline-0B0F19.svg)](#)

**🌐 Live tool:** <https://sarfaraz-ahmad-sa.github.io/gymslip/>  
**💻 Source:** <https://github.com/sarfaraz-ahmad-sa/gymslip>

*Made by [Sarfarazahmad](https://github.com/sarfaraz-ahmad-sa)*

</div>

## What is GymSlip?

GymSlip is a tiny, zero-dependency web tool for gyms, fitness studios and personal trainers who want to hand a clean, professional fee receipt to a member without buying billing software.

Fill the form on the left, watch the receipt build live on the right, then **Print** or **Save as PDF**.

![GymSlip screenshot](screenshot.png)

## Features

- **Live preview** — every field updates the A4 receipt instantly
- **Automatic maths** — subtotal, discount, total payable, amount paid and remaining balance
- **Amount in words** — Indian/Pakistani numbering (Thousand, Lakh, Crore) including paisa
- **Status stamp** — PAID / PARTIALLY PAID / UNPAID derived from the actual amounts
- **Flexible charges** — membership fee, admission fee, personal training and a custom "other" charge
- **Gym profile** — name, tagline, phone, email, address, registration / NTN and currency symbol (Rs, $, ₹, AED, SAR…)
- **Member block** — ID, phone, plan, assigned trainer, joining date and billing period
- **Terms & notes** — custom text for each gym
- **Print / Save PDF** — clean A4 print stylesheet; browsers hide everything else automatically
- **Copy summary** — copy a WhatsApp-friendly text summary in one click
- **Private by design** — 100% client-side: no account, no analytics, no network calls, member data never leaves the browser
- **Works offline** — one HTML file; save it to your home screen or run it from a USB stick
- **Mobile friendly** — full form + live preview on phones as well

## Quick start

No build step, no dependencies.

```bash
git clone https://github.com/sarfaraz-ahmad-sa/gymslip.git
cd gymslip
# just open index.html in any modern browser
open index.html
```

To serve it locally over HTTP:

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

## How to use it in your gym

1. Open the live page at the reception desk (phone, tablet or PC).
2. Click **Load sample** to see how it looks, then **Clear** and type your own gym + member details.
3. Each new member gets a new receipt number (e.g. `GS-0001`, `GS-0002`, …).
4. Click **Print / Save PDF**:
   - printer → a printed slip for the member
   - *Save as PDF* → send the file on WhatsApp or email
5. For a fully paid receipt leave **Amount paid now** blank; for a partial payment type the amount received and the status changes to *Partially paid* with the balance due clearly shown.

> **Tip:** Chrome / Edge / Safari's *Print → Save as PDF* gives the cleanest PDF. Enable "Background graphics" only if your browser does not already print coloured status pills.

## Tech

- Pure HTML + CSS + vanilla JavaScript — no frameworks, no libraries, no CDN
- System font stack (`Inter` if installed, otherwise native UI fonts)
- `@media print` A4 layout with 10 mm page margin
- All calculations use integer cents-safe rounding for display (`toLocaleString`)

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: UI, receipt template, print CSS and JavaScript |
| `favicon.svg` | App icon |
| `screenshot.png` | Preview used in this README and the social card |
| `og-card.png` | 1200×630 social share card |
| `LICENSE` | MIT licence |

## Customisation

- **Look:** colours live in CSS variables at the top of `index.html` and per-accent classes on `.paper` (`accent-blue`, `accent-teal`, `accent-violet`, `accent-amber`).
- **Texts:** edit `SAMPLE` at the top of the script, the receipt template in `.paper`, or just change fields in the UI.
- **New charge line:** add an input in the *Amounts* group and push another item inside `render()`.

## Need something more?

GymSlip is free forever. If you need your **own logo/branding**, **monthly fee tracking**, member records, automated WhatsApp reminders or a complete gym management system, custom software can be built for your gym.

Open an issue on GitHub or reach out to [Sarfarazahmad](https://github.com/sarfaraz-ahmad-sa).

## Credits

- Designed and built by **Sarfarazahmad** — © 2026 Sarfarazahmad
- Released under the [MIT License](LICENSE) — please keep this notice so the credit travels with the code.

<div align="center"><sub>Free tool by Sarfarazahmad · If GymSlip saved you time, share it with another gym owner.</sub></div>
