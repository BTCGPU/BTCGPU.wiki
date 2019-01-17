# Highlights

* Dropped the old bitcoin testnet blockchain and started from a brand new genesis block, saving 12G disk space!
* Switch to a state-of-the-art difficulty adjustment algorithm, Zawy’s LWMA, making our next-generation BTG blockchain even more stable.
* Full infrastructure: worldwide full node deployment, pool, faucet, network monitor, SPV wallet (coming soon).

# Why a testnet reset?

There used to be a BTG testnet before the mainnet launch. It helped developers and service providers to integrate BTG and experiment with their products a great deal.

Shortly after the mainnet launch, all users switched to the mainnet. Pools also dropped their testnet support. Nobody was using testnet anymore because it had a large blockchain (12G) and also some known bugs.

However, people still need a testnet for development and testing. We decided to reset the testnet, dedicate some resources to keeping it up and running, and made some accumulated improvements at the same time.

# Technical details

* Changed genesis block
  * Hash: 00000000e0781ebe24b91eedc293adfea2f557b53ec379e78959de3853e6f9f6
  * Time: 1516123516
  * Nonce: 0x56bd5142
  * Bits: 0x1d00ffff
  * Vision: 1
* BTG hard fork height: 1
* Network magic: E2486E45
* Default p2p port: 18338
* Default rpc port: 18332
* Zawy’s LWMA DAA: [details here](https://github.com/zawy12/difficulty-algorithms/issues/3)

# How do I join the testnet?

Yes, you need to **compile the client** by yourself.

We generally don’t provide precompiled binaries for testnet launches, so you will need to build your own client.

Download the master branch of Bitcoin Gold GitHub repository. Then compile the core wallet from the source. The build documents can be found at `docs/build_*.md`. You will want to build the client on the host OS except Windows (Windows binaries must be cross-compiled under Ubuntu).

After successfully building the client, you will be able to find the executable binaries (`bgoldd` for Unix/macOS and `bgoldd.exe` for Windows). Run the testnet by adding `-testnet=1` in the command line flag or `testnet=1` in `bitcoingold.conf`. The client should be able to bootstrap by itself.

# How to upgrade from testnet v2?

1. Delete the testnet v2 blockchain database and BTG core client.
2. Follow “How to join testnet” section to compile the new client.
3. Run the new client to join testnet v3.

Testnet v3 is a completely new blockchain with its own p2p network. The old clients (including 0.15.0.1 and 0.15.0.2) will not be able to join testnet v3.

# Why switch to Zawy’s LWMA?

Because it’s more resistant to large swings in hashpower. This keeps the block find rate more consistent in the face of natural swings, and also means it’s harder for big miners to attempt to manipulate the system. ([Read more](https://github.com/zawy12/difficulty-algorithms/issues/3)) Overall, Zawy’s LWMA is more fair for honest miners.

# Caveat

Soft forks SegWit and CSV will be active on the testnet a few weeks after testnet launch, which is after BIP9 takes effect. Timeline for activation:

* Start signaling: block 2016
* Locked-in: block 4032
* Activated: block 6048

# Resources

* Testnet faucet: http://test-faucet.bitcoingold.org/
* Blockchain Explorer & Insight API: https://test-explorer.bitcoingold.org
* Insight API docs: https://github.com/BTCGPU/insight-api#api-http-endpoints
* Mining pool: http://pool.gold/getstarted/tbtg
* Paper wallet (switch to testnet in Setting page): http://h4x3rotab.github.io/coinbin/index.html#settings
* SPV wallet: ElectrumG with “-testnet=1” flag