![DogeCash Wallet wallet.dat error guide](assets/dogecash-wallet-article-banner.png)

# Fix a DogeCash wallet.dat Error Without the Console

Clear a wallet file error with a backup copy.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


The build from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a> checks wallet.dat on launch and stops with a clear message when the file is damaged.

A wallet.dat error at launch means the wallet file failed its integrity check or cannot be read from that folder. Stop using the file, copy the original to a safe place, restore a backup copy into the data folder, and let DogeCash Wallet 5.5.2 run its launch check again.

<!-- ARTICLE-BODY-BEGIN -->

## What the launch error is telling you

The wallet from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a> reads wallet.dat from the data folder and verifies the file before it opens. An error at that point means the bytes on disk do not match a readable wallet, so the wallet refuses to open it and protects you from writing more data into it.

Move the damaged file out of the folder before anything else. Keep it as it is, because a copy that is not overwritten is the only file a repair tool could ever read later.

## Replace the file from a dated backup

1. Close DogeCash Core completely.
2. Open the data directory and copy the damaged wallet.dat to another folder.
3. Copy your latest backup wallet.dat into the data directory.
4. Start the current build and enter the passphrase.
5. Wait for the chain to sync and check the balance.

The folder and file order appear in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-restore-wallet-dat.md">wallet.dat restore steps</a>, including the folder path for each operating system.

## Keep a dated copy before any repair

A dated copy is the safest repair tool, and the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-backup.md">DogeCash wallet backup checklist</a> keeps it simple. Copy wallet.dat and masternode.conf with the date in the folder name so you can tell a good file from a bad one.

Repeat the backup before every update and before every chain repair. A file that opens today can fail after a crash or a disk problem, and the copy from last week is then the file that brings the wallet back.

## When the file opens but the passphrase fails

If the file itself loads and only the passphrase is missing, the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-forgot-password.md">wallet password recovery facts</a> explain what can and cannot be done. A lost passphrase cannot be rebuilt from any phrase, so try older backups and keep the file safe while you check your notes.

## FAQ

### What causes a wallet.dat error?

The file can be cut short by a crash or a disk problem, or sit in a folder the wallet cannot read. Keep a backup copy on another drive so a damaged file never becomes the only copy.

### Can I fix wallet.dat from the console?

No console command is needed. Restore a backup copy into the data folder and let the launch check read it; if the backup also fails, try an older copy of the file.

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

- [DogeCash wallet.dat restore steps](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-restore-wallet-dat.md)
- [DogeCash wallet backup checklist](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-backup.md)
- [DogeCash wallet password recovery facts](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-forgot-password.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
