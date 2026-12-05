# EMI Planner v11.0.0: Financial and UI audit

## Issue reported
The iPhone screenshot showed a monthly schedule row with EMI paid of approximately ₹25,807 and a column labelled only “Interest” of approximately ₹52,164, followed by another row showing ₹23,101 interest and ₹2,706 principal. The displayed figures were internally ambiguous and did not reconcile as an EMI breakdown.

## Root causes addressed
1. **Ambiguous schedule semantics:** The schedule used a generic `Interest` label. It did not clearly distinguish interest accrued during a period from interest actually paid out of the EMI. Accrued interest can exceed the EMI during a long broken period or where arrears exist; interest paid from an EMI cannot exceed that EMI. The report now shows `Interest accrued`, `Interest paid from EMI`, and `Unpaid interest carried forward` separately.
2. **Unpaid interest handling:** The earlier simulation reset the accrued-interest bucket after each EMI. That could discard unpaid interest when accrued interest exceeded the EMI. The revised engine carries unpaid accrued interest forward and pays it from later instalments before principal is reduced.
3. **Broken-period interest at prepayment dates:** Interest accrued between the last balance date and a part-payment date was not consistently included in the total interest metric. The revised engine records it in total interest and in the transaction row.
4. **Stale PWA shell:** The screenshot's four-column schedule does not match the current detailed schedule markup. This is consistent with an older cached application shell. The service-worker cache was bumped from v10 to v11; activation removes older caches and claims clients.
5. **Mobile table overflow:** Report tables could be horizontally clipped on narrow screens. Monthly, annual, and part-payment impact tables now render as labelled stacked rows on mobile. Theme-aware table and segment colours were also corrected.
6. **Annual export consistency:** Annual CSV exports now use the same distinct accrued/paid/unpaid interest fields as the on-screen report.

## Financial accounting rules in v11
- Daily simple interest uses actual calendar days / 365, calculated on outstanding principal.
- Interest accrues through a transaction date before a transaction is applied.
- A part-payment on an EMI date is processed before that date's EMI.
- Part-payments reduce principal only. Accrued interest remains separately payable through EMIs.
- An EMI row reconciles as: `EMI paid = interest paid from EMI + principal paid from EMI` (subject only to floating-point tolerance).
- `Interest accrued` is a period charge and is not represented as if it were cash paid from the EMI.
- Any accrued interest not covered by the EMI remains in the unpaid-interest balance and is carried forward.

## UI corrections
- Monthly schedule clearly labels EMI paid, interest accrued, interest paid from EMI, principal paid from EMI, one-time part-payment, recurring extra principal, unpaid interest carried forward, and outstanding principal.
- Annual schedule uses the same definitions and displays year-end unpaid interest separately.
- Impact table cells have labels for responsive mobile rendering.
- Theme palette is applied to table headers, metrics, segmented controls, and report surfaces.
- Service worker cache version is v11 to invalidate the old cached UI.

## Automated verification
Run `npm test` from this directory. Tests use a separate reference schedule for core interest and prefix-savings checks, plus persistence and PWA/UI static checks. See `TEST_EXECUTION_SUMMARY.md` and the JSON reports under `tests/`.

## Limitations
- This is an estimate, not a lender-issued statement. Actual lender handling of broken-period interest, payment cut-off times, interest capitalization, fees, floating-rate resets, and rounding can differ.
- Browser automation and real iPhone Safari installation/offline checks could not be completed in this execution environment. Do not interpret Node-based regression success as a full device-level production certification.
