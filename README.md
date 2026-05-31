# BTX Wallet downloads

Public release binaries for **BTX Wallet**, a post-quantum, self-custodial desktop wallet for BTX.

Install instructions and first-run help: **https://easybtx.com/wallet**

## Latest downloads

- **macOS** (Apple Silicon): [BTXWallet.dmg](https://github.com/MendeMatthias/BTX-Wallet-releases/releases/latest/download/BTXWallet.dmg)
- **Windows** (x64): [BTXWallet-x64-setup.exe](https://github.com/MendeMatthias/BTX-Wallet-releases/releases/latest/download/BTXWallet-x64-setup.exe)

## Scans (VirusTotal)

- macOS, clean: [report](https://www.virustotal.com/gui/file/4a2099d174ada89ae1c20cda2175a7e28f5d5771be2742e7ebdf0ddfd7a1e286)
- Windows, 3 of 71: [report](https://www.virustotal.com/gui/file/70ae3a2a94e055b371a3e8d120e33b9eae271c2f530d4934542976c35b4d48ab)

The Windows flags are heuristic false positives on an unsigned, new NSIS installer (Microsoft Defender, Kaspersky and BitDefender are all clean). The [install page](https://easybtx.com/wallet) explains why and how to verify the download.

## Test build

This is an early test build. It has had an internal security review, not a full independent audit. Send moves real BTX on mainnet.

The wallet is self-custodial: your keys are generated on your device and never leave it, and a single 64-character master key is the only backup. Keep that master key offline.

The builds are unsigned, so macOS Gatekeeper and Windows SmartScreen warn on first run. The install page explains the one-time steps.
