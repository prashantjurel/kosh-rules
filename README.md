# kosh-rules

The tax figures and dates the Kosh app uses, in one file: `rules.json`. The app downloads it about once a week, checks it, and uses it in place of the figures built into the app.

**To change a rule:** edit `rules.json`, raise `version` by 1, set `checked` to today's date, commit. Phones pick it up within a week.

**The app ignores the file if** it is not valid JSON, a rate is outside 0 to 50%, a date is malformed, or `version` is lower than the copy it already has. It then keeps the last good copy, or the built-in figures.

Fields: `taxYear` (e.g. "2026-27"), `equityExempt` (rupees of long-term gain on shares and equity funds that are tax-free each year), `ltRate` and `stEquityRate` (0.125 means 12.5%), `cess`, `limit80c`, `limitNps`, `longMonthsEquity` and `longMonthsForeign` (months held before a gain counts as long term), `unverified` (figures not confirmed in a source, shown on the Tax page), `dates` (each with `id`, `label`, `date`, `note`, `confirm` and `remind`; `confirm: true` marks a date worth checking on the portal; `remind: false` turns off its notifications).

This is a planning aid, not tax advice.
