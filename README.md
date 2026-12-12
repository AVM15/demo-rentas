# Equipment rental system + website

For businesses that rent, sell and repair equipment (construction machinery, tools, event gear): know what is available, what is out, when it comes back — from your phone. The screenshots show a fictional company, "Maquinaria Ejemplo", with invented data.

![Today dashboard](docs/03-today-dashboard.png)

## What it solves
Rental shops run on notebooks and WhatsApp: nobody knows for sure which unit is out, who owes a return, or what is in the workshop. This system keeps one source of truth and gives the business a public website that sells for it.

## Features
- **Inventory** with photos, status (available / rented / in repair / sold) and day / week / month prices
- **Rentals**: check-out, expected return, deposit, extensions and check-in inspection; no double-booking of the same unit
- Sales and **repair orders**
- **Digital work order** with signature and **PDF**, numbered per business and linked to the rental or repair
- **Photo of a paper note → AI drafts the order, a person confirms**: a vision model (local or cloud) reads the note and proposes the data; nothing is saved until someone reviews it
- "Today" dashboard: rentals due today or tomorrow, overdue returns (with a WhatsApp reminder link), units in repair
- **Installable mobile app (PWA)**
- Import inventory from Excel / CSV
- **Public website**: catalog, item pages, "Quote on WhatsApp" button, local SEO; branded with the business's colors and logo; only data marked as public is shown
- English / Spanish interface

## Screenshots
| | |
|---|---|
| ![Inventory](docs/04-inventory.png) | ![Rentals](docs/05-rentals.png) |
| ![Public website](docs/01-website-home.png) | ![Equipment page](docs/02-website-equipment-page.png) |
| ![Digital work order](docs/08-work-order-detail.png) | ![Work order PDF](docs/09-work-order-pdf.png) |

On a phone (the owner's panel and the public site):

<img src="docs/06-mobile-today.png" width="240" alt="Mobile dashboard"> <img src="docs/07-mobile-website.png" width="240" alt="Mobile website">

*The public website and the printed work order are shown for a Spanish-speaking client (a different demo brand): that is what the rental shop's own customers see. The owner's panel, shown here in English, can be switched between English and Spanish. Each client gets only the modules they need.*

## Built-in quality
- 2FA login, per-business data isolation (PostgreSQL Row Level Security), audit log
- Photos are validated by content and stripped of EXIF/location data
- Automated tests, linting, type checks and security scan
- Docker deployment with automatic HTTPS

## Stack
Python · FastAPI · PostgreSQL · Next.js · TypeScript · PWA · Docker

> The source code is private; a live demo is available on request. Demo video: coming soon.

🇲🇽 *Sistema de rentas de equipo con página web, orden de trabajo digital y app en el teléfono.*
