# ZySign setup

Token drivers and removal.

[Back to the README](../README.md)

<a id="token-setup"></a>

## Token Setup

Install the PKCS#11 driver for your token **before** launching ZySign:

| Token | Driver file | Download |
|-------|-------------|----------|
| **mToken CryptoID** | `libcryptoid_pkcs11.dylib` | [MCA21 DSC driver page](https://efiling.mca.gov.in/efilingapp/assets/downloads/dscdriver.htm) — use the Apple Silicon build on M-series Macs |
| **ePass 2003** (Feitian) | `libePass2003.dylib` | [ftsafe.com/downloads](https://www.ftsafe.com/en/downloads) → macOS PKI Client |
| **ProxKey / Watchdata** | `libwdpkcs.dylib` | [proxkey.in](https://proxkey.in) → Downloads → macOS |
| **Generic (OpenSC)** | `opensc-pkcs11.so` | `brew install opensc` |

After installing, verify the driver is in place:

```bash
# mToken example — adjust the filename for your token
ls /usr/local/lib/libcryptoid_pkcs11.dylib
```

## Uninstall

```bash
# Remove the app
sudo rm -rf /Applications/ZySign.app

# Remove data files
rm -rf ~/Library/Application\ Support/com.zyvor.zysign
rm -f  ~/Library/Preferences/com.zyvor.zysign.plist
sudo rm -rf /Library/ZySignBridge
```
