<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="ZySign: sign MCA eForms from your Mac.">

[![Release](https://img.shields.io/github/v/release/zyvorai/zysign?label=release&color=0071e3)](https://github.com/zyvorai/zysign/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Token setup](docs/SETUP.md) &nbsp;·&nbsp; [Pricing and trial](#licence)

</div>

<p align="center"><b>Plug in the DSC token and sign. Nothing leaves your Mac.</b></p>

ZySign signs MCA21 V3 eForms on your Mac with a USB DSC token, replacing the eMudhra emBridge daemon. Signing is local: PINs stay on your machine and documents are not uploaded. The source code is private; this repository holds the documentation and release downloads.

## Quickstart

You need macOS 13 or later (Apple silicon or Intel) and a USB DSC token with its driver. ZySign bundles everything else.

1. Install your token's driver first. [Token setup](docs/SETUP.md)
2. Download the latest DMG from the [releases page](https://github.com/zyvorai/zysign/releases) and drag **ZySign** to Applications. The DMG is Developer ID signed and notarized by Apple.
3. Plug in the token and open ZySign.
4. To sign a PDF: wait for the token name, click **Open PDF**, enter your PIN and click **Sign**. The result is saved beside the original as `<filename>_MCA_SIGNED.pdf`.
5. To sign in the browser: open **Bridge** in the sidebar, click **Start Bridge** (it stops a running emBridge), then sign at `efiling.mca.gov.in` as usual.

## What you get

<table>
<tr>
<td width="33%" valign="top">

**ZySign app**

Signs PDFs directly, no browser needed.

</td>
<td width="33%" valign="top">

**ZySign Bridge**

Background service that lets the MCA portal sign through your browser. It listens on `https://localhost.emudhra.com:26769`, the address the portal expects.

</td>
<td width="33%" valign="top">

**PIN handling**

Never stored or logged, discarded after signing, and encrypted (AES-256-CBC) over localhost HTTPS.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**Private key**

Stays on the token; signing is delegated through PKCS#11 `C_Sign`.

</td>
<td width="33%" valign="top">

**Documents**

Never sent off the device.

</td>
<td width="33%"></td>
</tr>
</table>

## How it works

```mermaid
flowchart LR
  F[PDF] --> A[ZySign app]
  B["MCA portal<br/>in your browser"] --> R["ZySign Bridge<br/>localhost.emudhra.com:26769"]
  A --> K["PKCS#11 driver"]
  R --> K
  K --> T["USB DSC token<br/>private key stays here"]
```

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.

A 30-day trial key is available from sales@zyvor.dev.
