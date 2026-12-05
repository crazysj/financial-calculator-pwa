EMI Planner v11.0.0
==================

Contents
- index.html: complete standalone EMI calculator and reports UI
- manifest.webmanifest and icons: installable PWA metadata and icons
- sw.js: v11 app-shell cache and offline navigation fallback
- tests/: independent financial reference, persistence, and PWA/UI regression tests
- AUDIT_REPORT.md: defect analysis and correction notes
- TEST_EXECUTION_SUMMARY.md: test execution summary

Run locally
1. Extract the ZIP.
2. Serve the emi_audit directory over HTTP(S), for example: python -m http.server 8000
3. Open http://localhost:8000/ .
4. For PWA installation/offline use, serve from HTTPS or localhost.

Financial convention
- Actual calendar days / 365 daily simple interest on outstanding principal.
- Interest accrues through each transaction date before that transaction is applied.
- A part-payment on an EMI date is applied before that date's EMI.
- Accrued interest, interest paid from an EMI, and unpaid interest carried forward are distinct values.
- Part-payments reduce principal only; they do not silently settle accrued interest.
- Currency values are calculated at full JS numeric precision and rounded for display.

v11 changes
- Corrected interest accounting so broken-period interest accrued at part-payment dates is included in total interest.
- Carry unpaid accrued interest forward rather than discarding it at each instalment.
- Keep EMI payment, interest accrued, interest paid, unpaid interest, and principal paid as separate schedule fields.
- Ensure each EMI reconciles: EMI paid = interest paid + principal paid.
- Make monthly and annual schedules legible on narrow mobile screens using labelled rows rather than horizontally clipped tables.
- Apply theme-aware colours to report tables and segmented controls.
- Add responsive labels to the part-payment impact table.
- Bump the service-worker cache to v11 so older cached report markup is invalidated on update.

Tests
Run: npm test
Requires Node.js. No third-party packages are required.
