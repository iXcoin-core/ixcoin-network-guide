![iXcoin block explorer guide](assets/ixcoin-wallet-article-banner.png)

# Ixcoin Block Explorer: How to Check Transactions

Follow a payment from the wallet to a block, and confirm you use the Ixcoin chain.

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


Open any transaction from the <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet v0.14.2 release</a> with the Open in Explorer action.

An Ixcoin block explorer is a website or a local tool that reads the Ixcoin chain and shows blocks, addresses and transactions. Use it to check whether a payment confirmed, how many confirmations it has and what fee it paid. This page does not link to a third-party explorer; the wallet provides the shortcut to the explorer it uses.

<!-- ARTICLE-BODY-BEGIN -->

## What an Ixcoin block explorer shows

An explorer indexes the chain and lets you search by block height, block hash, transaction ID or address. A transaction page shows the inputs, the outputs, the fee and the number of confirmations. An address page shows every transaction that touched the address.

An explorer is read-only. It cannot move coins or recover a payment. Anyone can run one, and no single explorer is the official record: the chain is the record. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-vs-bitcoin.md">ixcoin vs Bitcoin guide</a> explains why you must confirm that the explorer reads the Ixcoin chain.

## Look up a transaction step by step

1. Open iXcoin Wallet and go to the transaction history.
2. Select the transaction you want to check.
3. Choose Open in Explorer. The wallet opens the transaction in the explorer it uses.
4. Read the status: pending, confirmed and the confirmation count.
5. Compare the amount and the address with your own record.

A payment with no confirmation can still be waiting in the mempool. A payment with one confirmation is in a block. For a large sale or a first payment to a new address, wait for more confirmations. The <a href="https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md">ixcoin network status guide</a> shows how to read the current block height.

## Check the explorer is on the Ixcoin chain

Several chains share block explorer software. The page header shows the coin name and the network. When the page says Bitcoin or another coin, close it and open the transaction from the wallet again. An address from one chain does not exist on the other.

The <a href="https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md">ixcoin wallet guide</a> covers the transaction history and the tools in the desktop app.

The <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest">current iXcoin Wallet release</a> opens the explorer from the transaction row and keeps the transaction ID in view.

## Explorer questions

### Where can I find the Ixcoin block explorer?

The wallet opens it with Open in Explorer on any transaction. That shortcut opens the explorer for the Ixcoin chain.

### Why does the explorer show my address but not my name?

An explorer shows public chain data. Addresses carry no name unless a service labels them.

### How many confirmations should I wait for?

For a small payment one confirmation is enough. For a large one, wait for several blocks so a reorganisation is less likely to undo the payment.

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
- [Ixcoin network status guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md)
- [Ixcoin wallet guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md)
- [Download the latest iXcoin Wallet release](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest)
