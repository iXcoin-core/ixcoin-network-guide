![iXcoin vs Bitcoin guide](assets/ixcoin-wallet-article-banner.png)

# Ixcoin vs Bitcoin: Shared Code Separate Chains

Same code family, different chain, different addresses and different coins.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Use the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> for IXC and keep Bitcoin addresses out of it.

Ixcoin started from Bitcoin's code in 2011 but runs as a separate blockchain with its own genesis block, reward schedule and address format. Bitcoin Core is the reference code that Ixcoin's code came from. The shared code does not make the coins interchangeable: an IXC send to a Bitcoin address is a wrong-chain send.

<!-- ARTICLE-BODY-BEGIN -->

## Shared code, separate blockchains

Bitcoin Core is the open-source reference client for Bitcoin. Ixcoin was forked from the Bitcoin code in August 2011 and changed the block reward, the ports and the genesis block. From the first block the two chains have separate histories, separate miners and separate supplies.

Because the code is similar, a newcomer can see similar menus and file names in both wallets. That similarity is a trap when addresses look alike. The rule is simple: IXC goes to an Ixcoin address, BTC goes to a Bitcoin address. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-bitcoin-fork.md">Bitcoin fork guide</a> explains how the fork happened.

## What Bitcoin Core means for Ixcoin

Bitcoin Core is the reference implementation of the Bitcoin protocol. Ixcoin's codebase keeps the same structure and much of the same design. The merge-mining branch in the ixcore repository adds auxiliary proof of work on top.

A reference implementation is the code other clients copy and compare. It is not a company and it does not run Ixcoin. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/what-is-ixcoin.md">what is Ixcoin guide</a> covers the 2011 design in full.

## Addresses, ports and sending between chains

Ixcoin moved its default ports to 8337 and 8338 and uses its own key format. The current wallet checks an address before a send. A Bitcoin address in the IXC field is not accepted, because the key format belongs to the other chain.

The rule has a history. Early clients allowed a cross-chain send by mistake, and the coins were lost. The 2018 community FAQ states the key format changed since then. No one can recover a cross-chain send from long ago. The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md">ixcoin wallet guide</a> shows the address screens in the current release.

The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> rejects a Bitcoin address in the IXC field and shows the Ixcoin key format.

## Ixcoin vs Bitcoin questions

### Can I send Ixcoin to a Bitcoin address?

No. The current wallet rejects a Bitcoin address for an IXC send. A cross-chain send is a wrong-chain transfer and cannot be recovered.

### How to use Bitcoin Core?

Bitcoin Core is a Bitcoin full node and wallet for BTC. For IXC, use iXcoin Wallet, which started from the same code family.

### Can I recover IXC sent to a Bitcoin address?

No. The coins do not exist on the Ixcoin chain at that Bitcoin address. Contact the recipient only once; no recovery service can reverse the transfer.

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
- [What is Ixcoin guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/what-is-ixcoin.md)
- [Ixcoin wallet guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
