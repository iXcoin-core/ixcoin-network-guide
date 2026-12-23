![iXcoin merged mining guide](assets/ixcoin-wallet-article-banner.png)

# Ixcoin Merged Mining with Bitcoin Explained

One Bitcoin block can secure both chains. Here is how the merge works.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Hold mined IXC in the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> and check its block height in the status panel.

Ixcoin is merged-mined with Bitcoin. A Bitcoin miner adds the Ixcoin proof to a Bitcoin block, and the same work secures both chains. The practice started at Ixcoin block 45,001 on 31 December 2011. It gives Ixcoin the security of Bitcoin's hashrate at little extra cost to the miner.

<!-- ARTICLE-BODY-BEGIN -->

## What merged mining does for Ixcoin

Ixcoin and Bitcoin both use SHA-256 proof of work. In merged mining, a miner builds a Bitcoin block and also places a proof for the Ixcoin block in the same work. When the Bitcoin block is found, the Ixcoin block is valid too.

The Ixcoin chain gets the security of the Bitcoin hashrate without asking miners to choose one chain or the other. The miner earns the Bitcoin reward and the Ixcoin reward together. The auxiliary proof is carried in the Bitcoin coinbase transaction, so the extra cost is small. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-bitcoin-fork.md">Bitcoin fork guide</a> explains why the two chains stay separate despite the shared mining.

## The merge with Bitcoin since block 45,001

Ixcoin block 45,001 on 31 December 2011 was the first merged-mined block. Since then the Ixcoin chain has used auxiliary proof of work, the rule set usually called auxpow. The repository ixcore on the iXcoin-core account keeps the merged-mining branch.

Merged mining does not make the chains identical. Ixcoin keeps its own genesis block, reward schedule and address format. A Bitcoin block only carries an extra proof. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-mining-guide.md">ixcoin mining guide</a> covers the setup for a miner who wants to merge-mine Ixcoin.

## Mine Ixcoin through a pool or a Bitcoin block

A merged miner joins a pool that supports auxiliary chains and points the miner at Bitcoin. A solo Ixcoin miner can still mine Ixcoin directly with SHA-256 hardware. In both cases the wallet receives the Ixcoin reward to an address you control.

Run a node to check the blocks and peers yourself. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-node-setup-guide.md">ixcoin node setup guide</a> explains the addnode step when the default seeds do not answer.

Hold the reward in the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a>, which creates the Ixcoin address your pool pays to.

## Merged mining questions

### What is merged mining with Bitcoin?

It is a method where one miner's work produces a valid block on two chains that share the same proof-of-work function.

### Does Ixcoin use SHA-256 proof of work?

Yes. Ixcoin uses SHA-256, the same hash function as Bitcoin, with a separate difficulty target for its own chain.

### Do I need a Bitcoin miner to hold Ixcoin?

No. Holders use the desktop wallet. Merged mining is only the way new Ixcoin blocks are produced.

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

- [Ixcoin mining guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-mining-guide.md)
- [Bitcoin fork guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-bitcoin-fork.md)
- [Ixcoin node setup guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-node-setup-guide.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
