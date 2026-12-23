![DogeCash Wallet install and repair guides](assets/dogecash-wallet-staking-proof-of-stake-desktop-hub-banner.png)

# DogeCash Wallet Guides

Install, sync, update, back up and restore the official DogeCash desktop wallet.

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


> Every guide below starts with the same first step: install the current DogeCash Wallet release.

## Which wallet problem this guide set solves

These guides cover the DogeCash Core desktop wallet on Windows, macOS and Linux, from the first install to a working exchange or bank withdrawal. They are written for a holder who has a concrete problem in front of them: a wallet stuck behind the chain, a balance that reads zero, a wallet.dat error, an update that could lose rewards, or an exchange screen that needs a first walkthrough. Each article opens with the short answer, then gives the steps in the order the wallet expects, and ends with the next action. The wallet is free, open source under the MIT license, and keeps your keys in wallet.dat with a passphrase, so several guides explain backup and restore with that file in plain words.

## Install, first run and Linux setup

- [How to Install DogeCash Wallet on Windows](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-install-windows.md) covers the Windows installer, the security prompt and the first wallet.dat.
- [How to Install DogeCash Wallet on macOS](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-install-macos.md) walks through the disk image, the Applications folder and the first launch.
- [How to Install DogeCash Wallet on Linux](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-install-linux.md) explains the archive layout and the dogecash-qt launch file.
- [DogeCash Qt Window Won't Open on Linux: Dependency Fix](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-linux-qt-wont-open.md) names the missing library that stops the wallet window on Ubuntu, Debian and Linux Mint.

## Sync repair and wrong chain fixes

- [DogeCash Wallet Not Syncing: Step-by-Step Fix](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-not-syncing.md) covers the repair order for a node that falls behind the chain.
- [DogeCash Wallet Stuck at 1.9M Blocks or No Information](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-stuck-19m-blocks.md) handles the specific freeze at 1.9M blocks and the No Information status.
- [DogeCash Wrong Chain: Fork Warning and Orphaned Stakes](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-fork-warning.md) explains the fork warning and why staking pauses on a wrong chain.
- [Why Is My DogeCash Wallet Balance Not Showing?](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-balance-not-showing.md) separates a sync problem from a data folder problem.
- [How to Use the DogeCash Core Bootstrap](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-core-bootstrap.md) compares a manual bootstrap copy with the Repair snapshot in the current wallet.

## Update, backup and wallet.dat recovery

- [How to Update DogeCash Wallet to the Latest Version](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-wallet.md) gives the normal update order that keeps your keys and history.
- [Update DogeCash Without Losing Staking Rewards](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-update-without-losing-rewards.md) covers the backup check and the point where staking resumes after an update.
- [How to Back Up DogeCash wallet.dat Before an Update](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-backup.md) lists the files to copy and where to keep them.
- [How to Restore DogeCash wallet.dat Safely](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-restore-wallet-dat.md) places the backup file in the right folder for each system.
- [Fix a DogeCash wallet.dat Error Without the Console](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-dat-error.md) replaces a damaged file from a dated backup.
- [Where Is the DogeCash Data Directory?](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-data-directory.md) lists the folder path on Windows, macOS and Linux.
- [Does DogeCash Have a Seed Phrase? Restore Facts](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-seed-phrase.md) explains why wallet.dat and its passphrase are the whole restore path.
- [Forgot Your DogeCash Wallet Password? What Can Be Recovered](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-forgot-password.md) states the honest limits and the backup options that remain.

## Addresses, exchange and bank cash-out

- [How to Find Your DogeCash Wallet Address and Check a Payment](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-address.md) covers receive and send screens, single-use addresses and the block explorer.
- [How to Exchange DOGEC to USDT in DogeCash Wallet](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-exchange-usdt.md) shows the exchange screen, rates, fees and limits in version 5.5.2.
- [DogeCash Bank Cash-Out: Withdraw Fiat to Your Bank Account](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-bank-cash-out.md) continues from the conversion to a bank withdrawal in fiat.

## Common problems and quick fixes

| Symptom | First fix |
| --- | --- |
| Status bar stuck or behind | Install the current release, then run Repair in the wallet repair view |
| Balance reads zero | Check the chain height first, then confirm the wallet.dat folder |
| Wallet.dat error on launch | Replace the file from a dated backup copy |
| Missing exchange screen | Update to version 5.5.2 from the release page |

## Questions people ask

### Do these guides work on all three systems?

Yes. Each guide names the folder and the installer for Windows, macOS and Linux, so the steps match the system you use. The release page lists one file per platform in the download table above.

### Which guide should I read first?

Start with the guide that matches your symptom, such as the [DogeCash wallet not syncing fix](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-not-syncing.md) for a stalled chain. For a fresh install, begin with the guide for your operating system.

### Is the wallet free to use?

Yes. DogeCash Wallet is free, open source under the MIT license, and needs no account, no email and no custodian. Your keys stay in wallet.dat on your computer.

## About and license

These guides describe the official DogeCash Core desktop wallet for the DOGEC network, developed on the dogec-project GitHub account. The wallet and its documentation are released under the MIT license, with the full license text in the main repository COPYING file.
