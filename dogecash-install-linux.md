![DogeCash Wallet Linux install guide](assets/dogecash-wallet-article-banner.png)

# How to Install DogeCash Wallet on Linux

Unpack the archive and start the wallet window.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


Pick the Linux archive from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a> so you unpack the current 5.5.2 build.

Download the Linux archive from the DogeCash Wallet v5.5.2 release and unpack it. Open the dogecash-5.5.1 folder, enter bin, and start dogecash-qt; the wallet creates the ~/.dogecash data folder on first run and starts syncing the chain.

<!-- ARTICLE-BODY-BEGIN -->

## Download the Linux archive and unpack it

The Linux download is a .zip archive that holds a compressed .tar.gz folder with the compiled wallet. Get the Linux .zip file from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet download</a> and unpack it into a folder your user owns.

1. Extract the .zip archive.
2. Open the archive inside and extract dogecash-wallet-v5.5.2-linux-gnu.tar.gz.
3. Open the dogecash-5.5.1 folder that appears.
4. Keep the folder in a place you can write to, such as your home folder.

## Start dogecash-qt from the bin folder

1. Open the dogecash-5.5.1 folder.
2. Enter the bin folder.
3. Start the dogecash-qt file.
4. Wait for the wallet window and the status bar.

If the window never appears after you start the file, the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-linux-qt-wont-open.md">Linux Qt window fix</a> covers the dependency check and the missing library message.

## Install the named library on Ubuntu, Debian or Linux Mint

The Linux build runs a dependency check on first launch and names a missing library in its message. Install that library from your distribution packages, then start dogecash-qt again from the bin folder. Ubuntu, Debian and Linux Mint use the same package base, so the library name in the message points to the right package.

## Find the data folder and back up before an upgrade

The first run creates ~/.dogecash in your home folder, the path listed in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-data-directory.md">DogeCash data directory guide</a>. All wallet files, including wallet.dat, live in that folder.

Before you replace an old Linux install, the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-backup.md">DogeCash wallet backup checklist</a> covers wallet.dat and masternode.conf. Copy both files out while the wallet is closed.

## FAQ

### Does the archive install anything for me?

The archive is a self-contained folder with the compiled wallet files. Unpack it, open the folder for your build, and start the launch file; no package manager step is needed.

### Can I run the wallet on a server with no desktop?

The build includes the dogecashd daemon and dogecash-cli for headless machines. For staking controls, the exchange screens and the masternode wizard, the normal route is dogecash-qt.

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

- [DogeCash Linux Qt window fix](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-linux-qt-wont-open.md)
- [DogeCash data directory guide](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-data-directory.md)
- [DogeCash wallet backup checklist](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-backup.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
