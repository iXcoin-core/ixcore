![ixcore merged mining auxpow tree](assets/ixcoin-wallet-desktop-self-custody-app-banner.png)

# ixcore: IXCoin Core with Merged Mining (Auxpow)

The IXCoin Core integration tree with the merged mining (auxpow) branch. The downloads below are the companion iXcoin Wallet desktop app for Ixcoin (IXC).

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.14.2

<p align="center"><a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`ixcoin-core-wallet-v0.14.2-win.exe`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`ixcoin-core-wallet-v0.14.2-macos.dmg`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz`](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest/download/ixcoin-core-wallet-v0.14.2-linux-gnu.tar.gz) |


## What this repository does

ixcore is the IXCoin Core integration tree that carries the merged mining (auxpow) code in its auxpow branch. It is written in C++ and released under the MIT license. The tree is a descendant of the Bitcoin Core code base, the same code family from which Ixcoin started in August 2011.

Merged mining lets a Bitcoin miner place an Ixcoin proof inside a Bitcoin block. The auxpow branch holds the code that checks that proof and accepts the Ixcoin block. Ixcoin has used merged mining since block 45,001 on 31 December 2011, and the branch keeps that rule set with the rest of the node code.

The repository is source code for developers, node operators and researchers who study Ixcoin or run a node. It is not the install source for the desktop wallet. For daily use, download the companion iXcoin Wallet app from the release page. For the plain-language version of the mining rules, read the [ixcoin merged mining guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-merged-mining.md).

## Who uses it

Node operators use ixcore to build and run an Ixcoin node from source when they want a local copy of the chain under their own control. A node stores the blocks, checks the rules and serves wallets and miners on the local network.

Mining pool operators and miners look at the auxpow branch to understand how merged mining works, how the auxiliary proof is built and why a Bitcoin block can secure both chains. The [ixcoin mining guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-mining-guide.md) explains the pool, solo and merged routes from the miner's side.

Developers use the tree to read the consensus code, compare it with Bitcoin Core and prepare changes on a branch. The [what is a Bitcoin fork](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-bitcoin-fork.md) article explains the shared code and the separate chain.

Researchers and long-time holders use the repository to check the supply rule, the block reward and the proof-of-work code themselves, at the source. The [ixcoin wallet guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md) explains the desktop app that holds the coins.

## Setup

Building from source needs a C++ toolchain, the build dependencies and the time to compile the tree. The repository follows the Bitcoin Core build layout, with its own build instructions in the tree and a depends folder for a self-contained dependency build.

1. Install a C++ compiler and the build tools for your system.
2. Clone the repository and check out the auxpow branch.
3. Read the build instructions in the repository for your operating system.
4. Build the node binaries.
5. Start the node and let it sync with the Ixcoin chain.

The first build takes longer than later ones because every library compiles from the source tree. Keep the build output on a fast disk with free space for the compiler cache. When the node starts for the first time, it syncs the chain from peers and checks every block, which takes time on a home connection.

The repository is the right place to build a node from source. For holding and sending IXC, install the companion desktop wallet from the [release page](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest) and check its SHA-256 value before you open the file.

## Contents

The tree keeps the usual Bitcoin Core layout. The src folder holds the node and consensus code, including the merged mining rules. The doc folder holds the build and usage notes. The contrib folder holds helper scripts and deployment tools. The depends folder holds the scripts that build the libraries the node needs.

The auxpow branch is the branch to read for merged mining. The rest of the tree keeps the wallet, networking, block storage and RPC code that a full node needs.

Read the build and usage notes in the doc folder before you change a setting on a running node. Keep a record of the branch and commit you build, so you can return to the same source later. The [release page](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest) covers the desktop app; the [ixcoin network guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-network-status.md) covers the state of the chain.

## Documentation and license

The source code in this repository is released under the [MIT license](https://github.com/iXcoin-core/ixcoin-core-wallet/blob/HEAD/LICENSE). The tree is maintained by the [iXcoin-core account](https://github.com/iXcoin-core).

Start with the [ixcoin merged mining guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-merged-mining.md) for the concept, then the [ixcoin node setup guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-node-setup-guide.md) for the peer and node steps on the desktop wallet. For mining, read the [ixcoin mining guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-mining-guide.md). For the chain history, read the [ixcoin history guide](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-history-2011.md). For the current wallet, use the [release page](https://github.com/iXcoin-core/ixcoin-core-wallet/releases/latest).

The companion desktop wallet is the official way to hold, back up and swap Ixcoin (IXC). Read the [ixcoin wallet guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-guide.md) for the desktop app and the [wallet safety guide](https://github.com/iXcoin-core/ixcoin-wallet-guide/blob/HEAD/ixcoin-wallet-safe.md) for the download rules. Check the [ixcoin reputation explained](https://github.com/iXcoin-core/ixcoin-network-guide/blob/HEAD/ixcoin-reputation-scam.md) page for the questions about the 2011 launch and the published record.
