![iXcoin GitHub releases guide](assets/ixcoin-wallet-article-banner.png)

# Ixcoin GitHub Releases: How to Check the Latest Version

Read the release tag, the file list and the hashes the way the project publishes them.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Open the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release page</a> from the iXcoin-core account.

Ixcoin Wallet releases are published on GitHub in the ixcoin-core-wallet repository. Each release has a tag, a date, one file per platform and a SHA-256 value for each file. The tag is the version number. Read the tag first, then the file list, then the hashes.

<!-- ARTICLE-BODY-BEGIN -->

## How the release list is organised

The Releases section lists every published version in date order. Each entry has a tag such as v0.14.2, a publish date and a short body. The current release is v0.14.2, published on 21 December 2026.

A release can have a pre-release label. Use the latest version that is marked as a full release. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md">ixcoin network status guide</a> names the current version, so you can confirm which one is live.

## Read a release tag and the file list

1. Open the ixcoin-core-wallet repository on GitHub.
2. Choose Releases in the sidebar.
3. Read the tag of the latest full release and its date.
4. Under Assets, read the file names for Windows, macOS and Linux.
5. Read the SHA-256 value listed for your file.

The release page lists the exact installer names. Compare the saved file with the name and hash on the page. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-verify-download.md">ixcoin wallet download verification guide</a> shows the hash check on each operating system.

## Why the release page is the only download source

Every official file comes from the release page. The source code in the repository is open under the MIT license, and the build instructions sit in INSTALL and the source tree. A build you make yourself is not the signed release; use it only for testing.

When an update arrives, follow the <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-old-version-migrate.md">ixcoin wallet upgrade steps</a> to keep your wallet file.

The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> lists the version, the files and the hashes in one place.

## Release questions

### Where can I see what changed recently?

The Releases page lists the current version and its date, and the repository history shows each code change. The release body notes the changes for that version.

### How do I build Ixcoin Core from source?

The repository includes the INSTALL file and the build scripts. Build from the source tree only for testing and use the published release for real coins.

### Why does the release page show three files?

Each operating system has its own installer. Download the one that matches your computer and ignore the other two.

<!-- ARTICLE-BODY-END -->

## How to install iXcoin Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe">ixcoin-core-wallet-v0.14.2-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `23ad0d87c4ffe57e59171f19f7636efc3a14e25baab5d8b508d4983391324487`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg">ixcoin-core-wallet-v0.14.2-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `1fb294ba96df76e4b517a008b3d9cd075c593505561f9a26aefcc14d15c84887`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.tar.gz https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz && tar -xf app.tar.gz && chmod +x ixcoin-qt && ./ixcoin-qt
```

Manual install:
1. Download <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz">ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz</a>.
2. Extract the archive.
3. Run `ixcoin-qt`.

Check the download: run the command below and compare the result with `0b9cc80afa3fa48833004617fc867cd2c9ce8d835f5b462b87243a0138e92231`.

```bash
sha256sum app.tar.gz
```


## Related guides

- [Ixcoin wallet download verification guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-verify-download.md)
- [Ixcoin wallet upgrade steps](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-old-version-migrate.md)
- [Ixcoin network status guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
