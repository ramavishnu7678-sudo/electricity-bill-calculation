# ⚡ Electricity Bill Calculator

A modern, responsive electricity bill calculator built with plain **HTML, CSS and JavaScript**. There is no backend, no database and no libraries. Enter your own rate and units (or meter readings), and get a full breakdown, a printable receipt and a downloadable PDF.

## Features

- Bill from **units consumed** or from **previous and current meter readings**
- **Custom rate per unit** (flat rate) or a **slab-based tariff** you configure yourself
- **Tamil Nadu tariff configuration**: enter your own slab limits and rates; nothing is hard-coded
- Optional **free units / subsidy**, **additional charges**, **fixed charges** and **tax / surcharge** (% or ₹)
- Dashboard with all key figures and a step-by-step calculation breakdown
- Professional **bill receipt** with **Print** and **Download PDF** buttons
- Clear **input validation** with inline messages
- **Light / dark theme** toggle ("Electric Blue" theme), saved on your device
- Fully responsive and keyboard friendly
- Built-in sample calculations

## Project structure

```
Electricity-Bill-Calculator/
├── index.html
├── style.css
├── script.js
└── README.md
```

## How to run

Open `index.html` in any modern browser. No build step or server is needed.

## Calculation logic

```
Units Consumed      = Current Reading − Previous Reading
Electricity Charges = Units Consumed × Rate Per Unit          (flat rate)
Electricity Charges = Σ (units in slab × slab rate)           (slab tariff)
Subtotal            = Electricity + Additional + Fixed charges
Tax / Surcharge     = Subtotal × % / 100   (or a fixed ₹ amount)
Final Bill          = Subtotal + Tax / Surcharge
```

Example: **₹8 × 250 units = ₹2,000.00**

- If meter readings **and** units are both entered, the **meter readings are used** and a notice says so.
- Free units: the charge for the first *N* units (at the applicable slab or flat rate) is deducted.
- Amounts are rounded to 2 decimal places at each step and shown in Indian Rupees (₹).

## Validation rules

- No negative values anywhere
- Rate per unit must be greater than zero (flat mode); every slab rate must be greater than zero
- Current reading cannot be lower than the previous reading
- Both meter readings must be entered together, or units must be entered directly
- Slab limits must increase from one slab to the next
- Tax percentage cannot exceed 100

## About tariff rates

This project **does not include any government electricity rates**, because tariffs change and unverified numbers would be misleading. For Tamil Nadu, copy the slab limits and per-unit rates from your latest bill or the electricity board's current tariff order (TNPDCL, formerly TANGEDCO) into the slab editor. The sample slab values in the app are illustrative only.

## Sample calculations

| Scenario | Inputs | Result |
|---|---|---|
| Basic | ₹8 × 250 units | ₹2,000.00 |
| Meter readings | 1250 → 1480 (230 units) × ₹6.50 | ₹1,495.00 |
| With extras | 250 units × ₹7.50 = ₹1,875 + ₹30 + ₹50 fixed, 5% tax | ₹2,052.75 |
| Slabs (illustrative) | 100 × ₹3 + 100 × ₹5 + 50 × ₹8 | ₹1,200.00 |

## Notes

- **Print** prints only the receipt (use "Save as PDF" in the print dialog if you prefer).
- **Download PDF** uses a small built-in PDF writer, so it works offline with no library. In the PDF the rupee sign appears as "Rs." because the standard PDF fonts do not include ₹.
- Results are estimates and not an official electricity bill.

## Tech stack

HTML5 · CSS3 (custom properties, grid, flexbox) · JavaScript ES6

## License

Free to use for learning and portfolio purposes.
