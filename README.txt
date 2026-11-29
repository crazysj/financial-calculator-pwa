EMI Planner PWA - audited build v8

Open index.html from a local web server or deploy the complete folder to HTTPS.
For PWA installation and offline operation, use HTTPS (or localhost) so the service worker can register.

Financial convention:
- Daily interest uses actual calendar days / 365.
- Interest accrues through a transaction date before that transaction is applied.
- On a date shared by an EMI and part-payment, part-payment is processed first, then the EMI.
- Internal calculations retain precision; displayed currency is formatted for readability.

Automated tests (Node.js 18+):
  node tests/test_finance.cjs
  node tests/test_persistence.cjs
  node tests/test_pwa_static.cjs

See AUDIT_REPORT.md for the findings, test scope, results and remaining verification.
This is a validated release candidate. Complete real-browser and iOS Safari PWA/offline testing before production certification.
