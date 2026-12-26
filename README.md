# Pathan

**A weekly frozen-food courier from Dhaka to Sylhet, run only when a batch is full.**

> **Concept project.** Pathan is a logistics concept, built as a working website with demo data. Numbers shown (for example "36 of 60 kg booked") are illustrative.

![Pathan home page](docs/home.webp)

## The idea

Families in Dhaka want to send home-cooked frozen food to Sylhet without paying for a half-empty van. Pathan solves it with batching:

- Orders collect into **one weekly run**
- A run is **confirmed only at 60% of van capacity**
- Customers are **charged only after confirmation**
- Booking closes **Thursday 10 PM**
- Only a **deposit** is taken, and only after confirmation
- Bilingual interface (Bangla and English)

![Booking form](docs/booking-form.webp)

## Supply chain concepts it demonstrates

- Batch consolidation and a minimum load factor
- Cold chain (frozen at -18 C in transit)
- Route-based pricing
- Demand-triggered dispatch instead of fixed schedules

## Pages

| Area | Pages |
|---|---|
| Customer | `index.html`, `book.html`, `track.html`, `pricing.html`, `how-it-works.html`, `about.html`, `contact.html`, `pathan-booking-tracker.html` |
| Merchants | `merchants.html`, `merchants-apply.html`, `merchants-rates.html` |
| Admin (demo data) | `admin/runs.html`, `admin/orders.html`, `admin/payments.html`, `admin/riders.html` |

## Tech

Plain HTML, CSS and JavaScript. No framework, no backend. All orders, payments, phone numbers and riders in the admin pages are demo data.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

**Live demo:** https://noob397-038.github.io/pathan-website/ (turn on GitHub Pages: Settings, Pages, Deploy from branch, `main` / root).

## Status

Concept and prototype. No courier service is operating.

## Author

Syed Hasibul Alam Siam. Supply chain management graduate focused on AI and automation. [Portfolio](https://noob397-038.github.io/Hasibul_Alam_Siam/)

&copy; 2026 Syed Hasibul Alam Siam
