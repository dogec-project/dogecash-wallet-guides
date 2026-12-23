![DogeCash Wallet update without losing rewards guide](assets/dogecash-wallet-article-banner.png)

# Update DogeCash Without Losing Staking Rewards

Keep your staking history intact when you move to 5.5.2.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


Install the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a> over the old build and keep the data folder in place so the upgrade reads your existing wallet.

Updating to DogeCash Wallet 5.5.2 keeps your keys and staking history when you leave wallet.dat in the data folder and install the new build over the old one. Copy wallet.dat and masternode.conf to a backup first, then let the new build read the same folder and finish syncing before you unlock for staking.

<!-- ARTICLE-BODY-BEGIN -->

## Copy wallet.dat and masternode.conf first

The backup is what makes the update safe if anything goes wrong. The pre-upgrade check in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-backup.md">DogeCash wallet backup checklist</a> covers both wallet.dat and masternode.conf and shows where to keep them.

Do not delete the old data folder after the install. The new build reads wallet.dat, the staking ledger and the reward history from that same folder, so a removed folder means a wallet with no keys and no history.

## Install the release that migrates the data folder

Install the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">current DogeCash Wallet release</a> over the old folder and leave wallet.dat where it is.

1. Close the old wallet and confirm the backup copies exist.
2. Install DogeCash Wallet 5.5.2 over the old build for your system.
3. Open the wallet and let the launch check read wallet.dat.
4. Wait for the status bar height to match the block explorer.

The normal step order sits in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-wallet.md">DogeCash wallet update guide</a>, which also covers the case where the new build opens another folder.

## Unlock for staking after the height reaches the tip

Staking runs only when the wallet is unlocked, open and fully synced. Wait for the height to match the explorer, then unlock; the <a href="https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-staking-guide.md">DogeCash staking guide</a> lists the conditions an earning wallet needs.

Locking or closing the wallet stops staking, so leave the window open after the unlock. The first rewards after an update arrive under the same rules as before, with the usual confirmations before they can be spent.

## Check the reward history after the move

Open the reward history and the CSV export after the update. The <a href="https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-staking-rewards-history.md">staking rewards history guide</a> shows where the reward ledger, the transaction list and the CSV export sit in the wallet.

Compare the latest rows with what you saw before the update. Rewards earned before the update stay in the ledger under their own dates and blocks, so the history reads as one continuous list.

## FAQ

### Will updating lose my staking rewards?

No. Rewards already credited stay with the wallet.dat you keep, and the new build reads the same staking ledger from the data folder. Unlock the wallet again once the chain is synced to resume earning.

### Why are my staking rewards not showing after an update?

The new build shows the full history only after it reaches the chain tip. If the wallet opened a fresh data folder, close it and start the build with the folder that holds your wallet.dat.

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

- [DogeCash wallet backup checklist](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-backup.md)
- [DogeCash wallet update guide](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-wallet.md)
- [DogeCash staking guide](https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-staking-guide.md)
- [DogeCash staking rewards history guide](https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-staking-rewards-history.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
