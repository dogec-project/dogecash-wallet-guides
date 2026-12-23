![DogeCash Wallet forgot password guide](assets/dogecash-wallet-article-banner.png)

# Forgot Your DogeCash Wallet Password? What Can Be Recovered

The honest limits, then the backup options you still have.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


Use the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">current DogeCash Wallet release</a> for its launch integrity check before you try each backup copy.

A forgotten DogeCash wallet passphrase cannot be recovered by the project, by support, or by any tool. If the wallet file opens but the passphrase fails, try older backup copies of wallet.dat and any passphrase you recorded; without the passphrase the coins stay locked.

<!-- ARTICLE-BODY-BEGIN -->

## There is no seed phrase to reset the password

DogeCash has no seed phrase, which the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-seed-phrase.md">seed phrase facts</a> explain, so no phrase can reset a lost passphrase. The wallet does not hold a recovery question, an email address or a reset link, because no account is involved.

The wallet is open source under the MIT license. Anyone who tells you that a program or a support agent can undo the passphrase is offering something the file format does not allow.

## Try every older copy of wallet.dat

Use the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a> so the launch integrity check reads each copy.

Each older copy can hold the same keys under its own passphrase, and the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-restore-wallet-dat.md">wallet.dat restore steps</a> show how to place one copy at a time. Work on copies, never on the only file you have.

1. Copy wallet.dat to a safe folder before you test anything.
2. Try each passphrase you can recall on a copy of the file.
3. Try older backup copies of wallet.dat, one at a time.
4. Write down the passphrase that opens a copy and store it apart from the file.

## Record the passphrase for the next time

Write the passphrase down when you set or change it, before you store any DOGEC in the wallet. Keep the written note apart from the backup copy of wallet.dat, so one lost item does not expose or lock both.

A passphrase you can find later is the only difference between a locked file and a lost wallet. Store it in a password manager or on paper in a locked place that only you can reach.

## Avoid anyone who offers a recovery service

Anyone who asks for wallet.dat, the passphrase or a private key is a risk to your coins. The <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md">DogeCash wallet safety check</a> lists the honest rules: the project never asks for the file or the passphrase.

A recovery service that asks you to upload wallet.dat receives your keys along with it. Keep the file on your own computer and share only information that cannot unlock it, such as a public address.

## FAQ

### Can the DogeCash team recover my password?

No. The project never has access to your wallet.dat or passphrase, and no support channel can reset a passphrase. Any offer to do so is a risk to your coins.

### What if I remember part of the passphrase?

Try each recorded version on a copy of wallet.dat opened in the wallet. Keep the guesses on your own computer and never send a guess or the file to anyone.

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

- [DogeCash seed phrase facts](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-seed-phrase.md)
- [DogeCash wallet.dat restore steps](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-restore-wallet-dat.md)
- [DogeCash wallet safety check](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
