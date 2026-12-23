![Qtum staking rewards timing guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# When Do QTUM Staking Rewards Arrive?

Understand why rewards are probabilistic and how to read the intervals.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


The behaviour comes from the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> so the staking code matches the network.

Staking rewards on Qtum are probabilistic. The network selects block producers from among stakers, and your chance of being chosen depends on your stake compared with the rest of the network. Rewards do not arrive on a fixed timetable: you may wait through a quiet gap and then see several arrive close together. Over a long period, rewards tend to follow the expected rate for your stake size.

<!-- ARTICLE-BODY-BEGIN -->

## Why staking rewards are irregular

Staking rewards on Qtum are probabilistic. Each time a block is produced, the network selects which staker is eligible, and your chance of being chosen depends on your stake compared with the rest of the network. Over many blocks your share follows the expected rate; over a few days you can get nothing and then several rewards close together.

The scheduling behaviour comes from the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> so the staking code matches the network.

## Read an expected interval correctly

Calculators often show an expected interval such as one reward every few days. That is an average, not a schedule. It tells you how often rewards arrive on average if the network and your stake stay the same. It does not tell you when the next reward arrives.

Why the gap matters is explained in <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-calculator.md">Are Qtum staking calculators accurate</a>.

## Check whether a reward is really late

Rewards appear in the wallet's transaction history. Compare the dates and amounts over a month or a quarter rather than a few days. For a gap that looks unusual, confirm that the wallet was online and unlocked, that the node is fully synced and that the stake is still active.

If the wallet has been locked or offline, the <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-unlock-for-staking.md">steps to unlock Qtum Wallet for staking</a> cover the correct sequence.

If the gap persists with the wallet online, the <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-no-rewards.md">fix for Qtum Wallet with no staking rewards</a> walks through the checks.

## Factors that change your rewards

The size of your stake and the total amount staked across the network set your share. Network upgrades can change how rewards are calculated. If you delegate, the staker's fee and uptime also affect what you receive. Your wallet must be online and unlocked for staking to take place.

## FAQ

### How often are QTUM staking rewards paid?

There is no fixed schedule. Rewards are probabilistic and can arrive in clusters with quiet gaps between them; over a long period the average follows your share of the stake.

### Why did I get several rewards in one day?

The selection process is random per block. A cluster of wins in a short window is normal and does not mean something changed in the wallet.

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

- [Are Qtum staking calculators accurate?](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-calculator.md)
- [Why Qtum Wallet must stay unlocked to stake](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-unlock-for-staking.md)
- [No staking rewards after an update](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-no-rewards.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
