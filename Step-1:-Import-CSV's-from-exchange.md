# Step 1: Import CSVs From Exchanges

Start Gainz with the desktop launcher or from source, then open **Import Transactions**.

Upload one file at a time. After each upload, Gainz reports how many rows were imported, skipped, duplicated, or warned. Import warnings are important because they also surface later on **Stats & Charts** and in audit packets.

## Supported Import Paths

Gainz currently supports these workflows:

- Cash App CSV exports.
- Coinbase CSV exports.
- Coinbase Convert rows, imported as paired disposal/acquisition evidence when recognized.
- Coinbase Pro / GDAX fills.
- Kraken/custom imports through the template workflow.
- Manual transaction entry for activity that does not appear in a CSV.

File names help Gainz detect the parser. Use names that include terms such as `cash_app`, `coinbase`, `coinbase_pro`, `gdax`, or `kraken`.

## Recommended First Pass

1. Keep the original exchange files unchanged.
2. Upload one CSV at a time.
3. Read the import result after each upload.
4. If rows are skipped or warned, note the source file and review those rows before relying on outputs.
5. Open **Stats & Charts** to confirm assets, warnings, and unlinked sales.

## Demo Data

The repository includes safe synthetic files in `demo_data/`. Use these first if you want to learn the workflow without using private tax data.

## Next Step

After importing, go to **Auto Link** or **Add and Manage Transactions** depending on whether the imported data already contains the buys, sells, sends, and receives you expect.
