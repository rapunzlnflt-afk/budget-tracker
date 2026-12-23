# Budget Tracker

Offline budget PWA by CleartrackApps: transactions, budget, bills, savings goals, debt payoff, net worth, reports and bank statement import. Records stay on the device.

- **Live app:** https://cleartrackapps.com/budget-tracker/
- **Demo repo:** https://github.com/rapunzlnflt-afk/budget-tracker-demo

The app is `index.html`, with `sw.js` for offline use. Records are stored in the `BudgetTrackerDB` database. The app unlocks with a license key, which works on up to 3 devices.

## Release

1. Bump `CACHE_VERSION` in `sw.js`, and set the same number in the "Version" label on the Settings page (`settings-about-version` in `index.html`).
2. Push to `master`. GitHub Pages deploys it.

All CleartrackApps apps and demos share the cleartrackapps.com origin, so they share one browser storage area. Keep database, storage and cache names unique to this app. User-facing changes also need to be made in the demo repo.
