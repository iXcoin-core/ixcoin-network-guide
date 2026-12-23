![iXcoin history](assets/ixcoin-wallet-article-banner.png)

# Ixcoin History: 2011 Launch, Foundation and Milestones

The announcement, the merged-mining start and the exchanges that shaped Ixcoin.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Follow the current chapter with the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> for the Ixcoin chain.

Ixcoin was announced on 10 August 2011 on BitcoinTalk in a PGP-signed post by a user named Nasakioto. The chain started as a Bitcoin fork with 96 IXC per block, a 21 million cap and merged mining from block 45,001 on 31 December 2011. A community foundation note followed in 2014.

<!-- ARTICLE-BODY-BEGIN -->

## The August 2011 announcement

The original post introduced Ixcoin as a new Bitcoin fork. It changed the block reward to 96 IXC per block, about twice the Bitcoin reward at the time, with the same 21 million coin limit. It also gave the chain a new genesis block and moved the default ports to 8337 and 8338.

Several later sites list a launch date in April or May 2011. The dated, signed announcement of 10 August 2011 is the documented start. This page uses that signed date.

## Early years, merged mining and the 2014 foundation note

Merged mining with Bitcoin began at block 45,001 on 31 December 2011. Mining pools that already mined Bitcoin could add Ixcoin proofs to their Bitcoin blocks and secure both chains with little extra work. Today the Ixcoin chain is still merged-mined, and the SHA-256 proof of work ties its security to Bitcoin mining.

In April 2014 a community member announced an iXcoin Foundation on BitcoinTalk, and a 2014 repository mentions it. The foundation did not run the wallet's official GitHub account. The current wallet is maintained by the iXcoin-core account. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md">ixcoin network status guide</a> describes who maintains the project and where the chain stands now.

## Exchanges, Cryptopia and the record since

Ixcoin traded on small exchanges in its first years. A 2018 community announcement listed CoinExchange, Cryptopia, Altilly, FreiExchange, YoBit and BiteBTC. Several of those platforms have closed since. Cryptopia was hacked in January 2019 and placed in liquidation in May 2019. Coins left on Cryptopia sit in the liquidator's process, not in the wallet.

The project and the community have kept a public record ever since: the 2018 community thread returned the premine to miners in its own account, and the chain kept producing blocks.

The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-cryptopia.md">ixcoin Cryptopia guide</a> explains the claims process and who controls the payout.

The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-reputation-scam.md">ixcoin reputation explained</a> page covers the 2011 accusations and the later record.

The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> is the wallet that holds IXC under your own keys today.

## Ixcoin history questions

### When was Ixcoin launched?

The Ixcoin announcement is dated 10 August 2011 on BitcoinTalk. The post is signed with PGP and set the chain's first rules.

### Where can I read about Ixcoin's history?

Start with the 2011 announcement thread and the 2018 community thread. This page sums up the dates and the sources.

### Is the 2014 foundation still running the project?

No. The foundation was a community note in 2014. The wallet today is published by the iXcoin-core account on GitHub.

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

- [Ixcoin network status guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md)
- [Ixcoin Cryptopia guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-cryptopia.md)
- [Ixcoin reputation explained](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-reputation-scam.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
