![DogeCash Core Ubuntu Qt window fix guide](assets/dogecash-wallet-article-banner.png)

# DogeCash Qt Window Won't Open on Linux: Dependency Fix

Name the missing library and open the wallet window.

## Downloads - v5.5.2

<p align="center"><a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dogecash-core-wallet-v5.5.2-win.exe`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dogecash-core-wallet-v5.5.2-macos.dmg`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dogecash-core-wallet-v5.5.2-linux.zip`](https://github.com/dogec-project/dogecash-wallet/releases/latest/download/dogecash-core-wallet-v5.5.2-linux.zip) |


Use the build from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">latest DogeCash Wallet release</a> so the first-launch check names the library that is missing.

A DogeCash window that never opens on Linux usually misses a shared library that Qt needs. Start the launch file from the bin folder, read the dependency check message on first launch, install the named library from your distribution, and start dogecash-qt again.

<!-- ARTICLE-BODY-BEGIN -->

## Read the first-launch dependency check

The Linux build runs a dependency check on first launch and names a missing library in its message. That message is the answer to the failure: it gives the library name, and your distribution package manager can install the matching package.

Confirm you unpacked the build from the <a href="https://github.com/dogec-project/dogecash-wallet/releases/latest">official DogeCash Wallet release</a> before you install anything. An old archive may lack the dependency check message and leave you without the library name.

## Start the launch file from the right folder

1. Open the dogecash-5.5.1 folder from the extracted archive.
2. Enter the bin folder.
3. Start the dogecash-qt file.
4. Read the message in the window or the terminal that opens.

The full unpack order sits in the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-install-linux.md">DogeCash Linux install steps</a>; a launch file started from the wrong folder cannot find the libraries stored beside it.

## Install the named library on Ubuntu, Debian or Linux Mint

1. Note the library name printed by the dependency check.
2. Open your distribution's package manager, or use a terminal to install the package with that name.
3. Start dogecash-qt again from the bin folder.
4. Repeat once if the check names a second library.

On Linux Mint, the same Ubuntu base packages apply, so the name from the check matches a package in the default repositories. After the install, the wallet window opens and shows the sync status bar.

## What to check when the window still does not open

If the window opens but the node never reaches the tip, move to the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-not-syncing.md">DogeCash wallet not syncing fix</a>. A window that opens and closes at once usually means the launch file was moved away from its bin folder.

The wallet stores its data in ~/.dogecash, which the <a href="https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-data-directory.md">DogeCash data directory guide</a> explains. A permissions problem in the home folder also stops the first start, so confirm your user can write to that path.

## FAQ

### Does DogeCash work on Linux Mint?

Linux Mint uses the same Ubuntu base libraries, so the Linux archive runs there. Start the launch file from a terminal window if the file manager hides the error message, and read the library name it prints.

### Do I need to compile anything?

No. The release archive already contains the compiled dogecash-qt binary. Compile from source only when you want your own build.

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

- [DogeCash Linux install steps](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-install-linux.md)
- [DogeCash wallet not syncing fix](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-wallet-not-syncing.md)
- [DogeCash data directory guide](https://github.com/dogec-project/dogecash-wallet-guides/blob/HEAD/dogecash-data-directory.md)
- [Latest DogeCash Wallet release](https://github.com/dogec-project/dogecash-wallet/releases/latest)
