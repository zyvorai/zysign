<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/zysign-banner-dark.png">
  <img src="docs/social/zysign-banner-light.png" width="840" alt="ZySign: sign MCA eForms from your Mac.">
</picture>

[![Release](https://img.shields.io/github/v/release/zyvorai/zysign?label=release&color=0071e3)](https://github.com/zyvorai/zysign/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Token setup](docs/SETUP.md) &nbsp;·&nbsp; [Pricing and trial](#pricing-and-trial)

</div>

ZySign signs MCA21 V3 eForms on your Mac with a USB DSC token, replacing the eMudhra emBridge daemon. Signing is local: PINs stay on your machine and documents are not uploaded. The source code is private; this repository holds the documentation and release downloads.

## Quickstart

You need macOS 13 or later (Apple silicon or Intel) and a USB DSC token with its driver. ZySign bundles everything else.

1. Install your token's driver first. [Token setup](docs/SETUP.md)
2. Download the latest DMG from the [releases page](https://github.com/zyvorai/zysign/releases) and drag **ZySign** to Applications. The DMG is Developer ID signed and notarized by Apple.
3. Plug in the token and open ZySign.
4. To sign a PDF: wait for the token name, click **Open PDF**, enter your PIN and click **Sign**. The result is saved beside the original as `<filename>_MCA_SIGNED.pdf`.
5. To sign in the browser: open **Bridge** in the sidebar, click **Start Bridge** (it stops a running emBridge), then sign at `efiling.mca.gov.in` as usual.

## What you get

| Part | What it does |
|---|---|
| **ZySign app** | Signs PDFs directly, no browser needed. |
| **ZySign Bridge** | Background service that lets the MCA portal sign through your browser. It listens on `https://localhost.emudhra.com:26769`, the address the portal expects. |
| **PIN handling** | Never stored or logged, discarded after signing, and encrypted (AES-256-CBC) over localhost HTTPS. |
| **Private key** | Stays on the token; signing is delegated through PKCS#11 `C_Sign`. |
| **Documents** | Never sent off the device. |

## Pricing and trial

| Plan | INR incl. 18% GST (India) | US dollars excl. tax (elsewhere) |
|------|---------------------------|----------------------------------|
| Per user, per year | 999 | about 10 |
| Firm Starter (up to 5 Macs), per year | 3,499 | about 35 |
| Firm Practice (up to 25 Macs), per year | 14,999 | about 151 |

Free 30-day trial: write to [sales@zyvor.dev](mailto:sales@zyvor.dev) for a trial key. No data is lost when it ends; after the trial, up to 3 devices are free for your own internal operations, production included, under the [Free Use Addendum](FREE-USE-ADDENDUM.md); any other continued use needs a commercial license beyond the free grants of the [Free Use Addendum](FREE-USE-ADDENDUM.md). Buy: [zyvor.dev/buy](https://zyvor.dev/buy#zysign). Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Standard orders: pay online with Razorpay (UPI, card, netbanking). Bigger orders, team and volume orders, and customers outside India: we send a US-dollar invoice and you pay through Skydo (international bank transfer, or card/ACH through a secure Skydo link). Custom pricing: contact sales@zyvor.dev.

## License

Source-available under the [Zyvor Production Licence v2.0](LICENSE) (SPDX `LicenseRef-Zyvor-Production-2.0`). Copyright © 2026 Zyvor AI Labs Private Limited.

**Free, with no order** ([ZySign Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. Other use needs a paid Order.
