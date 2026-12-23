![DogeCash Wallet backup checklist guide](assets/dogecash-wallet-article-banner.png)

# How to Back Up DogeCash wallet.dat Before an Update

Copy the wallet file and masternode.conf before any change.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


Back up before you move to the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a> so the update starts from a safe copy.

Close DogeCash Core, open the DogeCash data folder, and copy wallet.dat and masternode.conf to another drive. Copy the chain data only if you also want to skip a sync; the wallet file is the part that holds your keys and cannot be recreated.

<!-- ARTICLE-BODY-BEGIN -->

## Copy wallet.dat and masternode.conf out of the data folder

1. Close DogeCash Core completely.
2. Open the DogeCash data folder for your operating system.
3. Select wallet.dat and masternode.conf.
4. Copy both files to a folder on another drive.

The exact path of the folder for Windows, macOS and Linux appears in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-data-directory.md">DogeCash data directory guide</a>. Copy the files while the wallet is closed so the copies are complete.

## Keep a dated copy on a separate drive

Name the backup folder with the date, such as wallet-backup-2026-12, so you can tell an older file from a newer one. Keep the backup on a drive that is not the computer with the wallet, and keep the passphrase apart from the file.

The passphrase protects wallet.dat, so a copied file without the passphrase is not enough to open the wallet. Write the passphrase down somewhere you control before you store the file.

## Put the backup in the update order

Use the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a> for the update that follows the backup.

Where the backup fits in the update order appears in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-wallet.md">DogeCash wallet update guide</a>. Back up first, install the new build over the old one, and keep the data folder in place.

If the new build opens with a problem, the backup copy is the file you place back in the data folder. Restoring a copy takes a minute and needs no console commands.

## Masternode.conf matters too

Wallet.dat holds your keys, and masternode.conf holds the node settings. The <a href="https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-masternode-setup.md">DogeCash masternode setup guide</a> explains why both files belong in the same backup.

A node configuration in masternode.conf includes the server IP, port, collateral transaction ID, output index and private key. Copying the file with wallet.dat keeps the node recoverable without re-entering those values from memory.

## FAQ

### Do I need to back up masternode.conf?

Yes, when the wallet manages a masternode. The file holds the node IP, port, transaction ID, output index and private key, so a lost copy means re-entering the node settings.

### Where should I store the backup?

On a drive that is not the computer with the wallet, in a folder you can find again. The passphrase still protects wallet.dat, so keep the passphrase separate from the file.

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

- [DogeCash data directory guide](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-data-directory.md)
- [DogeCash wallet update guide](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-wallet.md)
- [DogeCash masternode setup guide](https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-masternode-setup.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
