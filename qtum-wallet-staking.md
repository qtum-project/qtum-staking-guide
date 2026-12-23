![Qtum Wallet staking guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# How to Stake QTUM in Qtum Wallet

Unlock the wallet, stay online and start staking QTUM from your own machine.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Start from the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it before you stake.

Staking lets QTUM holders take part in securing the Qtum network and earn rewards. In Qtum Wallet staking runs on your own computer: the wallet must be synced, connected and unlocked. Any holder can stake, there is no minimum amount, and the chance of earning rewards grows with the size of your stake.

<!-- ARTICLE-BODY-BEGIN -->

## Who can stake QTUM

Staking is how QTUM holders take part in securing the network. The network chooses block producers from holders who have staked QTUM. Any user can stake: there is no voting, no master nodes and no minimum amount required. Transactions as small as 2 QTUM have created blocks in the past.

Qtum uses proof of stake. For each block the protocol selects a staker with a chance that grows with the coins locked, much like a weighted lottery. No mining hardware is involved.

Start from the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it before you stake.

## Stake from Qtum Wallet in four steps

1. Install and open Qtum Wallet.
2. Let the node fully sync.
3. Unlock the wallet for staking with your passphrase.
4. Keep the wallet running, connected and unlocked.

The unlock step is the one most new stakers miss; the <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-unlock-for-staking.md">guide to keeping Qtum Wallet unlocked for staking</a> explains it.

## What staking pays and when

The network chooses block producers by probability, so rewards arrive irregularly. A large stake earns more often than a small one, but a small stake can still win a block. Rewards appear in the wallet's transaction history.

The full picture of timing is in <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-rewards-timing.md">when QTUM staking rewards arrive</a>.

## Keep the stake healthy

The wallet must stay online and unlocked to stake, so a computer that sleeps or switches off misses chances. Keep the software current and the node synced. A node that has fallen behind cannot stake until it catches up.

If the wallet runs on a small disk, plan the node storage first: <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md">Qtum Wallet full node setup and disk planning</a>.

## FAQ

### Is there a minimum amount to stake QTUM?

No. Any holder can stake and there is no minimum. The chance of earning rewards grows with the size of your stake.

### Do I need to keep Qtum Wallet open to stake?

Yes. Staking happens while the wallet is running, connected to the network and unlocked. A closed wallet does not stake.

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

- [Why Qtum Wallet must stay unlocked to stake](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-unlock-for-staking.md)
- [When QTUM staking rewards arrive](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-rewards-timing.md)
- [Qtum Wallet full node setup](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
