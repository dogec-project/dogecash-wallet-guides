![DogeCash Wallet stuck 1.9M blocks guide](assets/dogecash-wallet-article-banner.png)

# DogeCash Wallet Stuck at 1.9M Blocks or No Information

Clear a No Information status and reconnect to the current chain.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


Run the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">current DogeCash Wallet release</a> before you rebuild anything, because older builds cannot read the newer chain state.

A wallet frozen at 1.9M blocks with No Information runs an old build or chain data that cannot follow the live network. Install DogeCash Wallet 5.5.2, keep wallet.dat, rebuild chain state with the Repair action, and compare the block height with the explorer before you stake again.

<!-- ARTICLE-BODY-BEGIN -->

## What No Information at 1.9M blocks means

No Information in the status bar means the node cannot state a current block height, so the wallet cannot show a balance it trusts. A stop near 1.9M blocks points to chain data or a build from before the current chain rules, not to a wrong password or a missing wallet file.

The wider recovery order for a lagging node sits in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-not-syncing.md">DogeCash wallet not syncing fix</a>, and the points below are the short version for this height.

## Rebuild the chain state with the Repair action

The <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">current DogeCash Wallet release</a> carries the Repair action used in these steps.

1. Close DogeCash Core and copy wallet.dat and masternode.conf out of the data folder.
2. Open the current DogeCash Wallet 5.5.2 build on the same machine.
3. Open the wallet repair view and run the Repair action.
4. Let the wallet rebuild chain state from the verified snapshot.
5. Keep the wallet open while the status bar climbs toward the tip.

If you still keep an older install on the disk, the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-wallet.md">DogeCash wallet update guide</a> shows how to move off it without losing data.

## Put wallet.dat back in the right folder

After the rebuild, the wallet must read the same data directory that holds your wallet.dat. If you moved the file, follow the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-restore-wallet-dat.md">wallet.dat restore steps</a> and start the current build once more.

A fresh install creates the standard folder on first run, and the folder differs by operating system. Copy your saved wallet.dat into that folder while the wallet is closed, then reopen the wallet and wait for the height to finish loading.

## Compare your height with the explorer after recovery

A recovered node should agree with the block explorer within a few blocks. If the height still disagrees after the rebuild, the node may be following another chain, and the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-fork-warning.md">wrong chain fork warning guide</a> explains what the fork check shows and how Repair fixes it.

Once the height matches, the balance reflects the chain again and staking can start. Do not unlock the wallet for staking while the height is still behind or the fork warning is visible.

## FAQ

### What does No Information mean in the DogeCash wallet?

The status means the node cannot report a block height or a usable connection state, so the balance on screen is not reliable. Treat it as a sync fault and rebuild the chain state rather than changing the wallet passphrase.

### Do I lose coins when I rebuild chain state?

No. Chain data is only a local copy of public blocks; wallet.dat holds your keys and stays in the data folder. Copy wallet.dat out before the rebuild and put it back in the same folder.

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
- [DogeCash wallet update guide](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-wallet.md)
- [DogeCash wallet.dat restore steps](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-restore-wallet-dat.md)
- [DogeCash wrong chain fork warning](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-fork-warning.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
