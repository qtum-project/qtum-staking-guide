![Qtum Wallet unlock for staking guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Why Qtum Wallet Must Stay Unlocked to Stake

Learn why staking needs an unlocked wallet and how to keep it running.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Use the current build for staking: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it before you unlock.

Staking signs blocks with your keys, and the wallet keeps those keys encrypted while it is locked. That is why a locked wallet earns nothing even when the coins are in place and the node is synced. Unlocking for staking makes the keys available for block signing while sends stay protected.

<!-- ARTICLE-BODY-BEGIN -->

## Why the wallet must be unlocked

Staking signs blocks with your keys. The wallet keeps those keys encrypted while it is locked, so it cannot sign while locked. In Qtum Core Wallet the unlock dialog offers an option for staking only; use it so the wallet can sign blocks without allowing sends.

Use the current build for staking: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

## Unlock for staking in Qtum Wallet

Open the Settings menu and choose Unlock Wallet. Enter your passphrase, tick the option for staking only and confirm. The wallet returns to the main screen unlocked for staking.

If the wallet is not encrypted, it stays unlocked while the program runs; a passphrase adds protection. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-encrypt.md">guide to encrypting Qtum Wallet</a> covers the menu steps.

## Stay online and connected

Staking needs the wallet open, connected to the network and synced. A sleeping computer, a closed wallet or an offline connection stops staking. Keep the machine on and plugged in, and check that the node shows connections.

The full staking setup, from sync to unlock, is in <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-staking.md">how to stake QTUM in Qtum Wallet</a>.

## When no rewards appear after unlocking

Rewards are probabilistic, so a quiet stretch after unlocking can be normal. Check that the wallet is fully synced, that the stake is in the wallet and that the computer stayed on; the <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-no-rewards.md">fix for Qtum Wallet with no staking rewards</a> covers the order of checks.

## FAQ

### Does unlocking for staking allow sends?

No. The staking-only unlock lets the wallet sign blocks but not send transactions. For a send you enter the passphrase again.

### Do I need to unlock the wallet again after a restart?

Yes. A restart locks the wallet. Open it and unlock for staking again if you want rewards to continue.

<!-- ARTICLE-BODY-END -->

## How to install Qtum Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe">Qtum-core-wallet-v30.4-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `b091d53fc58ca068aa64ef01049272c0032e9c5d1d38c78614a16843d50fc1b6`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg">Qtum-core-wallet-v30.4-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `4c3fca43b54e53c2c54d6da160bffa74b25db37e1e75a5e93e83a697f9cb0fc5`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip && unzip -o app.zip && chmod +x qtum-qt && ./qtum-qt
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip">Qtum-core-wallet-v30.4-linux.zip</a>.
2. Extract the archive.
3. Run `qtum-qt`.

Check the download: run the command below and compare the result with `c829fc912f44b5fcbed773c273f776046687086ce42dc06c65ec481f9e41636e`.

```bash
sha256sum app.zip
```


## Related guides

- [Encrypt your Qtum Wallet with a passphrase](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-encrypt.md)
- [How to stake QTUM in Qtum Wallet](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-staking.md)
- [No staking rewards after an update](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-no-rewards.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
