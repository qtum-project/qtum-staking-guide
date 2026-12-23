![Qtum hardware wallet staking guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Can You Stake QTUM from a Ledger or Trezor?

Check device support, firmware and the companion app before you delegate.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Use the current desktop release alongside the device: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it on the computer you pair with the hardware wallet.

A hardware wallet keeps your private keys on a separate device, so they are not exposed to your computer. Some hardware wallets also allow you to delegate QTUM to a staker without moving the coins off the device. Support varies between devices and between versions of the software that goes with them, so confirm the combination before you start.

<!-- ARTICLE-BODY-BEGIN -->

## Check support before you move coins

A hardware wallet keeps your private keys on a separate device, so they are not exposed to your computer. Some hardware wallets allow you to delegate QTUM to a staker without moving the coins off the device. Start with the device maker's current documentation: look for Qtum by name, the firmware version required and whether delegation is supported, not only sending and receiving.

If the maker does not list Qtum, treat the device as unsupported for staking until you have clear confirmation.

Keep the desktop side current as well: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> on the computer that pairs with the device.

## Confirm firmware and companion app

Hardware wallets usually need two pieces of software: firmware on the device and a companion app on your computer or phone. Both must be on versions that support Qtum delegation. Install the latest versions the device maker recommends, unless a Qtum guide names a specific version, and download companion software only from the maker's official site.

The Qtum side of the job runs through a super staker; <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-super-staker-guide.md">what a QTUM super staker does</a> explains the role.

## Delegate from the device

Set up the device in the usual way and write the recovery words on paper. Never enter those words into a computer, website or phone app; genuine hardware wallets do not ask for recovery words after setup. Connect the device, open the companion app and confirm that it shows the Qtum account you expect. Send a small test amount before you move a large balance.

Then select the Qtum account, choose the delegate option, select a staker and confirm the transaction on the device. Read every screen and check that the amount and destination match your intent. Keep the device connected until the transaction is confirmed.

For most holders, a device paired with delegation sits between two other options; <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-exchange-staking-vs-delegation.md">exchange staking vs Qtum delegation</a> compares custody.

## Verify the delegation afterwards

Check the status in the app and in the transaction history. Confirm that the delegation is active, that the staker is the one you chose and that your balance is unchanged. The general risks of each route are covered in <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-risk.md">Is QTUM staking safe</a>.

## FAQ

### Can I stake QTUM from a Ledger on macOS?

Yes, when the device maker's documentation lists Qtum delegation and both firmware and companion app support it. Confirm the versions before you move coins.

### Why is Qtum missing from my device's app?

Support varies between devices and versions. Check the maker's current documentation; if Qtum is not listed, the device cannot be used for QTUM staking.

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
- [Exchange staking vs Qtum delegation](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-exchange-staking-vs-delegation.md)
- [Is QTUM staking safe?](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-risk.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
