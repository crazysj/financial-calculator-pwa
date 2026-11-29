EMI PLANNER V4 - BUG-FIX RELEASE

UPLOAD
Upload these five app files to the root of your GitHub repository, replacing files with the same names:
- index.html
- manifest.webmanifest
- sw.js
- icon-192.png
- icon-512.png

README.txt is for your reference and does not need to be uploaded.
GitHub Pages remains: Settings > Pages > Deploy from a branch > main > /(root).
After committing, open the site in Safari and refresh. The service worker cache was versioned to v4 so it can replace the previous cached app.

V4 FIX: MULTIPLE PART-PAYMENT MATURITY TRACKING
- All part-payments are processed chronologically, even if entered in a different order.
- A "reduce tenure" payment keeps the current EMI and updates the target maturity to the earlier payoff date it creates.
- A later "reduce EMI" payment now recalculates the EMI using the remaining time to that already-shortened target maturity. It no longer reverts to the original contractual maturity.
- If a later payment selects "reduce tenure", the current EMI is retained and the projected maturity can shorten further.
- Each payment shows its own incremental interest saving and cumulative interest saved including earlier payments.
- Monthly and annual reports, saved loan profiles, local backup import/export and offline operation remain included.

VALIDATION
A deterministic test with two earlier tenure-reducing payments followed by a third EMI-reducing payment confirmed that the third payment keeps the payoff date established by the first two payments. In the test case, the maturity remained 05 Oct 2028 before and after the third payment; the EMI recalculated from ₹51,291 to ₹21,495 rather than extending back to the original maturity.

PRIVACY
- No Firebase, external libraries, analytics or cloud database.
- GitHub Pages serves only static application files.
- Loan profiles are stored in localStorage on the device/browser and are not uploaded to GitHub.
- Browser storage is not encrypted or password-protected. Export a backup periodically.

CALCULATION MODEL / LIMITATIONS
- Initial EMI uses the standard monthly reducing-balance formula.
- Interest accrues daily on outstanding principal using actual calendar days / 365.
- Part-payments are applied on their entered dates, with accrued interest carried to the next EMI.
- Fixed annual interest rate; floating-rate resets, lender fees, insurance, lender-specific day-count and rounding rules are not modelled.
- Results are estimates, not lender-issued payoff quotes. Confirm revised EMI and maturity with the lender before making financial decisions.
