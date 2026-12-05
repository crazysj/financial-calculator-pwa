EMI Planner v12.0.0

Open index.html in a browser, or host this folder over HTTPS to enable PWA installation and service-worker caching.

Key behaviour:
- Add part-payment creates a blank draft. It will not affect calculations until a date and amount are entered.
- Existing payments are retained and shown chronologically.
- Same-date payments preserve entry order.
- Daily interest uses actual calendar days / 365.
- Theme preference and saved profiles are stored locally in this browser.

Run automated tests:
  npm test

Reports:
  AUDIT_REPORT.md
  TEST_EXECUTION_SUMMARY.md
  tests/test-combined-report.md
  tests/test-combined-report.json

Browser automation and real-device PWA verification remain outstanding. Do not treat the automated test pass as a complete production certification.
