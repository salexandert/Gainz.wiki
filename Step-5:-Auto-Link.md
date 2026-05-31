# Step 5: Auto Link

Use **Auto Link** to link taxable sells to earlier buy lots automatically.

Auto-linking is the fastest way to move from imported transactions to Form 8949-style rows and audit packet totals.

## Available Methods

Gainz supports several lot-selection methods:

- **FIFO**: oldest available buys first.
- **FILO**: newest available buys first.
- **Min Gain**: higher-basis lots first where appropriate for review.
- **Min Gain Long**: prefers long-term lots where possible.

Most first-time reviews should start with FIFO because it is simple to inspect.

## Recommended Workflow

1. Select an asset.
2. Select the year or all-time scope you want to link.
3. Choose the linking method.
4. Run auto-link.
5. Return to **Stats & Charts**.
6. Confirm unlinked sales are zero or intentionally explained.

## Why This Matters

Links created by Auto Link drive:

- Sales detail.
- Form 8949 short-term and long-term rows.
- Form 8949 totals.
- Audit readiness.
- Audit packet detail.

## If Sales Remain Unlinked

Use manual linking, add missing basis transactions, or review import warnings. Do not rely on final tax outputs while unlinked sales remain.
