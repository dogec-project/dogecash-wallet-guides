![DogeCash Wallet address guide](assets/dogecash-wallet-article-banner.png)

# How to Find Your DogeCash Wallet Address and Check a Payment

Copy a receiving address and match it to a transaction ID.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


The <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">current DogeCash Wallet release</a> has the receive, send and address book screens used below.

Open the receive screen in DogeCash Wallet to see your address and copy it. To check a payment, compare the receiving address and the transaction ID on the block explorer; the wallet updates the balance when the chain reaches the block.

<!-- ARTICLE-BODY-BEGIN -->

## Open the receive screen and copy an address

Use the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet download</a> so the receive screen matches this guide.

1. Open DogeCash Core and wait for the window.
2. Open the receive screen.
3. Generate a new address for the payment.
4. Copy the address and send it to the payer.

Each address is single use, so create a new one for each payment. A fresh address lets you match one payment to one address without sharing the same string with every payer.

A DogeCash address works only on the DogeCash network. Pasting a Dogecoin address into the send field is refused, and the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-sent-wrong-coin.md">wrong coin send facts</a> explain what happens when coins travel between two different chains.

## How to send DOGEC and read the transaction ID

1. Open the send screen and paste the receiving address.
2. Enter the amount and review the fee and total.
3. Confirm the send and wait for the wallet to broadcast it.
4. Copy the transaction ID from the transaction list.

Saved contacts in the address book speed up repeat sends, and the coin control view shows which coins a transaction spends. A send to a new address deserves a last look at the first and last characters before you confirm.

## Check a payment on the block explorer

The block explorer shows whether a transaction ID is confirmed and which address received it. Search the explorer for the transaction ID from the sender, and compare the address it paid with the address you copied from the receive screen.

If the explorer shows the payment and the wallet does not, the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-balance-not-showing.md">missing balance fix</a> shows which folder and height to check next. The explorer reads the main chain, so it also confirms a payment while your wallet is still syncing.

Address formats differ between the two networks, as the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-vs-dogecoin.md">DogeCash vs Dogecoin comparison</a> sets out. A DogeCash address never matches a Dogecoin address, and the send screen checks that before it builds the transaction.

## FAQ

### What is a DogeCash wallet address?

A string the wallet generates to receive DOGEC on the DogeCash network. The receive screen shows it with a copy action, and the address book stores the ones you use often.

### How do I create a new receiving address?

Open the receive screen and choose the option for a new address; each address is single use for one payment. Generate a new one per payment so each payer gets a fresh address.

### Why is the block explorer useful while syncing?

The explorer reads the main chain, so it shows a payment confirmed even while your wallet is still downloading blocks. Use it to check a transaction ID without waiting for the local sync to finish.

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

- [DogeCash missing balance fix](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-balance-not-showing.md)
- [DogeCash wrong coin send facts](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-sent-wrong-coin.md)
- [DogeCash vs Dogecoin comparison](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-vs-dogecoin.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
