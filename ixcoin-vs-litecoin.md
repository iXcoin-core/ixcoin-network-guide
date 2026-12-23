![iXcoin vs Litecoin guide](assets/ixcoin-wallet-article-banner.png)

# Ixcoin vs Litecoin: Early Bitcoin Forks Compared

Two 2011 forks, two designs and one shared lesson about code inheritance.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Use the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> for the Ixcoin side of the comparison.

Both Ixcoin and Litecoin started in 2011 from Bitcoin's code. Ixcoin keeps SHA-256 proof of work and merged mining with Bitcoin. Litecoin uses Scrypt proof of work with a shorter block time and a larger supply cap. They are different chains with different wallets.

<!-- ARTICLE-BODY-BEGIN -->

## Two Bitcoin forks from 2011 with different rules

Ixcoin was announced in August 2011. Litecoin was announced by Charlie Lee in October 2011. Both copied the Bitcoin code and changed the rules. Ixcoin changed the reward to 96 IXC per block with a 21 million cap and kept SHA-256 mining. Litecoin changed the hash function to Scrypt, set an 84 million coin cap and targeted a 2.5 minute block.

Each fork made a different trade-off. Merged mining tied Ixcoin to Bitcoin's hashrate. Scrypt gave Litecoin memory-hard mining separate from Bitcoin ASICs. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-bitcoin-fork.md">Bitcoin fork guide</a> explains the shared mechanics.

## Launch, supply and mining compared

| Feature | Ixcoin (IXC) | Litecoin (LTC) |
| --- | --- | --- |
| Announcement | August 2011 | October 2011 |
| Proof of work | SHA-256, merged mining with Bitcoin | Scrypt |
| Starting block reward | 96 IXC | 50 LTC |
| Supply cap | 21 million IXC | 84 million LTC |
| Default ports | 8337 and 8338 | 9332 and 9333 |

The table lists design facts, not value. A fork's design shapes how it issues coins and how miners secure it. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-history-2011.md">ixcoin history guide</a> covers the Ixcoin launch and the choices made at the start.

## Which coin the wallet supports

iXcoin Wallet supports Ixcoin on mainnet and USDT on TRC20. It swaps IXC with BTC and USDT through a partner. Litecoin is not an asset in the wallet. Use a Litecoin wallet for LTC.

The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/what-is-ixcoin.md">what is Ixcoin guide</a> lists the Ixcoin supply, mining and wallet basics.

The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> is the client for the Ixcoin side.

## Fork comparison questions

### What is the difference between Ixcoin and Litecoin?

Ixcoin uses SHA-256 and merged mining with a 21 million cap. Litecoin uses Scrypt with an 84 million cap and shorter blocks.

### Was Litecoin based on Ixcoin?

No. Both forked Bitcoin's code in 2011. They are separate projects with separate developers and chains.

### Can I hold Litecoin in Ixcoin Wallet?

No. The wallet supports Ixcoin and USDT on TRC20. Use a Litecoin wallet for LTC.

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

- [Bitcoin fork guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-bitcoin-fork.md)
- [Ixcoin history guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-history-2011.md)
- [What is Ixcoin guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/what-is-ixcoin.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
