![DogeCash Wallet exchange to USDT guide](assets/dogecash-wallet-article-banner.png)

# How to Exchange DOGEC to USDT in DogeCash Wallet

Convert DOGEC without leaving the desktop wallet.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


The exchange feature ships in the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a>, so use version 5.5.2 for the steps below.

Version 5.5.2 includes in-wallet exchange from DOGEC to USDT, USD, EUR or GBP. Open the exchange screen in DogeCash Wallet, choose the asset you want, enter the amount, review the rate, fee and limits shown on screen, and confirm the conversion.

<!-- ARTICLE-BODY-BEGIN -->

## Open the exchange screen and choose USDT

The exchange screen comes from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a> and runs inside the wallet.

1. Open DogeCash Core and wait for the wallet window.
2. Open the exchange screen from the wallet.
3. Choose USDT as the asset to receive.
4. Enter the DOGEC amount you want to convert.

Start with the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md">official wallet check</a> so you know the build on your computer is the project release before you move funds. The exchange runs inside the wallet and needs no browser window or exchange account.

## Read the rate, fee and limits before you confirm

The exchange screen shows the current rate, the fee and the limits for the pair before you confirm. Read those values on screen each time, because they change with the amount and the market.

Review the amount you receive beside the amount you spend, then confirm the conversion. The wallet records the exchange in the transaction list so the trade stays visible beside your other history.

## Choose USDT, USD, EUR or GBP

USDT keeps the value in a stablecoin while it sits in the wallet. Choosing USD, EUR or GBP converts straight to a fiat currency instead, which suits a withdrawal to a bank account.

You can also convert to USDT first and move to fiat later. The exchange screen accepts any of the four assets, so pick the one that matches your next step.

## From USDT to a bank account

For a fiat withdrawal, continue with the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-bank-cash-out.md">DogeCash bank cash-out steps</a>. That journey takes your bank details after the conversion and sends the fiat amount to your account.

Only the official desktop wallet carries the exchange screen, while a similar name does not; the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/which-dogecash-is-real.md">which DogeCash is real guide</a> separates them. Confirm the About screen identity and the release page before you convert.

## FAQ

### Which fiat currencies can I withdraw?

The exchange screen offers USD, EUR and GBP beside USDT, so you can convert straight to a fiat currency or hold USDT first. The bank cash-out journey then sends fiat to your bank account.

### Where do I check exchange rates, fees and limits?

The exchange screen shows the live rate, fee and limits for your pair before you confirm a conversion. Read them on screen each time, because they change with the amount and the market.

### Can I exchange DOGEC to USD, EUR or GBP without USDT?

Yes. Choose USD, EUR or GBP in the exchange screen when you want fiat directly. You can also convert to USDT first and then cash out to a bank account.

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

- [DogeCash bank cash-out steps](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-bank-cash-out.md)
- [DogeCash wallet safety check](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md)
- [Which DogeCash is real guide](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/which-dogecash-is-real.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
