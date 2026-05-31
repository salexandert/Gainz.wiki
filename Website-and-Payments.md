# Website and Payments

This page tracks the recommended public website and payment setup for Gainz.

## Goal

Make Gainz easy to discover, download, support, and eventually monetize while keeping the tax application local-first.

The website may process payments. The Gainz app should not become a hosted tax-data service without a separate privacy, security, compliance, and legal review.

## Recommended First Stack

### Hosting: Cloudflare Pages

Use Cloudflare Pages for `cryptogainz.store`.

Reasons:

- Static hosting is enough for the current Gainz site.
- GitHub integration can deploy site changes from the repository.
- Custom domains are supported.
- The app remains downloadable and local; the website does not need to store user transaction files.

### Payments: Stripe Payment Links

Use Stripe Payment Links first.

Good first products:

- Optional support payment.
- Pay-what-you-want support.
- Early supporter package.
- Paid consulting or custom parser request.

Stripe Payment Links can be added to a static website as normal links or buy buttons. This avoids building checkout code while we test whether people are willing to support Gainz.

### Downloads: GitHub Releases

Keep official app downloads on GitHub Releases.

The website should link to:

- `Gainz-Windows.zip`
- `Gainz-Windows.zip.sha256`
- The latest release notes

Current stable download URL:

https://github.com/salexandert/Gainz/releases/latest/download/Gainz-Windows.zip

## When To Consider Lemon Squeezy

Consider Lemon Squeezy when Gainz moves from donations/support payments to paid digital products, license keys, subscriptions, or global paid distribution.

Reason: Lemon Squeezy positions itself as a merchant of record, which can reduce the burden of digital sales tax and payment compliance compared with managing everything directly.

## Website Pages We Should Have

- Home: local-first crypto tax audit packet tool.
- Download: current Windows build, checksum, SmartScreen note, release notes.
- Guides: Cash App, Coinbase, Coinbase Convert, Form 8949 audit packet, local crypto tax software.
- Support Gainz: donation/support options and what contributions fund.
- Security and Privacy: what stays local, what the website does and does not collect.
- Roadmap: current beta status and high-value upcoming features.

## Payment Copy Rules

- Do not imply payment buys tax advice.
- Do not imply Gainz guarantees IRS-ready results.
- Make support optional unless there is a specific paid product.
- Keep downloadable release checksums visible.
- Keep local-first privacy clear.

## Account Setup Checklist

1. Create or use a Cloudflare account.
2. Add `cryptogainz.store` to Cloudflare DNS if not already there.
3. Create a Cloudflare Pages project connected to `salexandert/Gainz`.
4. Set the production branch to `main` after the public website branch is merged.
5. Set the build output to the generated site from `docs/` or publish the static docs folder depending on the final Pages setup.
6. Create a Stripe account.
7. Create a Stripe Payment Link for optional support.
8. Add the Stripe link to the website config and README/support docs.
9. Test payment flow in Stripe test mode before publishing live payment links.
10. Add a privacy/support disclaimer near every payment call-to-action.
