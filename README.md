![iXcoin Wallet guides for the Ixcoin network](assets/ixcoin-wallet-guides-how-to-hub-banner.png)

# Ixcoin Network Guide: History, Mining, Nodes and Status

Guides for the Ixcoin (IXC) chain: its 2011 start, merged mining, supply, nodes, block explorer, releases and status.

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


> Check the chain yourself: read the blocks, connect a peer and use the current release from the official repository.

## What this guide set solves

Ixcoin is a 2011 fork of Bitcoin that keeps SHA-256 proof of work and is merged-mined with Bitcoin. The chain works in the background while you use the wallet, and most questions about it come down to the same few topics: where the coin came from, how new coins are issued, who secures the blocks, how to check a transaction and whether the network is still alive.

This repository collects the guides for those questions. Each guide gives the short answer first, then the facts and the steps, then the next action. The set explains the August 2011 launch, the 21 million cap and the 96 IXC block reward, the merge with Bitcoin from block 45,001, the merged-mining code in the ixcore repository and the node setup that keeps a wallet connected.

The guides also handle the questions that come from search results: the old scam accusations and what the record shows, the Cryptopia liquidation and its claims process, the comparison with Bitcoin and Litecoin, and how to read the GitHub release list so you know which file and hash belong to the current version. Start with the [what is Ixcoin guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/what-is-ixcoin.md) for the basics.

## Guides by need

### Chain basics and history

- [What is Ixcoin](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/what-is-ixcoin.md) explains the coin, its 2011 launch, its supply cap and the wallet that holds it.
- [Ixcoin history from 2011](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-history-2011.md) lists the announcement, the merged-mining start, the 2014 foundation note and later milestones.
- [What is a Bitcoin fork](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-bitcoin-fork.md) uses Ixcoin as a worked example of copied code, a new genesis block and changed rules.
- [Ixcoin merged mining](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-merged-mining.md) explains how one Bitcoin block carries an Ixcoin proof and secures both chains.
- [Ixcoin supply and the 21 million cap](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-supply-21-million.md) explains the 96 IXC starting reward, the cap and lost coins.

### Mining and nodes

- [How to mine Ixcoin](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-mining-guide.md) covers pool, solo and merged mining, the setup steps and how to track shares.
- [Run an Ixcoin node](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-node-setup-guide.md) covers node presets, the addnode setting and a full node on your own machine.

### Status, explorer and releases

- [Ixcoin network status](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md) explains why the chain is active, who maintains the wallet and what the dormant label means.
- [Ixcoin block explorer](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-block-explorer.md) shows how to look up a transaction and confirm the explorer reads the Ixcoin chain.
- [Ixcoin GitHub releases](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-github-releases.md) explains the release tags, the file list and the SHA-256 values on the release page.

### Comparisons and open questions

- [Ixcoin vs Bitcoin](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-vs-bitcoin.md) compares shared code, separate chains, addresses and ports.
- [Ixcoin vs Litecoin](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-vs-litecoin.md) compares the two 2011 forks on proof of work, supply and block time.
- [Why do some people call Ixcoin a scam](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-reputation-scam.md) separates the 2011 accusations from the code and the published record.
- [Ixcoin on Cryptopia](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-cryptopia.md) explains the liquidation, the claims process and what a holder can check.

## Common problems and quick fixes

The wallet sits at zero connections. Default seed servers do not answer on every network, so add a peer from the node presets with the addnode setting. The node setup guide lists the steps and the status panel shows the result.

A transaction does not appear in your history yet. Open the transaction in the block explorer and read the confirmation count. The explorer guide shows how to confirm that the page reads the Ixcoin chain.

The block height stops moving. Download the current release, add a live peer and run Repair Database from the settings. The sync guide walks through the order of checks.

You are not sure which release file is current. Open the releases page and read the newest tag, its date and the file list. The releases guide explains how to read the tag and the hashes.

## Questions people ask

### Is Ixcoin still active?

The chain keeps producing blocks and the wallet is maintained on the iXcoin-core account. The network is quiet with a small number of peers, so some tools need a manual peer list.

### Does merged mining make Ixcoin and Bitcoin the same?

No. Each chain keeps its own genesis block, reward schedule and address format. Merged mining shares the proof of work, not the coins or the balances.

### Who controls Ixcoin?

No company runs the chain. Nodes enforce the rules, miners produce blocks and the project publishes the wallet as open source under the MIT license.

### What happened to coins on Cryptopia?

IXC left on Cryptopia is part of the exchange liquidation. The liquidator controls the claims process, and the Cryptopia guide explains what a holder can check.

## About and license

These guides are maintained on the [iXcoin-core account](https://github.com/iXcoin-core) for the official iXcoin Wallet. The source is open under the [MIT license](https://github.com/iXcoin-core/ixcoin-core-wallet/blob/HEAD/LICENSE). Use the [release page](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest) for the current version and every file hash, and read the [what is Ixcoin guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/what-is-ixcoin.md) for the chain basics.
