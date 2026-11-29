EMI PLANNER V3 - INSTALLATION

Upload these files to the root of your GitHub repository:
index.html
manifest.webmanifest
sw.js
icon-192.png
icon-512.png

Then enable GitHub Pages from Settings > Pages > Deploy from a branch > main > /(root).
Open the HTTPS Pages URL in Safari on iPhone, then Share > Add to Home Screen.
Launch once while online to cache the app. Thereafter it can work offline.

V3 CHANGES
- Responsive mobile-first layout: single-column form controls on narrow screens and stacked part-payment cards to prevent iPhone overlap.
- Every part-payment has its own choice: keep EMI/reduce tenure OR keep remaining tenure/reduce EMI.
- Per-payment impact: principal before/after, EMI before/after, estimated incremental interest saved, tenure reduction and projected payoff date.
- Multiple named loan profiles with save, reopen/edit and delete.
- Local JSON backup export/import.
- LocalStorage only; no Firebase, server-side data, external libraries or third-party runtime dependencies.

PRIVACY
Loan data and saved profiles are stored in the browser's localStorage on the device. GitHub Pages serves only static app files. Do not store personal loan details in the repository. Browser storage is not encrypted or protected from someone using the unlocked device. Export a backup periodically.

CALCULATION MODEL
- Initial EMI uses standard monthly reducing-balance formula.
- Interest accrues daily on outstanding principal using actual days / 365.
- A part-payment is applied on its entered date, with accrued interest carried to the next EMI.
- For each payment, the selected strategy is applied independently.
- Per-payment interest saving is incremental against the plan before that payment, excluding later payments.
- Assumes constant annual interest rate; excludes lender fees, floating-rate resets, insurance and lender-specific rounding.
- Results are estimates, not lender-issued payoff quotes.
