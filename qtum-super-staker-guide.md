![Qtum super staker delegation guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# What Is a QTUM Super Staker and How Delegation Works

How delegation assigns your stake to a node without giving up your keys.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Delegation works with the current software: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it before you delegate.

A super staker is a node that runs staking on behalf of several holders. Holders keep their coins in their own wallet and assign them to the staker through delegation. The staker validates blocks with the combined weight and shares the rewards according to its published terms.

<!-- ARTICLE-BODY-BEGIN -->

## What a super staker does

A super staker is a node that runs staking on behalf of several holders. Holders keep their coins in their own wallet and assign them to the staker through delegation. The staker validates blocks with the combined weight and shares the rewards according to its published terms.

Delegation works with the current software: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

## How delegation works for the holder

You keep ownership of your tokens. You delegate from your own wallet, usually for a set number of blocks, and you can normally withdraw the tokens when the delegation period ends. You do not give the staker your keys or your recovery phrase.

Delegation and self-staking are the two ways to stake without an exchange; the <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-staking.md">guide to staking QTUM in Qtum Wallet</a> covers self-staking.

## Choose a super staker with care

You rely on the staker to run its node reliably. Check its uptime record, its fee and its published terms before you delegate. A staker that goes offline earns nothing for its delegators, so a small fee on an unreliable node can cost more than a larger fee on a steady one.

For the risks on each side, see <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-exchange-staking-vs-delegation.md">exchange staking vs Qtum delegation</a>.

Hardware-wallet holders can delegate too; the <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-hardware-wallet-staking.md">guide to staking QTUM from a hardware wallet</a> covers device checks.

## Self-staking compared with delegation

Self-staking keeps everything on your own machine and needs no third party, but the wallet must stay online and unlocked. Delegation lets a node run the staking while your coins stay in your wallet. Exchange staking is a third product: the exchange holds the tokens and sets the terms.

## FAQ

### Do I give up ownership when I delegate?

No. Your coins stay in your own wallet and you keep your keys. Delegation assigns your weight to the staker for a period.

### Is the reward shared with the super staker?

Yes. The staker takes its published fee from the rewards and the rest goes to the delegators in proportion to their stake.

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
- [Can you stake QTUM from a Ledger or Trezor?](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-hardware-wallet-staking.md)
- [How to stake QTUM in Qtum Wallet](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-staking.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
