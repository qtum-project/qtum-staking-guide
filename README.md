![Qtum Wallet staking guides and how-tos](assets/qtum-wallet-core-staking-swap-download-hub-banner.png)

# Qtum Staking Guide: Stake QTUM from Qtum Wallet

9 guides on staking QTUM, reward timing, delegation, hardware wallets and staking risk.

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


> Staking runs from your own wallet. These guides keep the node online and the rewards honest.

## What the Qtum staking guides cover

Staking lets QTUM holders take part in securing the Qtum network and earn rewards. In Qtum Core Wallet staking runs on your own computer: the wallet must be synced, connected and unlocked for staking. Any holder can stake, there is no minimum amount, and the chance of earning rewards grows with the size of the stake.

This repository explains each part of that job. The first group covers the staking setup itself and the unlock step that most new stakers miss. The second group explains how rewards arrive over time, what a staking calculator can and cannot tell you, and what to check when no reward appears. The third group compares staking routes: delegating to a super staker, staking through an exchange, and using a hardware wallet. The last guide weighs the risks of each route.

## Stake QTUM from your own wallet

- [How to stake QTUM in Qtum Wallet](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-staking.md) gives the four steps from sync to rewards on your own machine.
- [Unlock Qtum Wallet for staking](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-unlock-for-staking.md) explains why the wallet must stay unlocked and how to unlock for staking only.
- [What a QTUM super staker does](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-super-staker-guide.md) explains the delegation model and how the network runs super stakers.

## Rewards, timing and estimates

- [When QTUM staking rewards arrive](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-rewards-timing.md) explains the probabilistic reward schedule and the waiting time.
- [Are Qtum staking calculators accurate](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-calculator.md) explains what an estimate can and cannot account for.
- [Fix Qtum Wallet with no staking rewards](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-no-rewards.md) lists the checks in order when a long quiet stretch passes.

## Delegation, exchanges and hardware wallets

- [Exchange staking vs Qtum delegation](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-exchange-staking-vs-delegation.md) compares custody, withdrawal and fees between the two routes.
- [Stake QTUM with a Ledger or Trezor](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-hardware-wallet-staking.md) explains the device, firmware and companion app checks.
- [Is QTUM staking safe](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-risk.md) weighs the risks of self-staking, delegation and exchange staking.

## Keeping the stake online

Staking stops when the wallet stops: a sleeping computer, a closed application, a lost connection or a locked wallet all pause rewards. A machine that stays on and plugged in, a node that stays synced and an unlocked wallet for staking are the whole recipe. The guides above name the menu step for each part and the fix when a quiet stretch turns long.

A staking setup is a long game. The wallet signs blocks when the network picks its stake, and the pick is random from block to block, so the reward list fills in over days and weeks rather than minutes. Keep a note of the date when the wallet first started staking, check the transaction history for reward entries, and compare months rather than days. That habit makes the timing guide and the calculator guide easier to read, because both describe averages over a long run.

## Questions people ask

### Is there a minimum amount to stake QTUM?

No. Any holder can stake, and rewards grow with the size of the stake. The staking guide explains how the network selects block producers.

### Do I have to unlock the wallet for staking?

Yes. The wallet must be unlocked for staking, and the unlock dialog offers an option for staking only that keeps sends protected.

### Do exchange staking and delegation work the same way?

No. Exchange staking leaves custody with the exchange, while delegation keeps your coins in your own wallet and assigns them to a staker. The comparison guide sets out the differences.

### Why have I not received a reward yet?

Rewards are probabilistic, so quiet stretches are normal. The timing guide explains the wait, and the no rewards guide lists the checks.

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


## About this guide repository and license

This repository holds the 9 staking guides for Qtum Core Wallet. The application is published in [qtum-wallet](https://github.com/qtum-project/qtum-wallet) under the MIT license. More guides live in [qtum-wallet-guide](https://github.com/qtum-project/qtum-wallet-guide) and [qtum-swap-guide](https://github.com/qtum-project/qtum-swap-guide).
