[What is a full node?](https://bitcoin.org/en/full-node)

There are two main methods to get a full node up and running. You can either build from the source code or you can download the pre-compiled version and just install it.

Most people will likely download the pre-compiled version. It is the easiest and simplest method.

For the full and proper process, follow below. There are many ways to do this and it all depends on how fast you want to be up and running. A few extra steps during the setup process can SIGNIFICANTLY reduce the time it takes to get up and running.

Don&#39;t be fooled by the simple method above. It is the easiest and slowest way to get a node up and running.

>
> # TL;DR 
> - Download the Windows setup from [here](https://github.com/BTCGPU/BTCGPU/releases/download/0.15.0.1/bitcoingold-0.15.0-win64-setup.exe) [bitcoingold-0.15.0-win64-setup.exe](https://github.com/BTCGPU/BTCGPU/releases/download/0.15.0.1/bitcoingold-0.15.0-win64-setup.exe)
> -	Run setup
> -	Let it sync
> -	Use wallet built into the software once the sync has completed (approx. 150Gb so could take a long time)


# Installation

## Platforms

There are two main platforms available, with a third coming as soon as possible:

- Windows x64
  - Source and binaries available here -&gt; [https://github.com/BTCGPU/BTCGPU/releases](https://github.com/BTCGPU/BTCGPU/releases)
  - This walk-through allow you to install on all versions of Window from Windows 7+. Let us know if you get this up and running on an earlier version of Windows or an Embedded or IOT version
- Linux x64
  - Source and binaries available here -&gt; [https://github.com/BTCGPU/BTCGPU/releases](https://github.com/BTCGPU/BTCGPU/releases)
  - Tutorial coming soon!
- Mac OS
  - Source and binaries coming soon!
  - Tutorial will be compiled once the source and binaries become available

### Windows

#### Pre-compiled

- Download the latest fully compiled version [here](https://github.com/BTCGPU/BTCGPU/releases/download/0.15.0.1/bitcoingold-0.15.0-win64-setup.exe)  -&gt; [bitcoingold-0.15.0-win64-setup.exe](https://github.com/BTCGPU/BTCGPU/releases/download/0.15.0.1/bitcoingold-0.15.0-win64-setup.exe)(https://github.com/BTCGPU/BTCGPU/releases/download/0.15.0.1/bitcoingold-0.15.0-win64-setup.exe)
- Run the setup file and follow the instructions.
- It will ask you where you want to install the Bitcoin Gold Core. The default location should be fine for most people. If you are not sure, just select the default location which should be -&gt; C:\Program Files\BitcoinGold. ( **Important**! This is NOT the same location as the blockchain which we will cover later in the &#39;Setup and Initial Sync&#39; section)

### Source code

You can either clone the appropriate branch of the source code, or you can download a compressed copy from [here](https://github.com/BTCGPU/BTCGPU/archive/0.15.0.1.zip) ( [https://github.com/BTCGPU/BTCGPU/archive/0.15.0.1.zip](https://github.com/BTCGPU/BTCGPU/archive/0.15.0.1.zip))

_The rest of the tutorial for this section will follow ASAP! I just wanted to get the simpler method out as quick as possible for all the less technically inclined individuals that are keen to run a full node._

# Setup &amp; Initial sync

Once the setup has been completed the initialization is pretty similar for all platforms. I will focus on the Windows method and highlight any Linux specific variations you need to be aware of.

There are 3 methods to initialize the Bitcoin Gold Core.

Firstly, run the GUI at least once to make sure you select the correct location where the blockchain will be stored. Once you run it it will prompt you whether you want to use the default location or whether you want to choose a custom location. Choose a location where you can comfortably store 200GB or more of data. Once you have done that, it will automatically find an appropriate node and start downloading the blockchain.

## 1. Easy initialization using the GUI

If you leave the GUI open it will download the blockchain from one of the peers on the network as fast as it can. This is the slowest and safest way to do it. We don&#39;t specifically recommend this as it takes very long and there is currently a huge load on the few nodes that are currently up making it quite difficult for all nodes to download the blockchain. We recommend one of the other methods.

## 2.Initializing (using the CLI (command line interface)

Don&#39;t be afraid of the small black window aka the &#39;command prompt&#39;. It&#39;s simple and easy to follow. Just follow the steps one by one and you will be fine. We will first download the blockchain from a Bitcoin core node which will download everything until the block where the fork for BTG happened. From there we will download the official BTG transactions from other BTG nodes.

- Open your command prompt (aka &quot;Terminal window&quot; in Linux)
- Run the following command (based on your platform):
  - _nslookup_ _seed.bitcoinstats.com_ 
- Choose one of the IP addresses in the list
  - You can also use PingInfoView and copy and paste all the IP addresses into the application to find the IP with the fastest ping response. Download PingInfoView from [here](http://www.nirsoft.net/utils/multiple_ping_tool.html) -&gt; [http://www.nirsoft.net/utils/multiple\_ping\_tool.html](http://www.nirsoft.net/utils/multiple_ping_tool.html)
- Browse to where you have installed the Bitcoin Gold Core application
  - You can also type in the full path to the executable when running the commands, but for our purposes we will browse to the location on the system to make the commands shorter
  - The default location in Windows is &quot;C:\Program Files\BitcoinGold&quot;.
- Browse to the &#39;daemon&#39; folder
- Compile a list of IP addresses of Bitcoin Core nodes as well as Bitcoin Gold Core nodes as well. Start with the list you retrieved earlier using the seed.bitcoinstats.com addresses. We will post a comprehensive list at the end of the article. Add as many node addresses as you can find by calling the following command, one IP address at a time, for **each** IP address:
  - bgold-cli addnode x.x.x.x:8333 add
    - Where x.x.x.x is the IP address of the node
    - For instance, here is one of the nodes I added when configuring my own node: _bgold-cli addnode 109.149.56.88:8333 add_
    - Here is a list of all the live Bitcoin Gold nodes which you can also include in your node lists -> [https://status.bitcoingold.org/dl.php?format=cli](https://status.bitcoingold.org/dl.php?format=cli)
- Open another command prompt window
  - Right-click on the existing command prompt window  
- Browse to the Bitcoin Gold Core installation folder like you did previously and then go into the daemon folder again
- Run the following command:
  - _bgoldd_ _-bootstrap_ _-printtoconsole_ _-connect=x.x.x.x:8333_
    - Where x.x.x.x is a bitcoin node IP address you chose above
  - This will run the Bitcoin Gold Core sync and it will sync the entire blockchain
- This might take some time, so go and have a cup of coffee (or ten).
- Once it reaches the block where the Bitcoin Gold fork happened 49…(something). It will stop the sync process.
- Browse to the root installation folder again
- Delete &#39;peers.data&#39;
- Browse to the &#39;daemon&#39; folder
- Start the Bitcoin Gold Core client using the GUI. There isn&#39;t much data left to download so this should be fine. Alternatively, you can start the application in the command prompt again
- Let it finish downloading the last bit of data. Once it&#39;s done you are running a full Bitcoin Gold Core node while the application is running.

## 3.Creative Initialization using a torrent of the blockchain

Coming soon!

_The wiki is a &#39;living&#39; wiki and will be kept up to date as and when time permits and as things change. Future updates will contain information on the following:_

- _Building the source on Windows &amp; Linux_
- _Download the entire blockchain via torrent to speed up the process_