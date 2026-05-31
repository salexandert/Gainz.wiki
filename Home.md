# Welcome to the Gainz Wiki

Gainz is a local-first crypto tax audit packet and cost-basis reconciliation tool.

It helps people import exchange CSVs, link taxable sells to earlier buys, review current holdings, surface unresolved transfers, and generate documentation that can be reviewed with a qualified tax professional.

Gainz is designed around one principle: your crypto tax history should not need to become hosted data just so you can understand it.

## Current Product Direction

Gainz is moving toward a two-part public product:

1. A downloadable local Windows app that runs on your computer.
2. A public website for downloads, documentation, support, and optional payments.

The app should remain local-first. The website should explain the product, host docs, link to GitHub releases, and accept support or purchase payments without storing user transaction data.

## Download

Latest Windows build:

https://github.com/salexandert/Gainz/releases/latest/download/Gainz-Windows.zip

Checksum:

https://github.com/salexandert/Gainz/releases/latest/download/Gainz-Windows.zip.sha256

Release page:

https://github.com/salexandert/Gainz/releases/latest

## What Gainz Helps With

- Importing exchange CSVs from sources such as Coinbase, Coinbase Pro, Kraken, and Cash App.
- Linking taxable crypto sells to earlier buy lots.
- Producing Form 8949-style rows and totals from linked lots.
- Reconciling declared current HODL against imported activity.
- Building an audit packet with source manifests, hashes, import warnings, holdings reconciliation, and methodology notes.

## Suggested Public Website Stack

Recommended first setup:

- Cloudflare Pages for the public site at `cryptogainz.store`.
- Stripe Payment Links for donations, support payments, or simple paid access links.
- GitHub Releases for downloadable builds and checksums.

Alternative for paid digital downloads later:

- Lemon Squeezy if we want a merchant-of-record flow for global digital sales tax and checkout administration.

See [[Website and Payments]] for the setup plan.

## Important Limit

Gainz is documentation support. It is not tax, legal, or financial advice. Always review outputs with a qualified tax professional before filing.
