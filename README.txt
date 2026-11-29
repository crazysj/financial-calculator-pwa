EMI PLANNER - OFFLINE-FIRST iPHONE WEB APP

WHAT IS INCLUDED
- Multiple named loan profiles (e.g. Home Loan, Personal Loan 1, Personal Loan 2).
- Save, reopen, edit/update and delete each profile independently.
- Each profile retains its own loan inputs, repayment strategy, recurring extra principal and multiple dated part-payments.
- Local JSON backup export/import.
- Monthly and annual repayment reports; CSV schedule export.
- PWA manifest, iPhone home-screen icon and service-worker offline cache.
- No Firebase, no external JavaScript/CSS libraries, no analytics, no network calls from the calculator.

PRIVACY AND STORAGE
Loan profiles are stored in localStorage under this website's origin in the browser on the device. The app code hosted on GitHub Pages contains no personal loan information. Other visitors to the public website use their own separate browser storage and cannot see your profiles.

This is device-local, not account-synchronised storage. Anyone with access to the same unlocked iPhone/browser profile may be able to open the app and view its saved loans. Clearing Safari website data may delete profiles. Use Export backup periodically and keep the backup file private.

OFFLINE / INSTALLATION
iOS requires the PWA to be opened from an HTTPS origin at least once so Safari can install the Home Screen web app and cache its files. After the first successful load, the app and calculations work offline. Hosting is only for distributing the static app files; loan data never gets sent to the host.

FREE GITHUB PAGES DEPLOYMENT
1. Put index.html, manifest.webmanifest, sw.js, icon-192.png and icon-512.png in the root of a GitHub repository.
2. For GitHub Pages on the free plan, the repository generally needs to be public. The app code is public, but user loan data is not part of the repository.
3. In Settings > Pages, select Deploy from a branch, branch main, folder /(root), then Save.
4. Open the published HTTPS URL in Safari on the iPhone.
5. Tap Share > Add to Home Screen. Open as Web App may be shown; enable it and tap Add.
6. Launch the Home Screen icon once online. Later launches can work offline.

CALCULATION MODEL / LIMITATIONS
- Standard monthly reducing-balance EMI formula.
- Daily interest accrual using actual calendar days / 365.
- Dated prepayments are applied on their entered dates after accrued interest and before the next EMI.
- Fixed annual interest rate. The keep-tenure strategy recalculates EMI after prepayment.
- Excludes lender fees, insurance, floating-rate resets, broken-period charges, lender-specific value-date cut-offs and special rounding.
- Estimates only; compare with lender statements before paying.
