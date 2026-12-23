![Qtum staking calculator guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Are Qtum Staking Calculators Accurate?

What a staking calculator estimates, and why real payouts look different.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Stake with the current software: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it before you compare numbers.

A staking calculator estimates what you might earn from a stake based on current network figures. Its output is an average over a long period, not a payment schedule. Real payouts differ in the short term because block selection is probabilistic, and they differ a lot from exchange staking because an exchange is a different product with its own terms.

<!-- ARTICLE-BODY-BEGIN -->

## What a staking calculator actually says

A staking calculator estimates what you might earn from a stake based on current network figures. Its output is an average over a long period, not a payment schedule. A calculator that says you will receive a reward every few days means that, on average, rewards arrive at that rate; it does not mean a payment will arrive on a particular day.

Stake with the current software: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

## Why exchange payouts differ from the calculator

Exchange staking is a different product. The exchange holds the tokens, sets the terms and may pay rewards on its own schedule. A calculator for self-staking does not model the exchange's fee, terms or schedule, so comparing the two numbers directly will not match.

The full differences between the two staking products are in <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-exchange-staking-vs-delegation.md">exchange staking vs Qtum delegation</a>.

## Use a calculator without being misled

Treat the interval as a way to compare options, not as a promise. When your stake or the network total changes, the expected interval changes too. Use current figures, and treat old numbers from articles or forum posts with caution.

The randomness behind the average payout is explained in <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-rewards-timing.md">when QTUM staking rewards arrive</a>.

## Check the real numbers in your wallet

Open the transaction history and look for entries that show a staking reward. Compare the dates and amounts over a month or a quarter. For a self-staked wallet, the <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-staking.md">guide to staking QTUM in Qtum Wallet</a> covers the unlock and online requirements.

## FAQ

### Are Qtum staking calculators accurate?

They are estimates. Over a long period actual rewards tend to follow the expected rate; in a short window they can differ a lot because block selection is probabilistic.

### Why do I earn less than the calculator shows?

Common reasons are a smaller stake than assumed, more coins staked across the network, exchange terms and fees, or a wallet that was offline or locked for part of the period.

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

- [When QTUM staking rewards arrive](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-rewards-timing.md)
- [Exchange staking vs Qtum delegation](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-exchange-staking-vs-delegation.md)
- [How to stake QTUM in Qtum Wallet](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-staking.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
