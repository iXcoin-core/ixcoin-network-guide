![iXcoin mining guide](assets/ixcoin-wallet-article-banner.png)

# How to Mine Ixcoin (IXC): Pools, CPUs and Solo Mining

Pick a pool or solo work, point your miner at Ixcoin and hold the reward.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Send mined coins to an address from the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> and back up the wallet file first.

To mine Ixcoin, choose a pool or solo mining, point a SHA-256 miner at the Ixcoin node or pool, and send the reward to an address in your own wallet. You can also merge-mine Ixcoin through a pool that supports auxiliary chains. The chain uses SHA-256 proof of work with a block reward of 96 IXC.

<!-- ARTICLE-BODY-BEGIN -->

## Pick pool, solo or merged mining

A pool combines the work of many miners and pays each one in proportion to the shares they submit. A solo miner runs a full node and looks for a whole block. A merged miner points at a Bitcoin pool that supports Ixcoin and earns both rewards.

For most people a pool is the simpler route. Solo mining needs a full node with a reachable connection and enough hardware to find a block in a reasonable time. Merged mining needs a pool that lists Ixcoin as an auxiliary chain. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-merged-mining.md">ixcoin merged mining guide</a> explains the shared work with Bitcoin.

## Set up an Ixcoin miner step by step

1. Install the current wallet and create an address for mining rewards.
2. Back up wallet.dat and test the restore.
3. Sync a local node or pick an Ixcoin pool that publishes a node address.
4. Set your miner to SHA-256 and point it at the pool or node.
5. Enter the wallet address as the payout address.
6. Watch the share count and the balance in the wallet.

A mining address belongs to a wallet you control. Do not mine to an exchange address or a pool account you cannot recover. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-node-setup-guide.md">ixcoin node setup guide</a> covers the node side, including the addnode setting when the default seeds do not answer.

## Track shares, blocks and fees

A pool dashboard shows accepted shares, rejected shares and pending payouts. A high reject rate points at network trouble or a wrong worker setting. A local node shows blocks and peers in its own status.

Pool fees reduce the payout. The fee belongs to the pool, not to the wallet. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-supply-21-million.md">ixcoin supply guide</a> explains how the 96 IXC reward and the 21 million cap work.

The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> shows each incoming reward in the transaction history.

## Mining questions

### How do I mine Ixcoin?

Point a SHA-256 miner at an Ixcoin pool or a synced node, set a wallet address for the reward and back up the wallet before you start.

### Can I mine Ixcoin on a normal computer?

A normal computer can run a node, but a CPU or a GPU finds very few Ixcoin blocks. A pool needs less luck; SHA-256 hardware is built for this work.

### Does Ixcoin mining use a lot of power?

SHA-256 mining uses the power of the hardware. A node alone uses the power of a normal always-on computer.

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

- [Ixcoin merged mining guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-merged-mining.md)
- [Ixcoin node setup guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-node-setup-guide.md)
- [Ixcoin supply guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-supply-21-million.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
