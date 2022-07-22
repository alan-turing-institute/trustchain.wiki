# Using ION

### Subscription details

- Subscription: `MOSIP Development`
- Subscription ID: `a8604fcd-7cc8-4801-a975-a4b777a179a4`
- Resource group: `ION_group`
- VM: `ION`

### Instructions for ION running
TODO: note on how to start up VM on Azure portal.
TODO: note that we remember to shut down VM in the evening.
Recommended using tmux to get panes
TODO: add image and

#### Basic set-up
- Terminal/tmux
- VS code for editting documents

#### Steps
1. **Login:** `ssh ionuser@51.104.16.53`
1. **Start IPFS:** `ipfs daemon`
    - Note: this hogs the shell
    - Stop: `ipfs shutdown`
1. **[Start Mongo DB](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/#start-mongodb):** `sudo systemctl start mongod`
    - Check status: `sudo systemctl status mongod`
    - Stop: `sudo systemctl stop mongod`
    - Restart: `sudo systemctl restart mongod`
1. **Start Bitcoin core v0.20.1 (on testnet):** 
`bitcoind -daemon`
    - Note: `bitcoind` is an alias for `~/bitcoin/bitcoin-0.20.1/bin/bitcoind -conf=/data/bitcoin.conf -daemon`
    - Or to reindex (may take >1 hour): `bitcoind -conf=/data/bitcoin.conf -reindex-chainstate`
    - Check log: `tail -f /data/.bitcoin/testnet3/debug.log`
    - To check block height: `bitcoin-cli -getinfo`
    - **NOTE**: this also shows wallet balances
    - Compare with the network: [Testnet Explorer](https://blockstream.info/testnet/)
    - Stop: `bitcoin-cli stop`
    - Note: `bitcoin-cli` is an alias for `~/bitcoin/bitcoin-0.20.1/bin/bitcoin-cli -conf=/data/bitcoin.conf`
    - Check which port bitcoind is listening on: `netstat -tulpn | grep 'bitcoind'`. Should be 18333 for testnet (8333 for mainnet).
1. **Temporary workaround** for this [upstream issue](https://github.com/decentralized-identity/ion/issues/276)    
    - Nothing to do here (just a note). With a slightly modified `BitcoinClient.js` (see [#379](https://github.com/alan-turing-institute/trustworthy-id/issues/379#issuecomment-1180866458)), and an updated `bitcoin.conf` to load the `sidetreeDefaultWallet` wallet on startup to workaround the `loadwallet` issue.
    - Can check with `bitcoin-cli listwallets`
1. **Start the ION bitcoin service** (hogs the shell)
    ```
    cd ~/ion
    npm run bitcoin
    ```
    - If you get an `ECONNREFUSED` error, make sure bitcoind has started and is listening on the expected port.
    - If the `loadwallet` jRPC call fails, see the comments in [#379](https://github.com/alan-turing-institute/trustworthy-id/issues/379) (but the Temporary workaround above should avoid it).
1. **Start ION core service** (hogs the shell)
    ```
    cd ~/ion
    npm run core
    ```
**The `npm run core` and `npm run bitcoin` must be started in this order.**
1. **Test** by navigating [here](http://51.104.16.53:3000/identifiers/did:ion:test:EiClWZ1MnE8PHjH6y4e4nCKgtKnI1DK1foZiP61I86b6pw), or:
    ```
    curl http://localhost:3000/identifiers/did:ion:test:EiClWZ1MnE8PHjH6y4e4nCKgtKnI1DK1foZiP61I86b6pw | json_pp
    ```
**Note:** This does not work from Turing wifi because the link is not https

### Create a DID
Inside `~/ion`
```
ion operation create
```

This yields:

