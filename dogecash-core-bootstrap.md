![DogeCash Core bootstrap guide](assets/dogecash-wallet-article-banner.png)

# How to Use the DogeCash Core Bootstrap

Seed a new DogeCash node and reach the chain tip faster.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


Start from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet download</a> so the Repair action and the launch integrity check are in place.

A bootstrap seeds a new DogeCash node with a copy of the chain so it starts near the tip instead of downloading every block. In DogeCash Wallet 5.5.2 the Repair action rebuilds chain state from a verified snapshot for the same result, and a manual bootstrap copy also works from the data directory.

<!-- ARTICLE-BODY-BEGIN -->

## What a DogeCash bootstrap does

A bootstrap is a copy of blocks from the DogeCash chain. A new node reads that copy at start, then connects to peers and downloads only the blocks added after the copy was made.

The current wallet from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">official DogeCash Wallet release</a> takes the same shortcut through the Repair action, which rebuilds chain state from a verified snapshot. Both paths leave wallet.dat and your keys untouched, so neither one changes which coins belong to the wallet.

## Rebuild from the verified snapshot

1. Close DogeCash Core and back up wallet.dat and masternode.conf.
2. Open the current DogeCash Wallet 5.5.2 build.
3. Open the wallet repair view and run the Repair action.
4. Wait while the wallet rebuilds chain state from the verified snapshot.
5. Leave the window open until the status bar height reaches the tip.

If the node still lags after the rebuild, follow the full order in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-not-syncing.md">DogeCash sync troubleshooting steps</a> before you add another chain copy.

## Place a bootstrap file in the data directory

1. Close the wallet completely.
2. Copy your bootstrap file into the data directory.
3. Start the current DogeCash Wallet build.
4. Let the node read the copy and connect to peers.
5. Watch the status bar until the height matches the explorer.

The folder is the same one shown in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-data-directory.md">DogeCash data directory locations</a>, and a wrong folder leaves the node downloading from zero. On Windows the folder sits under the user application data area, on macOS under the user library, and on Linux in the home folder.

## Finish the sync on a fresh Linux machine

A new machine has no data directory until the wallet starts once, so install the build before you copy any chain data. For a machine that starts from an empty disk, the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-install-linux.md">DogeCash Linux install steps</a> cover unpacking the archive and the first launch.

Do not copy a bootstrap file from a source you cannot identify. A copy from another chain or from a forked node brings the fork warning back, and the Repair action is the faster way to a clean state.

## FAQ

### Is a bootstrap file the same as wallet.dat?

No. A bootstrap holds chain blocks only, while wallet.dat holds your keys and passphrase. Replacing chain data gives a wallet no new keys, so keep your own wallet.dat and restore it into the same folder.

### How do I know the bootstrap copy is complete?

Let the current release check the files it loads at start, then watch the block height climb in the status bar toward the tip. If the height stops early, run the Repair action instead of adding a second copy.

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
- [DogeCash data directory locations](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-data-directory.md)
- [DogeCash Linux install steps](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-install-linux.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
