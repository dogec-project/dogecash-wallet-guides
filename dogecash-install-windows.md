![DogeCash Wallet Windows install guide](assets/dogecash-wallet-article-banner.png)

# How to Install DogeCash Wallet on Windows

Run the Windows installer and reach a synced wallet in a few steps.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


Get the Windows installer from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a> so you install the current 5.5.2 build.

Download the Windows installer from the DogeCash Wallet v5.5.2 release, run the file, and finish the setup wizard. Open DogeCash Core from the Start menu; the wallet creates wallet.dat on first run and starts syncing the DOGEC chain.

<!-- ARTICLE-BODY-BEGIN -->

## Get the Windows installer from the official release

The release page lists the installer for Windows, macOS and Linux with the file names in the download table above. Pick the Windows .exe file from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a>, and confirm the file name and the published SHA-256 value on the release page before you open it.

If you already run an older build on this computer, the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-wallet.md">DogeCash wallet update guide</a> shows how to keep your data during the move.

Backup first is the rule either way, and the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-backup.md">DogeCash wallet backup checklist</a> lists the files to copy out.

## Run the installer and open DogeCash Core

1. Double-click the downloaded Windows installer.
2. Follow the setup wizard until it finishes.
3. Open DogeCash Core from the Start menu.
4. Wait for the wallet window and the status bar to appear.

The installer places the full-node wallet on the disk; the wallet is free, open source under the MIT license, and needs no account or email.

## Read the Windows security prompt

Windows warns about applications from publishers it does not recognise, and that prompt appears for this installer. Check that the file name matches the release page and that its checksum matches the published value, then choose the option that continues the setup.

The <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md">DogeCash wallet safety check</a> explains how to compare the file against the release values and why the warning appears on many open-source desktop tools.

## Let first-run setup create wallet.dat and sync

On first start the wallet creates wallet.dat in the DogeCash data folder and shows the sync status bar. The first sync downloads the full chain, so keep the window open; the block height in the status bar rises until it matches the explorer. After that, the wallet accepts DOGEC, stakes when unlocked, and opens the exchange screens.

## FAQ

### Which file do I need for Windows?

The Windows .exe installer from the DogeCash Wallet release page. The .dmg file is for macOS and the .zip archive is for Linux, so the Windows installer is the only file you run.

### How do I update an older Windows install?

Download the new installer, close the old wallet, and install the current build over it while your wallet.dat stays in the data folder. The wallet opens the same data folder and continues from your existing keys and history.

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
