# Step 6: Export To Excel And Audit Packet

Use **Export** after imports, links, and current holdings reconciliation have been reviewed.

Gainz now has two main output paths:

- Excel workbook export.
- Audit packet generation.

## Audit Readiness

Before exporting, review the **Audit Readiness** panel. It summarizes whether the packet is ready enough to rely on.

Watch for:

- Unlinked sales.
- Missing declared holdings.
- Holdings mismatches.
- Import warnings.
- Empty Form 8949 rows.

If the status is not ready, follow the listed blockers before using the packet for review.

## Excel Export

The Excel workbook includes transaction history, stats, links, sales, and Form 8949-style sheets.

Form 8949 rows are generated from links between sells and buy lots. If links are missing, 8949 output will be incomplete.

## Audit Packet

The audit packet is a documentation bundle for review. It can include:

- Excel workbook.
- Form 8949 short-term detail CSV.
- Form 8949 long-term detail CSV.
- Form 8949 totals CSV and JSON.
- Holdings reconciliation CSV.
- Current holdings lots CSV.
- Import warnings CSV.
- Source file manifest.
- SHA-256 hashes.
- Methodology memo.

## Final Review

Gainz is documentation support, not tax advice. Review exports yourself and with a qualified tax professional before filing.
