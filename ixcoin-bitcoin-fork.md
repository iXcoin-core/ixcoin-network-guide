![iXcoin Bitcoin fork guide](assets/ixcoin-wallet-article-banner.png)

# What Is a Bitcoin Fork? Ixcoin as a Worked Example

A fork copies Bitcoin's code and changes the rules. Ixcoin shows how that works.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Hold either side of a fork with the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> for the Ixcoin chain.

A Bitcoin fork is a copy of Bitcoin's software with changed rules that starts its own blockchain. Ixcoin was announced in 2011 as one of the earliest forks. It changed the block reward to 96 IXC per block, kept the 21 million cap and started from its own genesis block. The two chains share code and use separate coins.

<!-- ARTICLE-BODY-BEGIN -->

## What a fork copies and what it changes

A fork takes the Bitcoin codebase and edits the rules that define a valid block. The reward, the block time, the supply limit or the proof-of-work function can change. The new chain starts from a new genesis block, so it has no shared history with Bitcoin.

A fork also needs its own network: seed servers, peers, ports and a wallet that reads the new chain. The original chain continues unchanged. Coins on one chain do not exist on the other, and an address from one chain does not read the other. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-vs-bitcoin.md">ixcoin vs Bitcoin guide</a> lists the differences that matter to a holder.

## Ixcoin as a 2011 fork example

Ixcoin was announced on 10 August 2011. It set a reward of 96 IXC per block, twice the Bitcoin reward at the time, under the same 21 million cap. It uses SHA-256 proof of work and merged mining with Bitcoin, which links its security to the Bitcoin hashrate.

The changes were small and the consequences were large. A different genesis block meant a new chain. A different reward schedule meant a different issuance path. Merged mining let Bitcoin miners secure Ixcoin at low extra cost. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-merged-mining.md">ixcoin merged mining guide</a> explains that link.

## How to check any fork before you hold it

A fork is only as usable as its network and its wallet. Use a checklist on any fork, including Ixcoin:

- Is the code open source and is the repository clearly named?
- Who maintains the project, and is a release source published?
- Are there releases with file names and SHA-256 values?
- Is the chain active, with peers and recent blocks?
- Which wallet do you use, and can you back up its keys?

The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-mining-guide.md">ixcoin mining guide</a> covers the network side for miners who want to set up a rig.

The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> is the desktop client for the Ixcoin side of the comparison.

## Fork questions

### Is Ixcoin a fork of Bitcoin?

Yes. Ixcoin started from Bitcoin's code in August 2011 with a new genesis block and changed issuance rules.

### Does a fork double my coins?

No. A fork copies software and rules, not balances. You hold coins on the chain where they exist.

### What is a Bitcoin fork in simple words?

It is a new chain that starts from Bitcoin's code with changed rules and its own block history.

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

- [Ixcoin vs Bitcoin guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-vs-bitcoin.md)
- [Ixcoin merged mining guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-merged-mining.md)
- [Ixcoin mining guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-mining-guide.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
