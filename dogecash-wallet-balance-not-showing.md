![DogeCash Wallet balance not showing guide](assets/dogecash-wallet-article-banner.png)

# Why Is My DogeCash Wallet Balance Not Showing?

Find out why the balance reads zero and get the right amount back.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


Move to the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">current DogeCash Wallet release</a> before you trust the balance display.

A missing balance usually means the wallet has not synced, is reading a different data directory, or opened a wallet file without your keys. Install the current release, check the block height, and confirm which folder and wallet.dat the wallet loaded before you restore anything.

<!-- ARTICLE-BODY-BEGIN -->

## Check whether the chain has reached the tip

The balance on screen comes from the local chain data, so a wallet that is still behind shows an incomplete or zero balance. Check the block height in the status bar against the block explorer; a large gap means the node must finish syncing before any balance is meaningful.

A wallet that keeps falling behind needs the full repair order in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-not-syncing.md">DogeCash wallet not syncing fix</a>, not a new wallet file.

## Confirm the folder and wallet file the wallet opened

The wallet reads wallet.dat from the data directory, and a restore to the wrong folder leaves the wallet with a new, empty file. Compare the folder in use with the paths in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-data-directory.md">DogeCash data directory guide</a>, and check the date on wallet.dat inside that folder.

The wallet from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">current DogeCash Wallet release</a> also checks wallet.dat integrity on launch. If it reports a damaged file, stop and replace the file from a backup instead of creating a new wallet.

## Put the correct wallet.dat in place

1. Close DogeCash Core.
2. Copy your archived wallet.dat into the data directory for your system.
3. Start the current release and enter the passphrase when the wallet asks.
4. Wait for the node to reach the block height in the explorer.
5. Confirm the confirmed balance matches the explorer for your addresses.

If you moved from another machine or operating system, the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-restore-wallet-dat.md">wallet.dat restore steps</a> show the folder for each system and how to keep the old file safe. A wallet restored into the correct folder shows the full balance once the chain is current.

## Match the payment to an address and transaction ID

A payment that does not appear yet may simply sit in an unconfirmed block. Open the send and receive screens, copy the receiving address, and look up the transaction ID on the block explorer; the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-address.md">DogeCash wallet address guide</a> shows where both values sit in the wallet.

When the explorer shows the transaction confirmed to your address and the wallet still shows zero, the wallet is reading another data folder or has not reached that block height.

## FAQ

### Why is my transaction not showing?

A payment shows only after the node holds the block that includes it, so check the height first. If the explorer shows the transaction and the wallet does not, confirm the receiving address and the wallet.dat folder in use.

### Why does my balance look wrong while syncing?

The wallet calculates the balance from blocks it has downloaded so far, so a number below the real amount is normal during sync. The balance corrects itself when the status bar height matches the explorer.

<!-- ARTICLE-BODY-END -->

## How to install DogeCash Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe">dogecash-core-wallet-v5.5.2-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `d3f1a7248e4967807580826163dc65447684d12f8fc56bbd4fee596be530ac8a`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg">dogecash-core-wallet-v5.5.2-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `a9b2e0ab2f72476ccf5cdb4746adf9c9d1399321e8e6c02b5f6f47cc924d59b2`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip && unzip -o app.zip && chmod +x dogecash-5.5.1/bin/dogecash-qt && ./dogecash-5.5.1/bin/dogecash-qt
```

Manual install:
1. Download <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip">dogecash-core-wallet-v5.5.2-linux.zip</a>.
2. Extract the archive.
3. Run `dogecash-5.5.1/bin/dogecash-qt`.

Check the download: run the command below and compare the result with `cf144ad96752f18892bc92ab284f9aa7e9db7f9ccdb8eaf03ea224d7d3f49fe9`.

```bash
sha256sum app.zip
```


## Related guides

- [DogeCash wallet not syncing fix](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-not-syncing.md)
- [DogeCash wallet.dat restore steps](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-restore-wallet-dat.md)
- [DogeCash wallet address guide](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-address.md)
- [DogeCash data directory guide](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-data-directory.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
