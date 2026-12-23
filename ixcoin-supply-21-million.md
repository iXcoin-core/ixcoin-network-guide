![iXcoin supply guide](assets/ixcoin-wallet-article-banner.png)

# Ixcoin Supply 96 IXC Blocks and the 21 Million Cap

How many IXC exist, how new coins are issued and what the cap means.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Hold and track IXC with the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> for Windows, macOS and Linux.

Ixcoin has a maximum supply of 21 million IXC. New coins are issued as a block reward of 96 IXC per block to the miner who finds the block. The reward schedule roughly halves in steps, and the cap sets the final total. The cap and the reward were part of the original 2011 design.

<!-- ARTICLE-BODY-BEGIN -->

## The 21 million cap and the 96 IXC block reward

The original Ixcoin design set the block reward at 96 IXC, about twice Bitcoin's 50 BTC reward in August 2011, and kept the same 21 million coin limit. The reward falls in steps as the block height grows. The cap is the point where no new coins are issued.

When a miner finds a block, the reward pays to the address the miner selects. A pool pays its miners from that reward in proportion to their shares. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/what-is-ixcoin.md">what is Ixcoin guide</a> places the supply rule next to the rest of the coin's design.

## How the schedule compares with Bitcoin

Both chains use the same cap and a reward that falls in steps. Ixcoin's first reward was higher and its block times are shorter, so it reaches the cap on its own schedule. The two chains are independent: a block on one chain does not issue coins on the other.

The full supply has not all been issued, so the amount in circulation changes with every block. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-history-2011.md">ixcoin history guide</a> covers the 2011 launch and the choices made at the start.

## Circulating supply and lost coins

Some coins are lost: keys thrown away, files deleted or coins sent to an address nobody controls. Lost coins stay in the supply figures because the chain cannot tell them apart from held coins. The usable supply is therefore smaller than the issued supply.

The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-merged-mining.md">ixcoin merged mining guide</a> explains who produces new blocks and how the reward is paid.

The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> shows new coins arriving as each block is found.

## Supply questions

### What is the maximum supply of Ixcoin?

The maximum supply is 21 million IXC. New coins are issued as block rewards until the cap is reached.

### How many Ixcoins are there?

The total issued grows with every block until the 21 million cap. The amount in circulation changes, and some issued coins are lost and cannot move.

### What is the block reward?

The block reward started at 96 IXC per block and falls in steps under the supply rule.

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

- [What is Ixcoin guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/what-is-ixcoin.md)
- [Ixcoin history guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-history-2011.md)
- [Ixcoin merged mining guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-merged-mining.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
