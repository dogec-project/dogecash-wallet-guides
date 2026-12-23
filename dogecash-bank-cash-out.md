![DogeCash Wallet bank cash-out guide](assets/dogecash-wallet-article-banner.png)

# DogeCash Bank Cash-Out: Withdraw Fiat to Your Bank Account

Turn DOGEC into fiat and send it to your bank.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


The bank cash-out journey ships in the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">current DogeCash Wallet release</a>, so install version 5.5.2 first.

Version 5.5.2 includes a bank cash-out journey that sends fiat to your bank account. Exchange DOGEC to USDT, USD, EUR or GBP inside the wallet, then follow the cash-out steps, enter your bank details, and review the amount, rate and fees shown before you confirm.

<!-- ARTICLE-BODY-BEGIN -->

## Convert DOGEC to fiat currency in the wallet

Exchange DOGEC to USDT, USD, EUR or GBP first; the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-exchange-usdt.md">DogeCash exchange guide</a> shows the exchange screen and the rate, fee and limit fields. Pick USD, EUR or GBP when you want fiat directly, or convert to USDT and cash out from there.

The conversion finishes inside the wallet, so the fiat balance appears beside your DOGEC balance after you confirm the exchange.

## Enter your bank details in the cash-out screen

1. Open DogeCash Core and wait for the wallet window.
2. Open the bank cash-out journey from the exchange flow.
3. Choose the fiat currency you converted to.
4. Enter your bank account details and review every field.
5. Confirm the cash-out and keep the record shown on screen.

Confirm the build on your computer before you type bank details. The <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md">DogeCash wallet safety check</a> shows how to compare the download with the release page and what the About screen should show.

## Understand what the bank receives

Your bank receives the fiat currency you chose, such as USD, EUR or GBP, and never DOGEC. The conversion happens inside the wallet before the cash-out, so the bank sees a normal fiat transfer to your account.

Make sure the app you open is the official desktop wallet, while a similar name does not carry the journey; the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/which-dogecash-is-real.md">which DogeCash is real guide</a> lists the official software and the look-alike names.

## Review rates, fees and limits before confirming

Use the build from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet download</a> so the cash-out screen matches this guide.

The cash-out screen shows the rate, the fee and the limits for your amount before you confirm. Read those values beside the field where you enter the amount, then check the final figure the bank will receive.

Keep the receipt or reference shown after the cash-out completes. It belongs beside the exchange entry in your transaction history, which the CSV export view can list with your other wallet records.

## FAQ

### Does my bank receive DOGEC?

No. The bank receives the fiat currency you chose, such as USD, EUR or GBP, and never DOGEC. The conversion happens inside the wallet before the cash-out.

### Can I send money straight to my bank from DogeCash?

Yes. After you convert DOGEC to USDT or a supported fiat currency, the cash-out journey takes your bank details and sends the fiat amount to your account.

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

- [DogeCash exchange guide](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-exchange-usdt.md)
- [DogeCash wallet safety check](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md)
- [Which DogeCash is real guide](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/which-dogecash-is-real.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
