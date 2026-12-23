![iXcoin explained](assets/ixcoin-wallet-article-banner.png)

# What Is Ixcoin (IXC)? A 2011 Bitcoin Fork Explained

A separate chain from 2011, merged-mined with Bitcoin and held in its own wallet.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Hold and use IXC with the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> for Windows, macOS and Linux.

Ixcoin (IXC) is a peer-to-peer cryptocurrency announced in August 2011 as a fork of Bitcoin's code. It has its own genesis block, a reward of 96 IXC per block and a 21 million coin cap. The chain is merged-mined with Bitcoin and stays active. iXcoin Wallet is the official desktop client for holding, sending and swapping it.

<!-- ARTICLE-BODY-BEGIN -->

## What Ixcoin is and when it started

Ixcoin was announced on 10 August 2011 on the BitcoinTalk forum by a user named Nasakioto, in a PGP-signed post. The code came from Bitcoin and changed the issuance rules. The block reward was set at 96 IXC per block, about twice the Bitcoin reward at that time, with the same 21 million coin limit.

Ixcoin uses its own genesis block, so the two chains are separate from the first block. It also moved the default network ports to 8337 and 8338. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-history-2011.md">ixcoin history and launch timeline</a> covers the 2011 start, the 2014 foundation note and later milestones.

## How the Ixcoin chain works

Ixcoin uses SHA-256 proof of work, the same hash function as Bitcoin. Miners can merge-mine Ixcoin with Bitcoin: one Bitcoin block can include the Ixcoin proof and secure the Ixcoin chain at little extra cost. Merged mining began at block 45,001 on 31 December 2011.

The chain runs on nodes that connect to peers and exchange blocks. The network is quiet, with a small number of peers, and some older tools need a manual peer list.

The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-merged-mining.md">ixcoin merged mining guide</a> explains the mining link with Bitcoin and how the reward is shared.

The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-bitcoin-fork.md">Bitcoin fork guide</a> uses Ixcoin as a worked example of changed rules.

## Ixcoin Wallet for holding and using IXC

iXcoin Wallet is the official desktop client for the chain. It keeps your keys in wallet.dat on your computer, has no seed phrase, and lets you send, receive, back up and swap IXC. It also holds USDT on TRC20 and shows the network status and the fee before every send.

The wallet is free and open source under the MIT license on the iXcoin-core GitHub account. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md">ixcoin wallet guide</a> explains the keys, the platforms and the built-in tools in detail.

The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> is the desktop client for the coin and the start of any install.

## Ixcoin basics questions

### Is Ixcoin a fork of Bitcoin?

Yes. Ixcoin started from Bitcoin's code in 2011 with changed issuance rules and its own genesis block. The two chains share code but not coins or addresses.

### What does the name Ixcoin mean?

Ixcoin is the name of the coin and the network, with the ticker IXC. The spelling iXcoin appears in the project name and in the wallet brand.

### Is Ixcoin the same as Bitcoin?

No. Ixcoin has its own blockchain, its own addresses and its own supply. Never send one coin to an address from the other chain.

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

- [Ixcoin history and launch timeline](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-history-2011.md)
- [Ixcoin Bitcoin fork guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-bitcoin-fork.md)
- [Ixcoin merged mining guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-merged-mining.md)
- [Ixcoin wallet guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
