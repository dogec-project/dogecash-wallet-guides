![DogeCash Wallet wrong chain fork warning guide](assets/dogecash-wallet-article-banner.png)

# DogeCash Wrong Chain: Fork Warning and Orphaned Stakes

Get back on the main chain and stop orphaned stake rewards.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


Use the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a>, which carries the fork warning and the staking block on a wrong chain.

A fork warning means your wallet follows a chain that disagrees with the main DogeCash network, so its stakes become orphaned. Install the current release, run Repair to rebuild chain state from a verified snapshot, and leave staking off until your block height matches the explorer.

<!-- ARTICLE-BODY-BEGIN -->

## Why the fork warning appears and stakes turn orphaned

The wallet compares its block height with the chain, and a mismatch triggers the fork warning. Stakes produced on that wrong chain sit on blocks the main network never accepted, so they show as orphaned and never become spendable.

A node can drift onto another chain after it synced through a stale peer or after chain data was copied from an old install. The fork warning is a protection, not an error report about your keys.

## Run Repair from the current build

Install the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a> first so the fork warning and Repair action are present.

1. Close DogeCash Core and copy wallet.dat and masternode.conf to a safe folder.
2. Open DogeCash Wallet 5.5.2 and let the status bar show the current warning.
3. Open the wallet repair view and run the Repair action.
4. Let the wallet rebuild the chain state from the verified snapshot.
5. Wait until the status bar height agrees with the block explorer.

If the node also sits far behind the tip, the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-not-syncing.md">DogeCash wallet not syncing fix</a> covers the general repair order before you return to staking.

## Pause staking until the height matches

The release blocks staking while the wallet is on the wrong chain, so the staking screen stays inactive until the repair completes. Wait for the height to match before you unlock the wallet for rewards; the <a href="https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-staking-guide.md">DogeCash staking guide</a> lists the conditions an unlocked, synced wallet needs.

Unlocking early does not earn on a wrong chain and only adds new orphaned entries to the staking history. Keep the wallet locked until the explorer and the status bar show the same height.

## Recheck balances after the chain settles

A wrong chain also explains balances that look low or missing, as the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-balance-not-showing.md">missing balance fix</a> describes. After the repair, the confirmed balance should return to its normal value once the chain is current.

If old orphaned stakes still appear in your history after the repair, note that those entries stay in the list as a record but do not add spendable coins. New rewards earned after the repair appear as separate entries on the main chain.

## FAQ

### Are my orphaned stakes gone forever?

Orphaned stakes sit on blocks the main chain rejected, so those rewards never become spendable. After the repair, new stakes made on the main chain appear normally in your reward history.

### Why does my height disagree with the explorer?

The explorer reads the main chain while the wallet reads its local chain data. A clear difference means the node drifted onto another chain, and the Repair action rebuilds the local copy from a verified snapshot.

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
- [DogeCash staking guide](https://github.com/dogec-project/dogecash-staking-guides/blob/HEAD/dogecash-staking-guide.md)
- [DogeCash missing balance fix](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-balance-not-showing.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
