EMI Planner v10.0.0

Open index.html in a modern browser. For PWA installation and service-worker/offline behaviour, serve this folder over HTTPS or localhost and install it from the browser.

Files:
- index.html: responsive EMI calculator, amortisation engine and UI
- manifest.webmanifest: PWA manifest
- sw.js: app-shell cache and offline navigation fallback (v10 cache)
- icon-192.png, icon-512.png: app icons
- tests/: financial, persistence/migration, PWA, theme and report-export regression suites
- AUDIT_REPORT.md: audit findings and fixes
- TEST_EXECUTION_SUMMARY.md: final automated test summary

Run automated tests with Node.js 22 or compatible:
  npm test

Financial convention: daily simple interest using actual calendar days / 365. On a date shared by a part-payment and EMI, accrued interest is calculated to that date, the part-payment is applied, then the EMI is processed. Results are estimates and may differ from a lender's contractual method, fees, rounding and posting rules.

Important: automated tests pass, but real browser/device UI automation and live offline installation were not completed. Verify on target Safari/iOS and desktop browsers before production deployment.

New in v10.0.0:
- Light/dark appearance toggle with locally persisted preference.
- Complete report CSV export containing summary, part-payment impacts and the selected monthly/annual schedule.
- Print / Save as PDF using the browser print dialog.
- Existing repayment schedule CSV export and saved-loan JSON backup remain available.
