![DogeCash Wallet wallet not syncing guide](assets/dogecash-wallet-article-banner.png)

# DogeCash Wallet Not Syncing: Step-by-Step Fix

Get a stalled DogeCash wallet back to the chain tip.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


Start with the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">current DogeCash Wallet release</a> so every step below matches the build you run.

A DogeCash wallet stops syncing when it runs an old build, holds damaged chain data, or cannot reach peers. Install version 5.5.2, let the status bar reconnect, and use the Repair action to rebuild chain state from a verified snapshot when the height still lags. Keep wallet.dat safe throughout.

<!-- ARTICLE-BODY-BEGIN -->

## Why the status bar sits one year behind

The status bar shows sync progress and block height, so a height that stays far below the tip tells you the node lost contact with the live chain. When the display reads No Information near 1.9M blocks, the node has stopped following the network, and the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-stuck-19m-blocks.md">wallet stuck at 1.9M blocks fix</a> covers that exact failure.

Common causes behind a stalled height:

- An old wallet build that cannot read the current chain rules.
- Chain data copied from another machine or from a forked node.
- A first sync that was closed before it finished.
- A firewall or router that blocks connections on port 56740.
- A system clock set far away from the correct date.

## Repair the node without touching wallet.dat

The Repair action works on chain data only. Your keys stay in wallet.dat and masternode.conf, so copy both files out before you change anything. The folder path for each system is listed in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-data-directory.md">DogeCash data directory guide</a>; copy wallet.dat and masternode.conf to a safe location.

1. Close DogeCash Core completely.
2. Open the current build and start the wallet.
3. Open the wallet repair view and run the Repair action.
4. Let the wallet rebuild chain state from the verified snapshot.
5. Keep the window open while the status bar height climbs.

## Move off an old build before the rebuild

If the node runs a build from an earlier year, the old version cannot follow the current chain no matter how long you wait. Follow the safe order in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-wallet.md">DogeCash wallet update steps</a>, and keep your existing wallet.dat in place during the swap.

A clean start removes most sync stalls, so install the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet download</a> before you rebuild the chain. The current build also checks wallet.dat integrity when it launches, which catches a damaged file early.

If the wallet reports damage in the wallet file instead of a sync stall, use the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-dat-error.md">wallet.dat error repair steps</a> rather than clearing chain data.

## Check progress without guessing

After the repair, the status bar height should move toward the tip and the peer count should settle above zero. Leave the wallet open until the height matches the explorer, then unlock it for staking only after the chain is current. A node that still lags after a repair usually has no usable peer connection, so check outgoing access to port 56740 next.

## FAQ

### Why does the wallet say it is not connected?

Not connected means the node has no usable peer yet, often right after a restart or on a network that blocks port 56740. Run the Repair action first, then confirm the firewall lets the wallet make outgoing connections and restart DogeCash Core.

### How long should a first DogeCash sync take?

A first sync downloads the full chain, so the time depends on your connection and disk speed. Watch the block height in the status bar rise; the wallet is done when the height matches the current tip.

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

- [DogeCash wallet stuck at 1.9M blocks](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-stuck-19m-blocks.md)
- [DogeCash wallet update steps](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-wallet.md)
- [DogeCash data directory locations](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-data-directory.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
