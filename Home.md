# Welcome to the Gainz Wiki

Gainz is a local-first crypto tax audit packet and cost-basis reconciliation tool.

It helps people import exchange CSVs, link taxable sells to earlier buys, reconcile current holdings, model possible sales, and generate documentation that can be reviewed with a qualified tax professional.

Gainz is designed around one principle: your crypto tax history should not need to become hosted data just so you can understand it.

> Screenshots below use the synthetic demo CSVs included in the repository. They do not show private tax data.

![Gainz home workflow](screenshots/gainz-home.png)

## Download

Latest Windows build:

https://github.com/salexandert/Gainz/releases/latest/download/Gainz-Windows.zip

Checksum:

https://github.com/salexandert/Gainz/releases/latest/download/Gainz-Windows.zip.sha256

Release page:

https://github.com/salexandert/Gainz/releases/latest

## Recommended Workflow

1. [[Step 1: Import CSV's from exchange]]: load exchange CSVs or click **Try Demo Data**.
2. [[Step 4: Holdings and Accounting]]: declare what you currently hold and compare it to imported activity.
3. [[Step 5: Auto Link]]: create FIFO basis links for taxable sells.
4. [[Stats and Charts]]: check reconciliation, import warnings, unlinked sales, and current lots.
5. [[Model and Insights]]: model a potential sale against current lots before making a decision.
6. [[Step 6: Export to Excel]]: export the workbook or generate the audit packet.

Manual transaction and link pages are still available for cleanup work, but the main path should feel like: **Import -> Holdings & Accounting -> Auto Link -> Stats -> Model Sell -> Export**.

## Product Screenshots

### Import And Manage Data

The import page shows current revision state, transaction counts, data sources, and import warnings. Use demo data first if you want to learn the workflow without private files.

![Import and manage data](screenshots/gainz-import-manage-data.png)

### Holdings And Accounting

Holdings & Accounting walks users through declaring current holdings, comparing those holdings to imported activity, and deciding what data is still missing.

![Holdings and accounting walkthrough](screenshots/gainz-holdings-accounting.png)

### Stats And Charts

Stats surfaces readiness signals at the top: reconciliation state, assets needing holdings, mismatches, import warnings, and unlinked sales.

![Stats and charts reconciliation](screenshots/gainz-stats-charts.png)

### Model Sell

Model Sell defaults to FIFO and estimates proceeds, basis, gain/loss, and long-term versus short-term treatment from current modeled lots.

![Model FIFO sale](screenshots/gainz-model-sell.png)

### Export And Audit Readiness

Export shows whether the audit packet is ready and calls out blockers before users rely on the generated files.

![Export audit readiness](screenshots/gainz-export-audit-readiness.png)

## What Gainz Helps With

- Importing exchange CSVs from sources such as Coinbase, Coinbase Pro, Kraken, and Cash App.
- Mapping unfamiliar CSV columns when an exchange changes headers.
- Linking taxable crypto sells to earlier buy lots.
- Producing Form 8949-style rows and totals from linked lots.
- Reconciling declared current holdings against imported activity.
- Building an audit packet with source manifests, hashes, import warnings, holdings reconciliation, current lots, and methodology notes.

## Important Limit

Gainz is documentation support. It is not tax, legal, or financial advice. Always review outputs with a qualified tax professional before filing.
