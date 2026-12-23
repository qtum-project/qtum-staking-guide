![Qtum staking no rewards fix guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# No QTUM Staking Rewards After an Update: How to Fix It

Check version, unlock state and sync before you blame the stake.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Install the current release first: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and update over the old copy; your keys and balance stay.

Staking that stops after an update usually comes down to one of three things: an old wallet that needs the new release, a wallet that is locked or offline, or a node that has fallen behind the chain. Work through the checks in order and give the network a fair stretch of time before you conclude that rewards are missing.

<!-- ARTICLE-BODY-BEGIN -->

## Start with the software version

After a network upgrade, an old wallet can stop earning until you update. Install the current release first, reopen the wallet and watch for the sync to finish.

You can <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it over the old copy; your keys and balance stay.

## Check unlock, sync and connection

Staking needs the wallet online, connected and unlocked. A locked wallet, a sleeping computer or a node that has fallen behind will not stake. Confirm the unlock state with the <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-unlock-for-staking.md">steps to unlock Qtum Wallet for staking</a>.

If the node is behind, the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-not-syncing.md">fixes for Qtum Wallet not syncing</a> cover how to get it moving again.

## Check the stake and the network

Confirm that the coins are still in the staking wallet and not moved to another address. Remember that rewards are probabilistic: a long quiet gap can happen to any staker. Compare your results over a month or more.

The expected rate and variation are explained in <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-rewards-timing.md">when QTUM staking rewards arrive</a>.

## When delegation or exchange terms apply

If you delegated to a super staker or staked through an exchange, the operator's uptime, fee and schedule decide your payouts. Check the staker's published status and terms before you conclude your wallet has a fault.

## FAQ

### Why did staking stop after a hard fork?

Older software can stop earning after a network upgrade. Install the current release, let the node sync and keep the wallet unlocked and online.

### Is a long gap between rewards normal?

Yes. Staking rewards are probabilistic and can arrive in clusters. Compare results over a month or more, and check that the wallet stayed online and unlocked.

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
- [Qtum Wallet not syncing: fix a stuck sync](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-not-syncing.md)
- [When QTUM staking rewards arrive](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-rewards-timing.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
