![iXcoin node setup guide](assets/ixcoin-wallet-article-banner.png)

# How to Run an Ixcoin Node and Connect to Peers

Run a full node, add peers by hand and give your wallet a reliable connection.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Use the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> for the wallet that connects to your node or to public peers.

An Ixcoin node stores the full chain and shares blocks with peers. You do not need one to use the desktop wallet. A node helps when the default seed servers do not answer, and it lets you check blocks yourself. Add peers with the addnode setting when the automatic peer list is empty.

<!-- ARTICLE-BODY-BEGIN -->

## When you need a node and when you do not

The desktop wallet connects to public peers on its own. For most holders a synced wallet and a tested backup are enough. A node adds a local copy of every block and a peer your wallet can reach on the same machine.

Run a node when you want to check the chain without trusting a third party, when you mine, or when your wallet stays at zero connections. A node uses disk space, bandwidth and the power of an always-on computer. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-not-syncing.md">ixcoin wallet sync fix</a> covers the wallet side when peers are missing.

## Connect the wallet to peers with addnode

1. Open iXcoin Wallet and go to Settings, then Node.
2. Open the peer preset list or type a peer address in the Add node field.
3. Save the setting.
4. Restart the wallet and open the status panel.
5. Check that the peer count is above zero and the height moves.

The addnode setting pins a peer so the wallet keeps it across restarts. When a pinned peer goes offline, replace it with another from the current peer list. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md">ixcoin network status guide</a> explains how to read the height and the peer count.

## Run a full node for the block data

A full node syncs from the genesis block and keeps the blocks on disk. On a home connection the first sync takes time. After that the node follows the chain and answers wallet requests on the local machine.

Back up the wallet file before you change node settings. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-backup-guide.md">ixcoin wallet backup guide</a> shows the copy and the restore test.

The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> includes the node presets and the repair action in one settings menu.

## Node questions

### Do you need a node?

No. The wallet works with public peers. A node gives you a local copy of the chain and a peer on your own machine.

### How do I connect to Ixcoin peers manually?

Add a peer address in the Node settings with the addnode field, save and restart the wallet. Check the peer count in the status panel.

### How much does it cost to run an Ixcoin node?

A node costs disk space, bandwidth and electricity for an always-on computer. There is no licence fee.

### Why do the seed servers not connect?

The original seed servers do not always answer on every network. A manual peer from the node presets fixes the connection.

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

- [Ixcoin wallet sync fix](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-not-syncing.md)
- [Ixcoin network status guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md)
- [Ixcoin wallet backup guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-backup-guide.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
