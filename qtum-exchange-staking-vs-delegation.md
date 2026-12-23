![Qtum exchange staking vs delegation guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Exchange Staking vs Qtum Delegation

Compare who holds the tokens, how withdrawal works and where fees appear.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


For the self-custody routes, use the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

There are two common ways to stake QTUM without running a node yourself. Exchange staking means the exchange holds your tokens and stakes them for you. Delegation means you keep your tokens in your own wallet and assign them to a super staker. They look similar from the outside, but they differ in who holds the tokens, how you withdraw them and what risks you take on.

<!-- ARTICLE-BODY-BEGIN -->

## Who holds the tokens in each model

With exchange staking the exchange holds your tokens and stakes them for you. With delegation you keep the tokens in your own wallet and assign them to a super staker. With self-staking you run the node yourself and keep your keys on your machine. The three look similar from the outside; the custody is what differs.

For delegation and self-staking you need the desktop wallet: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

## How you withdraw

Exchange balances follow the exchange's rules: withdrawal limits, network fees and processing times are set by the exchange. Delegation usually runs for a set number of blocks, and you can normally withdraw your tokens when the period ends. Self-staking has no lock-up beyond the network's own rules, and you can move coins when you choose.

The mechanics of assigning stake to a node are in <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-super-staker-guide.md">what a QTUM super staker does</a>.

## Fees and schedules

Exchange staking pays rewards on the exchange's schedule, and its terms can include a fee. Delegation pays out in the staker's rhythm, and the staker takes its published fee. Self-staking pays you directly when your wallet wins a block. Because the terms differ, a payout from one model does not match a calculator built for another.

The estimate gap between a calculator and an exchange payout is explained in <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-calculator.md">Are Qtum staking calculators accurate</a>.

## Which one fits you

Exchange staking is convenient and leaves key management to the exchange. Delegation keeps custody with you and still leans on someone else's node. Self-staking keeps everything with you but needs a computer that stays online and unlocked. Weigh the risks before you choose.

The risk comparison across the three staking models is in <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-risk.md">Is QTUM staking safe</a>.

## FAQ

### Is exchange staking the same as Qtum delegation?

No. In exchange staking the exchange holds the tokens and sets the terms. In delegation your tokens stay in your own wallet and you assign them to a staker.

### Can I move from exchange staking to my own wallet?

Yes. Withdraw QTUM to your own wallet, then stake from the wallet or delegate. Remember the exchange's withdrawal limits and fees.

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

- [What a QTUM super staker does](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-super-staker-guide.md)
- [Are Qtum staking calculators accurate?](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-calculator.md)
- [Is QTUM staking safe?](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-risk.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
