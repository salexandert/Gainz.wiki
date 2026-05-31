# Stats And Charts

Use **Stats & Charts** after imports, holdings declarations, and auto-linking to understand whether the working file is ready for export.

The top summary band is the fastest health check:

- **Reconciliation**: ready or not ready.
- **Assets needing holdings**: assets where the user still needs to declare current holdings.
- **Assets with mismatches**: assets where declared holdings and imported activity do not agree.
- **Import warnings**: parser warnings that should be reviewed before filing.
- **Unlinked sales**: taxable sells that still need basis links.

![Stats and charts reconciliation](screenshots/gainz-stats-charts.png)

## What To Do Here

1. Start with the summary band.
2. Review **Current Holdings Reconciliation** before trusting tax totals.
3. Click an asset row to drive the lower detail tables.
4. If unlinked sales remain, run **Auto Link** or review manual links.
5. If holdings mismatches remain, return to **Holdings & Accounting** and resolve the missing activity deliberately.

Stats is the product's control room: if this page says the data is not ready, exports and audit packets should be treated as draft review material.
