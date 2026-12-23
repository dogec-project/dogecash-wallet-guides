![DogeCash Wallet restore wallet.dat guide](assets/dogecash-wallet-article-banner.png)

# How to Restore DogeCash wallet.dat Safely

Recover access with your wallet file and its passphrase.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


Use the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">current DogeCash Wallet release</a> for the launch integrity check that protects wallet.dat.

Close DogeCash Core, copy your backup wallet.dat into the DogeCash data folder for your system, and start the current release. Enter the wallet passphrase when asked; the wallet reads the keys from the file and shows the balance again once the chain reaches the tip.

<!-- ARTICLE-BODY-BEGIN -->

## Find the data folder for your system

Put wallet.dat back into the folder listed in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-data-directory.md">DogeCash data directory guide</a> for your system. The location differs on Windows, macOS and Linux, and a file placed in a folder the wallet does not read shows an empty wallet.

1. Close DogeCash Core completely.
2. Open the data directory for your operating system.
3. Copy your backup wallet.dat into that folder.
4. Start the current DogeCash Wallet build.
5. Enter the passphrase when the wallet asks and wait for the chain to sync.

## There is no seed phrase to type

DogeCash has no seed phrase and no recovery phrase, which the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-seed-phrase.md">seed phrase explainer</a> sets out. The wallet file and its passphrase are the whole restore path, so never share wallet.dat or the passphrase with anyone who offers to help.

Keep more than one copy of wallet.dat on separate drives. One copy in the data folder protects against a mistake; a second copy somewhere else protects against a disk failure.

## When the wallet reports a damaged file

The <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a> runs that integrity check on every start, so a damaged restore is caught early.

If the build rejects the file, use the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-dat-error.md">wallet.dat error repair steps</a> and keep the original untouched while you try the backup copy.

A backup made before the damage is the best file to use. Copy it into the data folder with the wallet closed, then start the wallet again and enter the passphrase.

## If the balance stays at zero

A zero balance after a restore points to the wrong folder or an unfinished sync. The <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-balance-not-showing.md">missing balance fix</a> walks through the height check and the folder check in order.

1. Confirm the wallet shows the expected block height in the status bar.
2. Confirm the wallet.dat in the data folder has the date of your backup.
3. Compare the receiving address in the wallet with the address you used before.

## FAQ

### Does restoring move my coins?

No. Restoring copies a file on your own computer; it sends no transaction and moves nothing on chain. The balance shows again once the wallet reads the file and syncs to the tip.

### Can I restore a backup from another computer?

Yes. Copy wallet.dat from the old machine, place it in the data folder on the new machine, and enter its passphrase. The keys inside the file are the same on both machines.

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
- [DogeCash seed phrase explainer](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-seed-phrase.md)
- [DogeCash wallet.dat error repair](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-dat-error.md)
- [DogeCash missing balance fix](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-balance-not-showing.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
