![DogeCash Wallet seed phrase facts guide](assets/dogecash-wallet-article-banner.png)

# Does DogeCash Have a Seed Phrase? Restore Facts

Wallet.dat and the passphrase are the real restore path.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


Install the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">current DogeCash Wallet release</a> to restore from wallet.dat and let the launch check read the file.

No. DogeCash has no seed phrase and no recovery phrase. Your keys live in wallet.dat, protected by your passphrase, so the restore path is a backup copy of that file placed in the DogeCash data directory with the wallet closed.

<!-- ARTICLE-BODY-BEGIN -->

## Why DogeCash has no seed phrase

The DogeCash desktop wallet stores keys in a wallet file named wallet.dat. It does not generate a list of words and does not offer a recovery phrase screen, because the file and its passphrase are the whole key store.

That difference matters when you move to a new computer. A phrase from another wallet app does not restore a DogeCash wallet, and no screen in DogeCash accepts one.

## What protects the wallet file

The passphrase protects wallet.dat, which the <a href="https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md">DogeCash wallet safety check</a> explains. The file is the whole wallet, so treat a copy of it with the same care as the coins it holds.

Never send wallet.dat, the passphrase or a screenshot of them to anyone. No support channel, exchange or recovery service needs the file to help you with a normal wallet question.

## Restore from wallet.dat and its passphrase

Use the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet download</a> so the launch integrity check reads the restored file before the wallet opens.

1. Install DogeCash Wallet 5.5.2 on the computer.
2. Copy your backup wallet.dat into the DogeCash data folder.
3. Start the wallet and enter the passphrase.
4. Wait for the chain to sync and check the balance.

The full path is covered in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-restore-wallet-dat.md">wallet.dat restore steps</a>, from the backup copy to the correct data folder for each system. The current release checks wallet.dat integrity on launch, so a damaged copy shows a message before the wallet opens.

## If the passphrase is lost

There is no seed phrase and no reset tool, which the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-forgot-password.md">forgot password facts</a> explain. Try older backup copies of wallet.dat and any passphrase you recorded; without the passphrase, the keys stay locked.

## FAQ

### Can I restore DogeCash from a seed phrase?

No. DogeCash wallets are restored from wallet.dat and its passphrase, so a 12-word or 24-word phrase from another wallet app does not restore this wallet.

### Where do I record my wallet passphrase?

Store it apart from wallet.dat in a place you control, such as a password manager or a written note in a locked drawer. Never type the passphrase into a website or send it in chat.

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

- [DogeCash wallet.dat restore steps](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-restore-wallet-dat.md)
- [DogeCash forgot password facts](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-forgot-password.md)
- [DogeCash wallet safety check](https://github.com/dogec-project/dogecash-trust-guides/blob/HEAD/dogecash-wallet-safe.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
