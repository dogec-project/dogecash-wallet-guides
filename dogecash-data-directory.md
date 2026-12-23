![DogeCash Wallet data directory locations guide](assets/dogecash-wallet-article-banner.png)

# Where Is the DogeCash Data Directory?

Find the folder that holds wallet.dat on each system.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


The build from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">current DogeCash Wallet release</a> creates the standard folder on its first run.

The DogeCash data directory is `%APPDATA%\DogeCash` on Windows, `~/Library/Application Support/DogeCash` on macOS, and `~/.dogecash` on Linux. The wallet creates the folder on first run and keeps wallet.dat, masternode.conf and the chain data inside it.

<!-- ARTICLE-BODY-BEGIN -->

## The folder path on Windows

On Windows the wallet stores its data in `%APPDATA%\DogeCash`, which is the Roaming folder inside your user AppData directory. Open the Run box from the Start menu and enter `%APPDATA%` to open the folder that holds DogeCash, then open the DogeCash folder inside it.

In File Explorer the same path appears under your user folder as AppData, Roaming, DogeCash. The AppData folder is hidden by default, so show hidden items or paste the path into the address bar.

## The folder path on macOS

On macOS the wallet stores its data in `~/Library/Application Support/DogeCash`. In Finder, open your home folder, then Library, then Application Support, then DogeCash.

The Library folder is hidden in newer Finder versions. Hold Option and open the Go menu, or paste the path into Go to Folder, to reach the DogeCash folder.

## The folder path on Linux

On Linux the wallet stores its data in `~/.dogecash`, a hidden folder in your home directory. In the file manager, turn on hidden files with Ctrl+H, or open the folder directly by its path.

The first run creates the folder with the permissions of your user account. The wallet needs write access to this folder to save blocks, the staking ledger and the wallet file.

## What sits inside the folder

The build from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">official DogeCash Wallet release</a> creates this folder with the right permissions on first run.

Wallet.dat holds your keys and passphrase protection, masternode.conf holds node settings, and the chain data fills the rest of the folder. The staking ledger and the reward history live here too, so this folder is the one to copy before a change.

Placing a backup file in this folder is the full restore path, covered in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-restore-wallet-dat.md">wallet.dat restore steps</a>. The wallet reads wallet.dat from the data directory at start, so the file must sit in this folder and carry the name wallet.dat.

## Copy the files out before an update

The <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-backup.md">DogeCash wallet backup checklist</a> lists the files to copy out of this directory before an update. Copy wallet.dat and masternode.conf while the wallet is closed.

The folder stays in place during an upgrade, which the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-wallet.md">DogeCash wallet update guide</a> explains. A new install reads the same data directory for your user, so your keys and history remain available after the update.

Damage inside the directory also stalls sync, and the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-not-syncing.md">DogeCash wallet not syncing fix</a> shows how the Repair action rebuilds chain state while wallet.dat stays untouched.

## FAQ

### Where is my wallet.dat?

Inside the DogeCash data directory for your system, beside masternode.conf and the chain data. Copy it out while the wallet is closed before any update or restore.

### Why does the wallet open a different folder after a move?

The wallet always uses the standard folder for the current user on that computer. A file left in an older user profile or on another drive stays outside that folder until you copy it back.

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
- [DogeCash wallet update guide](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-wallet.md)
- [DogeCash wallet not syncing fix](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-not-syncing.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
