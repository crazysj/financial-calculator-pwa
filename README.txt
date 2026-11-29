EMI PLANNER V7 - CALCULATION FIX

Replace these five files in the root of your GitHub Pages repository:
index.html
sw.js
manifest.webmanifest
icon-192.png
icon-512.png

V7 changes:
- Reduce-EMI strategy now solves for the EMI required to close the balance on the existing target maturity date using the same daily-interest actual/365 model used by the schedule.
- Existing tenure reductions are preserved when a later payment selects reduce EMI.
- Payments after loan payoff are retained as explicit unapplied events rather than silently omitted.
- Payments exceeding outstanding principal are capped; the UI reports requested, applied and unapplied amounts.
- Zero / blank payments remain separate from positive but unapplied payments.
- Impact report distinguishes zero, applied, partially applied and unapplied payments.
- Offline cache version bumped to v7.

Calculation model:
Daily interest uses actual calendar days / 365. EMI is solved numerically for the target maturity when reduce-EMI is selected. Part-payments are processed chronologically. Results are estimates and may differ from lender-specific rules, fees, payment cut-off times, rate resets and rounding.

Privacy:
No Firebase, external libraries, remote APIs or server-side loan data. Profiles remain in this browser's localStorage. Back up profiles before clearing browser data.
