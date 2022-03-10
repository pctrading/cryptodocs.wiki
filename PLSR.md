## Dictionary
### Wallet and node
The wallet is the node, there are no separate master/smart nodes in Pulsar Coin
### PoS and PoW
</to be completed> PoS is staking rewards and PoW is mining rewards </to be completed>

## Wallet
### Wallet installation
Install the wallet from [GitHub](https://github.com/PulsarCoin/Pulsar-Coin-Cryptocurrency/releases). Define where your wallet will be stored and make regular backups!

Default path for windows is the Pulsar folder in %APPDATA% (\AppData\Roaming)
### Upgrade
When upgrading **always perform a backup** before starting the upgrade

## Staking
### What is the minimum amount needed for staking?
The minimum is 1 PLSR
### How does stake rewarding work?
The PoS reward is 90 PLSR
### I have an online Wallet, can I use it for staking?
* Beehive wallet: You cannot (at the moment of writing) get staking rewards
### Is my wallet ready to get stake rewards?
For qt-based wallets:
* Make sure you have the **latest version** from [GitHub](https://github.com/PulsarCoin/Pulsar-Coin-Cryptocurrency/releases)
* In your pulsar.conf file make sure to have **Staking=1**
* **Encrypt** your wallet
* **Unlock** your wallet (Check the connections. If you see at least 1, you are unlocked)
* Remain online 24h/24h
### When can I expect a stake reward?
Based on input from fellow miners, consider this:
* You never know, luck is what it mainly takes. A PoS reward is a probability.
* More money in your wallet can lead to faster rewards
### How many peer connections do I need to get a stake reward?
1 is enough! Numbers of connections is not important, however latency is (you might get an orphan block with bad latency as someone else would submit faster)
### Who gets the stake reward?
There is a kind of random selection of a wallet to validate the next block and that address will get the reward

## Debug
### Where can I find the log files?
On windows you can find the debug.log file in the folder where you saved your wallet. Default is %APPDATA% , so \appdata\Roaming\Pulsar\debug.log

## CLI
### Help
* run `./pulsar-cli -h` for basic commands help and `./pulsar-cli help` for Pulsar specific commands (same for the daemon ./pulsard)

## Extra notes, to be checked
* Current block height / 10, rounded up = number of coins for 1 entry. Is this for PoS reward???
* Think about the likelihood you win a block as a 720 blocks per day * <Your Balance>/<Total Staked Coin> = Estimated Amount of PoS blocks won per day
* With about 4500 PLSR in your wallet, you could expect 1 pos award (90 PLSR) per day
* Wallet/daemon should be run with -banscore=10000, also repeatedly unban nodes.
