There are two variations of the BYTZ program available; one with a graphical user interface (usually referred to as just BYTZ), and a 'headless' version (called [bytzd](bytzd)). They are completely compatible with each other, and take the same command-line arguments, read the same configuration file, and read and write the same data files. You can run one copy of either BYTZ or bytzd on your system at a time (if you accidently try to launch another, the copy will let you know that BYTZ or bytzd is already running and will exit).

Table of Contents
-----------------
- [Linux Quickstart](#linux-quickstart)
- [Command-line arguments](#command-line-arguments)
- [Bytz.conf Configuration File](#bytzconf-configuration-file)
- [Sample Bytz.conf](#sample-bytzconf)
- [Platforms](#platforms)
  - [Windows](#windows)
    - [Start automatically](#start-automatically)
    - [Batch automation](#batch-automation)
  - [Mac](#mac)
  - [Linux](#linux)
- [See Also](#see-also)

## Linux Quickstart

The simplest way to start from scratch with the command line client, automatically syncing blockchain and creating a wallet, is to just run this command (without arguments) from the directory containing your bytzd binary:

  ./bytzd

To run with the standard GUI interface:

  ./bytz-qt

## Command-line arguments

These commands are accurate as of BYTZ Core version **v0.2.0.1-[2f804c7d5]()**.

||  Command  | Description |
 ------- | :-------: | ----------: |
||  -? | Print this help message and exit |
||  -alertnotify= | Execute command when a relevant alert is received or we see a really long fork (%s in cmd is replaced by message) |
|| -assumevalid= | If this block is in the chain assume that it and its ancestors are valid and potentially skip their script verification (0 to verify all, default:0000000000000000000000000000000000000000000000000000000000000000,testnet: 0000009303aeadf8cf3812f5c869691dbd4cb118ad20e9bf553be434bafe6a52)|
||  -blocknotify=\<cmd> | Execute command when the best block changes (%s in cmd is replaced by block hash)|
||  -blockreconstructionextratxn=\<n>|Extra transactions to keep in memory for compact block reconstructions (default: 100)|
||  -blocksdir=\<dir> | Specify blocks directory (default: \<datadir>/blocks)|
||  -conf=\<file> | Specify configuration file. Relative paths will be prefixed by datadir location. (default: bytz.conf)|
||  -daemon | Run in the background as a daemon and accept commands |
||  -datadir=\<dir> | Specify data directory |
||   -dbcache=\<n> | Set database cache size in megabytes (4 to 16384, default: 300)|
||   -debuglogfile=\<file>| Specify location of debug log file. Relative paths will be prefixed by a net-specific datadir location. (0 to disable; default: debug.log)|
||   -loadblock=\<file>|Imports blocks from external blk000??.dat file on startup|
||   -maxmempool=\<n>|Keep the transaction memory pool below \<n> megabytes (default: 300)|
||   -maxorphantxsize=\<n>|Maximum total size of all orphan transactions in megabytes (default: 10)|
||   -maxrecsigsage=\<n>|Number of seconds to keep LLMQ recovery sigs (default: 604800)|
||   -mempoolexpiry=\<n>|Do not keep transactions in the mempool longer than \<n> hours (default: 336)|
||   -par=\<n>| Set the number of script verification threads (-10 to 16, 0 = auto, \<0 = leave that many cores free, default: 0)|
||   -persistmempool|Whether to save the mempool on shutdown and load on restart (default: 1)|
||   -pid=\<file>|Specify pid file. Relative paths will be prefixed by a net-specific datadir location. (default: bytzd.pid)|
||   -prune=\<n>|Reduce storage requirements by enabling pruning (deleting) of old blocks. This allows the pruneblockchain RPC to be called to delete specific blocks, and enables automatic pruning of old blocks if a target size in MiB is provided. This mode is incompatible with -txindex, -rescan and -disablegovernance=false. Warning: Reverting this setting requires re-downloading the entire blockchain. (default: 0 = disable pruning blocks, 1 = allow manual pruning via RPC, >945 = automatically prune block files to stay under the specified target size in MiB)|
||  -syncmempool|Sync mempool from other nodes on start (default: 1)|
||  -sysperms|Create new files with system default permissions, instead of umask 077 (only effective with disabled wallet functionality)|
||  -version|Print version and exit|
|**Connection options:**|||
||  -addnode=\<ip>|Add a node to connect to and attempt to keep the connection open (see the `addnode` RPC command help for more info). This option can be specified multiple times to add multiple nodes.|
||  -allowprivatenet| Allow RFC1918 addresses to be relayed and connected to (default: 0)|
||  -banscore=\<n>|Threshold for disconnecting misbehaving peers (default: 100)|
||  -bantime=\<n>| Number of seconds to keep misbehaving peers from reconnecting (default: 86400)|
||  -bind=\<addr>| Bind to given address and always listen on it. Use [host]:port notation for IPv6|
||  -connect=\<ip>| Connect only to the specified node; -connect=0 disables automatic connections (the rules for this peer are the same as for -addnode). This option can be specified multiple times to connect to multiple nodes.|
||  -discover| Discover own IP addresses (default: 1 when listening and no -externalip or -proxy)|
||  -dns|Allow DNS lookups for -addnode, -seednode and -connect (default: 1)|
||  -dnsseed| Query for peer addresses via DNS lookup, if low on addresses (default: 1 unless -connect used)|
||  -enablebip61| Send reject messages per BIP61 (default: 1)|
||  -externalip=\<ip>| Specify your own public address|
||  -forcednsseed| Always query for peer addresses via DNS lookup (default: 0)|
||  -listen| Accept connections from outside (default: 1 if no -proxy or -connect)|
||  -listenonion| Automatically create Tor hidden service (default: 1)|
||  -maxconnections=\<n>| Maintain at most \<n> connections to peers (temporary service connections excluded) (default: 250)|
||  -maxreceivebuffer=\<n>| Maximum per-connection receive buffer, \<n>*1000 bytes (default: 5000)|
||  -maxsendbuffer=\<n>| Maximum per-connection send buffer, \<n>*1000 bytes (default: 1000)|
||  -maxtimeadjustment| Maximum allowed median peer time offset adjustment. Local perspective of time may be influenced by peers forward or backward by this amount. (default: 4200 seconds)|
||  -maxuploadtarget=\<n>|| Tries to keep outbound traffic under the given target (in MiB per 24h), 0 = no limit (default: 0)|
||  -onion=\<ip:port>| Use separate SOCKS5 proxy to reach peers via Tor hidden services (default: -proxy)|
||  -onlynet=\<net>| Make outgoing connections only through network \<net> (ipv4, ipv6 or onion). Incoming connections are not affected by this option. This option can be specified multiple times to allow multiple networks.|
||  -peerbloomfilters| Support filtering of blocks and transaction with bloom filters (default: 1)|
||  -peertimeout=\<n>|Specify p2p connection timeout in seconds. This option determines the amount of time a peer may be inactive before the connection to it is dropped. (minimum: 1, default: 60)|
||  -permitbaremultisig|Relay non-P2SH multisig (default: 1)|
||  -port=\<port>| Listen for connections on \<port> (default: 37415 or testnet: 47415)|
||  -proxy=\<ip:port>| Connect through SOCKS5 proxy|
||  -proxyrandomize| Randomize credentials for every proxy connection. This enables Tor stream isolation (default: 1)|
||  -seednode=\<ip>| Connect to a node to retrieve peer addresses, and disconnect. This option can be specified multiple times to connect to multiple nodes.|
||  -socketevents=\<mode>| Socket events mode, which must be one of 'select', 'poll', 'epoll' or 'kqueue', depending on your system (default: Linux - 'epoll', FreeBSD/Apple - 'kqueue', Windows - 'select')|
||  -timeout=\<n>|Specify connection timeout in milliseconds (minimum: 1, default: 5000)|
||  -torcontrol=\<ip>:\<port>|Tor control port to use if onion listening enabled (default: 127.0.0.1:9051)|
||  -torpassword=\<pass>|Tor control port password (default: empty)|
||  -upnp|Use UPnP to map the listening port (default: 0)|
||  -whitebind=\<addr>|Bind to given address and whitelist peers connecting to it. Use [host]:port notation for IPv6|
||  -whitelist=\<IP address or network>| Whitelist peers connecting from the given IP address (e.g. 1.2.3.4) or CIDR notated network (e.g. 1.2.3.0/24). Can be specified multiple times. Whitelisted peers cannot be DoS banned and their transactions are always relayed, even if they are already in the mempool, useful e.g. for a gateway|
|**Indexing options:**|||
||  -addressindex| Maintain a full address index, used to query for the balance, txids and unspent outputs for addresses (default: 0)|
||  -reindex| Rebuild chain state and block index from the blk*.dat files on disk|
||  -reindex-chainstate| Rebuild chain state from the currently indexed blocks|
||  -reindex-tokens|Rebuld the token database|
||  -spentindex|Maintain a full spent index, used to query the spending txid and input index for an outpoint (default: 0)|
||  -timestampindex|Maintain a timestamp index for block hashes, used to query blocks hashes by a range of timestamps (default: 0)|
||  -txindex|Maintain a full transaction index, used by the getrawtransaction rpc call (default: 1)|
||Masternode options:||
||  -llmq-data-recovery=\<n>|Enable automated quorum data recovery (default: 1)|
||  -llmq-qvvec-sync=\<quorum_name>:\<mode>|Defines from which LLMQ type the masternode should sync quorum verification vectors. Can be used multiple times with different LLMQ types. \<mode>: 0 (sync always from all quorums of the type defined by \<quorum_name>), 1 (sync from all quorums of the type defined by \<quorum_name> if a member of any of the quorums)|
||  -masternodeblsprivkey=\<hex>| Set the masternode BLS private key and enable the client to act as a masternode|
||  -platform-user=\<user>| Set the username for the "platform user", a restricted user intended to be used by Bytz Platform, to the specified username.|
||Statsd options:||
||  -statsenabled|Publish internal stats to statsd (default: 0)|
||  -statshost=\<ip>| Specify statsd host (default: 127.0.0.1)|
||  -statshostname=\<ip>|Specify statsd host name (default: )|
||  -statsns=\<ns>|Specify additional namespace prefix (default: )|
||  -statsperiod=\<seconds>|Specify the number of seconds between periodic measurements (default: 60)|
||  -statsport=\<port>|Specify statsd port (default: 8125)|
|**Wallet options:**|||
||  -createwalletbackups=\<n>|Number of automatic wallet backups (default: 10)|
||  -disablewallet|Do not load the wallet and disable wallet RPC calls|
||  -instantsendnotify=\<cmd>|Execute command when a wallet InstantSend transaction is successfully locked (%s in cmd is replaced by TxID)|
||  -keypool=\<n>|Set key pool size to \<n> (default: 1000)|
||  -rescan=\<mode>| Rescan the block chain for missing wallet transactions on startup (1 = start from wallet creation time, 2 = start from genesis block)|
||  -salvagewallet|Attempt to recover private keys from a corrupt wallet on startup|
||  -spendzeroconfchange|Spend unconfirmed change when sending transactions (default: 1)|
||  -upgradewallet| Upgrade wallet to latest format on startup|
||  -wallet=\<path>|Specify wallet database path. Can be specified multiple times to load multiple wallets. Path is interpreted relative to \<walletdir> if it is not absolute, and will be created if it does not exist (as a directory containing a wallet.dat file and log files). For backwards compatibility this will also accept names of existing data files in \<walletdir>.)|
||  -walletbackupsdir=\<dir>|Specify full path to directory for automatic wallet backups (must exist)|
||  -walletbroadcast| Make the wallet broadcast transactions (default: 1)|
||  -walletdir=\<dir>| Specify directory to hold wallets (default: \<datadir>/wallets if it exists, otherwise \<datadir>)|
||  -walletnotify=\<cmd>|Execute command when a wallet transaction changes (%s in cmd is replaced by TxID)|
||  -zapwallettxes=\<mode>|Delete all wallet transactions and only recover those parts of the blockchain through -rescan on startup (1 = keep tx meta data e.g. account owner and payment request information, 2 = drop tx meta data)|
||  -discardfee=\<amt>| The fee rate (in BYTZ/kB) that indicates your tolerance for discarding change by adding it to the fee (default: 0.001). Note: An output is discarded if it is dust at this rate, but we will always discard up to the dust relay fee and a discard fee above that is limited by the fee estimate for the longest target|
||  -fallbackfee=\<amt>| A fee rate (in BYTZ/kB) that will be used when fee estimation has insufficient data (default: 0.0001)|
||  -mintxfee=\<amt>|Fees (in BYTZ/kB) smaller than this are considered zero fee for transaction creation (default: 0.0001)|
||  -paytxfee=\<amt>|Fee (in BYTZ/kB) to add to transactions you send (default: 0.00)|
||  -txconfirmtarget=\<n>|If paytxfee is not set, include enough fee so transactions begin confirmation on average within n blocks (default: 6)|
||  -hdseed=\<hex>|User defined seed for HD wallet (should be in hex). Only has effect during wallet creation/first start (default: randomly generated)|
||  -mnemonic=\<text>| User defined mnemonic for HD wallet (bip39). Only has effect during wallet creation/first start (default: randomly generated)|
||  -mnemonicpassphrase=\<text>| User defined mnemonic passphrase for HD wallet (BIP39). Only has effect during wallet creation/first start (default: empty string)
||  -usehd|Use hierarchical deterministic key generation (HD) after BIP39/BIP44. Only has effect during wallet creation/first start (default: 0)|
||  -keepass|Use KeePass 2 integration using KeePassHttp plugin (default: 0)|
||  -keepassid=\<id>| KeePassHttp id for the established association|
||  -keepasskey=\<key>|KeePassHttp key for AES encrypted communication with KeePass|
||  -keepassname=\<name>|Name to construct url for KeePass entry that stores the wallet passphrase|
||  -keepassport=\<port>|Connect to KeePassHttp on port \<port> (default: 19455)|
||  -coinjoinamount=\<n>|Target CoinJoin balance (2-2000000000, default: 1000)|
||  -coinjoinautostart|Start CoinJoin automatically (0-1, default: 0)|
||  -coinjoindenomsgoal=\<n>|Try to create at least N inputs of each denominated amount (10-100000,default: 50)|
||  -coinjoindenomshardcap=\<n>|Create up to N inputs of each denominated amount (10-100000, default: 300)|
||  -coinjoinmultisession|Enable multiple CoinJoin mixing sessions per block, experimental (0-1, default: 0)|
||  -coinjoinrounds=\<n>| Use N separate masternodes for each denominated input to mix funds (2-16, default: 4)|
||  -coinjoinsessions=\<n>|Use N separate masternodes in parallel to mix funds (1-10, default: 4)|
||  -enablecoinjoin|Enable use of CoinJoin for funds stored in this wallet (0-1, default: 0)|
|**ZeroMQ notification options:**|||
||  -zmqpubhashblock=\<address>|Enable publish hash block in \<address>|
||  -zmqpubhashgovernanceobject=\<address>|Enable publish hash of governance objects (like proposals) in \<address>
||  -zmqpubhashgovernancevote=\<address>|Enable publish hash of governance votes in \<address>|
||  -zmqpubhashinstantsenddoublespend=\<address>|Enable publish transaction hashes of attempted InstantSend double spend in \<address>|
||  -zmqpubhashrecoveredsig=\<address>|Enable publish message hash of recovered signatures recovered by LLMQs) in \<address>|
||  -zmqpubhashtx=\<address>|Enable publish hash transaction in \<address>|
||  -zmqpubhashtxlock=\<address>| Enable publish hash transaction (locked via InstantSend) in \<address>|
||  -zmqpubrawblock=\<address>|Enable publish raw block in \<address>|
||  -zmqpubrawinstantsenddoublespend=\<address>|Enable publish raw transactions of attempted InstantSend double spend in \<address>|
||  -zmqpubrawrecoveredsig=\<address>|Enable publish raw recovered signatures (recovered by LLMQs) in \<address>|
||  -zmqpubrawtx=\<address>|Enable publish raw transaction in \<address>|
||  -zmqpubrawtxlock=\<address>|Enable publish raw transaction (locked via InstantSend) in \<address>|
|**Debugging/Testing options:**|||
||  -debug=\<category>|Output debugging information (default: 0, supplying \<category> is optional). If \<category> is not supplied or if \<category> = 1, output all debugging information. \<category> can be: net, tor, mempool, http, bench, zmq, db, rpc, estimatefee, addrman, selectcoins, reindex, cmpctblock, rand, prune, proxy, mempoolrej, libevent, coindb, qt, leveldb, chainlocks, gobject, instantsend, keepass, llmq, llmq-dkg, llmq-sigs, mnpayments, mnsync, coinjoin, spork, netconn, zerocoin, staking, token.|
||  -debugexclude=\<category>|Exclude debugging information for a category. Can be used in conjunction with -debug=1 to output debug logs for all categories except one or more specified categories.|
||  -disablegovernance|Disable governance validation (0-1, default: 0)|
||  -help-debug|Show all debugging options (usage: --help -help-debug)|
||  -highsubsidyblocks=\<n>|The number of blocks with a higher than normal subsidy to mine at the start of a devnet (default: 0)|
||  -highsubsidyfactor=\<n>|The factor to multiply the normal block subsidy by while in the highsubsidyblocks window of a devnet (default: 1)|
||  -llmqchainlocks=\<quorum name>| Override the default LLMQ type used for ChainLocks on a devnet. Allows using ChainLocks with smaller LLMQs. (default: llmq_20_60)|
||  -llmqdevnetparams=\<size:threshold>|Override the default LLMQ size for the LLMQ_DEVNET quorum (default:10:6)|
||  -llmqinstantsend=\<quorum name>|Override the default LLMQ type used for InstantSend on a devnet. Allows using InstantSend with smaller LLMQs. (default: llmq_20_60)|
||  -llmqtestparams=\<size:threshold>|Override the default LLMQ size for the LLMQ_TEST quorum (default: 3:2)|
||  -logips|Include IP addresses in debug output (default: 0)|
||  -logtimestamps|Prepend debug output with timestamp (default: 1)|
||  -maxtxfee=\<amt>| Maximum total fees (in BYTZ) to use in a single wallet transaction or raw transaction; setting this too low may abort large transactions (default: 0.10)|
||  -minimumdifficultyblocks=\<n>|The number of blocks that can be mined with the minimum difficulty at the start of a devnet (default: 0)|
||  -minsporkkeys=\<n>|Overrides minimum spork signers to change spork value. Only useful for regtest and devnet. Using this on mainnet or testnet will ban you.|
||  -printtoconsole|Send trace/debug info to console instead of debug.log file|
||  -printtodebuglog|Send trace/debug info to debug.log file (default: 1)|
||  -shrinkdebugfile|Shrink debug.log file on client startup (default: 1 when no -debug)|
||  -sporkaddr=\<bytzaddress>|Override spork address. Only useful for regtest and devnet. Using this on mainnet or testnet will ban you.|
||  -sporkkey=\<privatekey>|Set the private key to be used for signing spork messages.|
||  -uacomment=\<cmt>|Append comment to the user agent string|
|**Chain selection options:**|||
||  -devnet=\<name>|Use devnet chain with provided name|
||  -testnet|Use the test chain|
||Node relay options:||
||  -bytespersigop|Minimum bytes per sigop in transactions we relay and mine (default: 20)|
||  -datacarrier|Relay and mine data carrier transactions (default: 1)|
||  -datacarriersize|Maximum size of data in data carrier transactions we relay and mine (default: 184)|
||  -minrelaytxfee=\<amt>|Fees (in BYTZ/kB) smaller than this are considered zero fee for relaying, mining and transaction creation (default: 0.0001)|
||  -whitelistforcerelay|Force relay of transactions from whitelisted peers even if they violatelocal relay policy (default: 1)
||  -whitelistrelay|Accept relayed transactions received from whitelisted peers even when not relaying transactions (default: 1)|
|**Block creation options:**|||
||  -blockmaxsize=\<n>|Set maximum block size in bytes (default: 2000000)|
||  -blockmintxfee=\<amt>|Set lowest fee rate (in BYTZ/kB) for transactions to be included in block creation. (default: 0.00001)|
||  -bytzstake=\<n>|Enable or disable staking functionality for BYTZ inputs (0-1, default: 1)|
||  -reservebalance=\<n>|Keep the specified amount available for spending at all times (default: 0)|
||  -staking=\<n>|Enable staking functionality (0-1, default: 1)|
|**RPC server options:**|||
||  -rest|Accept public REST requests (default: 0)|
||  -rpcallowip=\<ip>|Allow JSON-RPC connections from specified source. Valid for \<ip> are a single IP (e.g. 1.2.3.4), a network/netmask (e.g. 1.2.3.4/255.255.255.0) or a network/CIDR (e.g. 1.2.3.4/24). This option can be specified multiple times|
||  -rpcauth=\<userpw>|Username and hashed password for JSON-RPC connections. The field \<userpw> comes in the format: \<USERNAME>:\<SALT>$\<HASH>. A canonical python script is included in share/rpcuser. The client then connects normally using the rpcuser=\<USERNAME>/rpcpassword=\<PASSWORD> pair of arguments. This option can be specified multiple times|
||  -rpcbind=\<addr>[:port]|Bind to given address to listen for JSON-RPC connections. Do not expose the RPC server to untrusted networks such as the public internet! This option is ignored unless -rpcallowip is also passed. Port is optional and overrides -rpcport. Use [host]:port notation for IPv6. This option can be specified multiple times (default: 127.0.0.1 and ::1 i.e., localhost, or if -rpcallowip has been specified, 0.0.0.0 and :: i.e., all addresses)|
||  -rpccookiefile=\<loc>|Location of the auth cookie. Relative paths will be prefixed by a net-specific datadir location. (default: data dir)|
||  -rpcpassword=\<pw>|Password for JSON-RPC connections|
||  -rpcport=\<port>|Listen for JSON-RPC connections on \<port> (default: 37414 or testnet: 47414)|
||  -rpcthreads=\<n>|Set the number of threads to service RPC calls (default: 4)|
||  -rpcuser=\<user>|Username for JSON-RPC connections|
||  -server|Accept command line and JSON-RPC commands|

Many of the boolean options can also be set to off by specifying them with a "no" prefix: e.g. -nodnseed.

## Bytz.conf Configuration File
All command-line options (except for -conf) may be specified in a configuration file, and all configuration file options may also be specified on the command line. Command-line options override values set in the configuration file.

The configuration file is a list of setting=value pairs, one per line, with optional comments starting with the '#' character.

An empty configuration file is automatically created on first run. By default, BYTZ (or bytzd) will look for a file named 'bytz.conf' in the BYTZ [data directory](Data-Directory), but both the data directory and the configuration file path may be changed using the -datadir and -conf command-line arguments.

| Operating System | Default BYTZ datadir | Typical path to configuration file |
 ----------------- | :-----------------: | ---------------------------------: |
| Windows | %APPDATA%\Bytzcoin\ | C:\Users\username\AppData\Roaming\Bytzcoin\bytz.conf
| Linux | $HOME/.bytzcoin/ | /home/username/.bytzcoin/bytz.conf
| Mac OSX | $HOME/Library/Application Support/Bytzcoin/ | /Users/username/Library/Application Support/Bytzcoin/bytz.conf

Note: if running BYTZ in testnet mode, the sub-folder "testnet" will be appended to the data directory automatically.

## Sample Bytz.conf

See [bytz.conf examples](https://github.com/bytzcurrency/BYTZ/blob/master/contrib/debian/examples/bytz.conf) for an up-to-date sample.

## Platforms
### Windows

#### Start automatically
To configure the BYTZ client to start automatically:

You might use the configuration-file, or the GUI-Settings:

Settings -> Options

then mark the checkbox titled:
 - [X] Start BYTZ on system startup



#### Batch automation
To work with batch, you have to start the daemon (bytzd.exe). The bytzd.exe run with option "-server" will respond with GUI-messages you are not able to process its answers.

### Mac


### Linux


## See Also

* [Data directory]()
