![DogeCash Wallet macOS install guide](assets/dogecash-wallet-article-banner.png)

# How to Install DogeCash Wallet on macOS

Open the disk image and reach a synced wallet.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


Download the macOS disk image from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a> before you remove an older copy.

Download the macOS disk image from the DogeCash Wallet v5.5.2 release, open it, and drag DogeCash Core into Applications. Open DogeCash Core from Applications; the wallet creates wallet.dat in the DogeCash folder and starts syncing the DOGEC chain.

<!-- ARTICLE-BODY-BEGIN -->

## Download and open the macOS disk image

The release page lists one file per platform, and the macOS .dmg file sits next to the Windows and Linux downloads. Pick the macOS disk image from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">official DogeCash Wallet release</a> and confirm the file name matches the page.

1. Open the downloaded .dmg file.
2. Drag DogeCash Core into the Applications folder.
3. Eject the disk image window.
4. Open DogeCash Core from Applications.

## Clear the macOS warning for the new app

macOS warns when an app comes from a publisher it does not recognise, so the first launch shows a security message. Open System Settings, go to Privacy & Security, and choose Open Anyway for DogeCash Core; the same warning appears on many open-source desktop tools.

Before you open the file, compare its SHA-256 value with the value printed on the release page. The <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md">DogeCash wallet safety check</a> explains the comparison and the values to expect.

## Replace an older macOS build and keep your data

If you already run an older DogeCash build on this Mac, close the wallet before you replace the app. The <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-wallet.md">DogeCash wallet update guide</a> shows the order that keeps the same data folder.

Copy wallet.dat and masternode.conf out of the data folder before any replacement. The <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-backup.md">DogeCash wallet backup checklist</a> lists both files and the safe place to keep them.

## Let the wallet sync after first launch

The first start creates wallet.dat in the DogeCash folder and shows the sync progress in the status bar. The first sync downloads the full chain, so keep the window open until the block height matches the explorer; after that the wallet accepts DOGEC, stakes when unlocked, and opens the exchange screens.

## FAQ

### Which file do I need for macOS?

The macOS disk image with the .dmg extension from the release page. The .exe installer is for Windows and the .zip archive is for Linux.

### Can I use the same wallet on a Mac and a Windows PC?

One wallet.dat belongs to one data folder, so pick one machine for daily use and move the file while the wallet is closed. Keep a recent copy of wallet.dat before any move.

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

- [DogeCash wallet update guide](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-wallet.md)
- [DogeCash wallet backup checklist](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-backup.md)
- [DogeCash wallet safety check](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
