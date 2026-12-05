# Test execution summary

**Final run:** 29 November 2026  
**Runtime:** Node.js v22.16.0

| Suite | Passed | Failed | Result |
|---|---:|---:|---|
| Financial engine and independent reference regressions | 27 | 0 | PASS |
| Local persistence and migration | 6 | 0 | PASS |
| PWA and UI-ordering static checks | 7 | 0 | PASS |
| **Total** | **40** | **0** | **PASS** |

Commands executed:

```bash
npm test
node --check sw.js
node --check /tmp/emi-inline-check.js
```

The financial regression suite includes a screenshot-specific case for out-of-order entries: ₹26,00,000 principal, 11% annual rate, 60 months, disbursement 31 July 2024, first EMI 5 August 2024, and three part-payments dated 7 October 2026, 29 November 2026, and 4 January 2026. It asserts that the UI/report ordering is chronological and the cumulative saving at 7 October excludes the later 29 November payment.

**Verification boundary:** Automated engine, persistence/migration, source syntax, manifest/assets, service-worker static checks and UI-ordering source checks passed. A real browser/device interaction run and live offline installation were not completed in this environment; therefore this package is not certified production-ready solely by these automated results.


## v10.0.0 feature regression tests (2026-12-05)

- Financial engine: 27/27 passed
- Persistence/migration: 6/6 passed
- PWA/theme/export static regression: 10/10 passed
- Total: 43/43 passed, 0 failed

Added checks cover persisted light/dark theme selection, complete CSV report contents (summary, part-payment impact and selected monthly/annual schedule), and report-only print layout for browser Save as PDF. These are source-level/static checks; they do not replace live browser/device interaction testing.
