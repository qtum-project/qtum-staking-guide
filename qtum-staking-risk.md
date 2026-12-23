![Qtum staking risk guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Is QTUM Staking Safe?

See where the real risks sit in self-staking, delegation and exchanges.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Stake with the official build: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it from the project release page.

Staking does not transfer ownership of your coins, and the network does not take them from you. The risks sit in your setup and in the model you choose: the security of your computer and passphrase for self-staking, the reliability of the node for delegation and the terms of the operator for exchange staking.

<!-- ARTICLE-BODY-BEGIN -->

## The key risk is your own setup

With self-staking you hold the keys, so the safety of the stake depends on your computer and your passphrase. Malware on an unlocked machine can reach the wallet; a weak passphrase makes a copied file easier to open. Use a computer you control and a strong, unique passphrase.

Stake with the official build: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

## Custody risk in delegation and exchanges

Delegation keeps your coins in your wallet but relies on the staker's uptime and terms. Exchange staking moves custody to the exchange: you trust it to hold the tokens, set the schedule and honour withdrawals. Neither route gives you control of a node you do not run.

The custody difference is set out in <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-exchange-staking-vs-delegation.md">exchange staking vs Qtum delegation</a>.

Before delegating, check the staker's record; <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-super-staker-guide.md">what a QTUM super staker does</a> lists what to review.

## Protect the wallet itself

Encrypt the wallet and keep the recovery phrase offline. Never enter the phrase into a website or chat. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-encrypt.md">steps to encrypt Qtum Wallet</a> cover the passphrase, and the same passphrase protects the wallet file from a casual copy.

## Make a plan you can keep

Staking that stops because the computer sleeps earns nothing. Choose between self-staking with a machine that stays on and delegation to a node that runs reliably. Update the wallet after network upgrades, and review the results over months rather than days.

## FAQ

### Is QTUM staking safe?

No staking route is risk-free. Self-staking depends on your computer and passphrase; delegation depends on the staker; exchange staking depends on the exchange. Keep the phrase private and verify the software.

### Can staking lose my coins?

Staking does not transfer ownership, but a compromised computer or passphrase can. That is why the wallet needs encryption and the phrase stays offline.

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

- [Exchange staking vs Qtum delegation](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-exchange-staking-vs-delegation.md)
- [What a QTUM super staker does](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-super-staker-guide.md)
- [Encrypt your Qtum Wallet with a passphrase](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-encrypt.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
