![iXcoin network status](assets/ixcoin-wallet-article-banner.png)

# Ixcoin Network Status: Is Ixcoin Still Active?

The chain is active, merged-mined and maintained. Here is how to check it.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Run the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> and read the peer count and block height in its status panel.

Ixcoin is active. The chain keeps producing blocks, merged mining with Bitcoin continues and iXcoin Wallet is maintained by the iXcoin-core account on GitHub. The network is quiet with a small number of peers, so some older tools need a manual peer list. A quiet network is not a dead one.

<!-- ARTICLE-BODY-BEGIN -->

## Is Ixcoin still active?

Yes. Public Ixcoin block explorers show new blocks being added to the chain. The difficulty adjusts with the activity of the miners. The wallet release v0.14.2 is current and the repository holds the full code and release history.

Activity is low compared with Bitcoin. A quiet chain has fewer peers, which is why a fresh install can show zero connections until you add a peer by hand. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-node-setup-guide.md">ixcoin node setup guide</a> explains how to connect the wallet to a peer.

## Who maintains the wallet and the chain

The iXcoin-core GitHub account publishes the desktop wallet and keeps the source code under the MIT license. The chain itself has no company behind it: nodes run by participants enforce the rules and produce the blocks. Merged mining ties new blocks to Bitcoin mining.

Ixcoin Wallet is actively maintained. The release page lists the current version, its files and their SHA-256 values. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-block-explorer.md">ixcoin block explorer guide</a> shows how to check recent blocks without trusting a single site.

## Peers, blocks and the dormant label

Some older articles call Ixcoin dormant. In network terms that means low activity, not a stopped chain. You can check the state yourself from the wallet status panel: the peer count shows how many nodes you reach and the block height moves as blocks arrive.

When the block height stalls, add a peer. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-not-syncing.md">ixcoin wallet sync fix</a> lists the addnode step and the database repair.

The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> shows the height and peers in one place.

## Status questions

### Is Ixcoin still running?

Yes. The chain continues to add blocks and the wallet is maintained. Peers are few, so some tools need a manual peer list.

### Is Ixcoin dead?

No. The network is quiet but active. A block explorer records recent blocks and merged mining with Bitcoin continues.

### What does dormant mean for my coins?

Dormant describes low network activity. Your coins stay under your keys and you can move them with the desktop wallet.

### Who maintains the project?

The iXcoin-core account publishes the wallet and its source code. The chain runs on nodes that enforce its rules.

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

- [Ixcoin node setup guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-node-setup-guide.md)
- [Ixcoin wallet sync fix](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-not-syncing.md)
- [Ixcoin block explorer guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-block-explorer.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
