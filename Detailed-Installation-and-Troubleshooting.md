# Installing Ubuntu using Vagrant for Windows
Prerequisites for Windows: Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads)

Enable [Hyper-V and Virtualization](https://blogs.technet.microsoft.com/canitpro/2015/09/08/step-by-step-enabling-hyper-v-for-use-on-windows-10/) in BIOS settings

Vagrant Install: [Download Vagrant and install vagrant](https://www.vagrantup.com/downloads.html)
```
vagrant init ubuntu/xenial64
vagrant up
vagrant ssh
```
If vagrant ssh stops at 'SSH auth method: private key', then add the following line to 'VagrantFile' in your current folder.
```
config.vm.network "forwarded_port", guest: 22, host: 2222, host_ip: "127.0.0.1", id: 'ssh'
```
Once done, execute the following commands
```
vagrant destroy
vagrant up
vagrant ssh
```

# Installing Ubunutu using Vagrant
[Download Vagrant and install vagrant](https://www.vagrantup.com/downloads.html)
```
vagrant init ubuntu/xenial64
vagrant up
vagrant ssh
```

# Installing pip3
```
sudo apt-get update
sudo apt-get -y install python3-pip
```

# Viewing Veriteem log
Veriteem produces a log file in the directory specified during the VeriteemConfig.py process.  The log can be found at InstallDir/GethData/logs/geth.log.

The following is an example of a new install.

```
WARN [07-17|23:10:22.051] Sanitizing cache to Go's GC limits       provided=1024 updated=666
INFO [07-17|23:10:22.055] Maximum peer count                       ETH=25 LES=0 total=25
INFO [07-17|23:10:22.056] Allocated cache and file handles         database=/home/ubuntu/Vtegrity/GethData/geth/chaindata cache=16 handles=16
INFO [07-17|23:10:22.062] Writing custom genesis block
INFO [07-17|23:10:22.101] Persisted trie from memory database      nodes=356 size=61.41kB time=3.543628ms gcnodes=0 gcsize=0.00B gctime=0s livenodes=1 livesize=0.00B
INFO [07-17|23:10:22.101] Successfully wrote genesis state         database=chaindata                                     hash=c5a9e4…a996a1
INFO [07-17|23:10:22.101] Allocated cache and file handles         database=/home/ubuntu/Vtegrity/GethData/geth/lightchaindata cache=16 handles=16
INFO [07-17|23:10:22.106] Writing custom genesis block
INFO [07-17|23:10:22.122] Persisted trie from memory database      nodes=356 size=61.41kB time=1.613775ms gcnodes=0 gcsize=0.00B gctime=0s livenodes=1 livesize=0.00B
INFO [07-17|23:10:22.122] Successfully wrote genesis state         database=lightchaindata                                     hash=c5a9e4…a996a1
WARN [07-17|23:10:22.157] Sanitizing cache to Go's GC limits       provided=1024 updated=666
INFO [07-17|23:10:22.157] Maximum peer count                       ETH=25 LES=0 total=25
INFO [07-17|23:10:22.158] Starting peer-to-peer node               instance=Geth/v1.8.13-veriteem-0.1.12-5d30be41/linux-amd64/go1.9.4
INFO [07-17|23:10:22.158] Allocated cache and file handles         database=/home/ubuntu/Vtegrity/GethData/geth/chaindata cache=499 handles=512
INFO [07-17|23:10:22.175] Initialised chain configuration          config="{ChainID: 18534400 Homestead: 1 DAO: <nil> DAOSupport: false EIP150: 2 EIP155: 3 EIP158: 3 Byzantium: 4 Constantinople: <nil> Engine: clique}"
INFO [07-17|23:10:22.175] Initialising Ethereum protocol           versions="[63 62]" network=18534400
INFO [07-17|23:10:22.176] Loaded most recent local header          number=0 hash=c5a9e4…a996a1 td=1
INFO [07-17|23:10:22.176] Loaded most recent local full block      number=0 hash=c5a9e4…a996a1 td=1
INFO [07-17|23:10:22.176] Loaded most recent local fast block      number=0 hash=c5a9e4…a996a1 td=1
INFO [07-17|23:10:22.176] Regenerated local transaction journal    transactions=0 accounts=0
INFO [07-17|23:10:22.177] Starting P2P networking
INFO [07-17|23:10:22.205] UDP listener up                          self=enode://9467bdf469330cfdac5c3433b52888b8be239b0fab8ec4eecec08681ae8423b4308227962987d454886849e50534cb063a030fabbe14f8b66e156979b9a5cc2e@[::]:60303
INFO [07-17|23:10:22.206] IPC endpoint opened                      url=/home/ubuntu/Vtegrity/GethData/geth.ipc
INFO [07-17|23:10:22.208] RLPx listener up                         self=enode://9467bdf469330cfdac5c3433b52888b8be239b0fab8ec4eecec08681ae8423b4308227962987d454886849e50534cb063a030fabbe14f8b66e156979b9a5cc2e@[::]:60303
INFO [07-17|23:10:22.209] HTTP endpoint opened                     url=http://localhost:8545                   cors=http://localhost:8000 vhosts=localhost
INFO [07-17|23:10:23.165] Unlocked account                         address=0xB09bDC379511653E3124816D54Aa64396Ba7E1a3
INFO [07-17|23:10:23.165] Transaction pool price threshold updated price=0
INFO [07-17|23:10:23.165] Starting mining operation
INFO [07-17|23:10:23.165] Commit new mining work                   number=1 txs=0 uncles=0 elapsed=111.792µs
WARN [07-17|23:10:23.165] Block sealing failed                     err=unauthorized
INFO [07-17|23:10:32.209] Block synchronisation started
INFO [07-17|23:10:32.209] Mining aborted due to sync
INFO [07-17|23:10:32.830] Imported new block headers               count=192 elapsed=90.331ms  number=192 hash=e6742e…34c505 ignored=0
INFO [07-17|23:10:32.894] Imported new block receipts              count=10  elapsed=205.756µs number=10  hash=0570c9…11323f size=40.00B ignored=0
INFO [07-17|23:10:32.912] Imported new block headers               count=192 elapsed=76.850ms  number=384 hash=458753…98b474 ignored=0
INFO [07-17|23:10:33.062] Imported new block headers               count=384 elapsed=144.873ms number=768 hash=0b498c…385d29 ignored=0
INFO [07-17|23:10:33.113] Imported new state entries               count=511 elapsed=189.956µs processed=511 pending=4165 retry=0 duplicate=0 unexpected=0
```

Import items to see are:
* Initialised chain configuration
* * ChainID: 18534400
* * Engine: clique
* Imported new block headers
* Imported new block receipts
* Non-Guardian nodes will see "Block sealing failed err=unauthorized" as only Guardians may close blocks.

# Unable to launch contract
* Only Guardian accounts may launch a contract.  There are two lists of Guardians: clique (Proof of Authority) and AccessRights (Rights management contract).
* Verify account being used to launch contract is in the AccessRights Guardianship list.
* Capture log while attempting to launch contract
* Verify contract has not already been launched.

# Unable to write to contract
* Contracts are owned by Guardians, and only their Contributors are allowed to write into the contract.  Further, a contributor account may only be owned by a single Guardian.  If an entity needs to contrbute to multiple Guardianships, they must use two different accounts.
* Read Guardianship for target conract.
* Read Guardianship for Contributor account.
* If both the contract and Contributor have the same Guardianship, then access rights to the contract should be checked.  The Guardian may have disabled writing if they have halted the contract, or they have issued an update.
* When all else fails, start a log an reissue the command.
* The following is an example of a successful write
* The following is an example of a rejected write

# Unable to read from contract

# VeriteemCL.py or Veriteem.py: Unable to attach to remote geth
* Veriteem agent must be running in the background.  By default Veriteem does not auto start when a node us rebooted.
* To restart Veriteem:
```
VeriteemConfig.py -r
```