**Introduction**

This guide is for a multi Masternodes, on a **Ubuntu 16.04 64bit** server (VPS) and will be controlled from the wallet on your local computer (Control wallet). The wallets on the VPS will be referred to as the Remote wallets.

You will need your server details for progressing through this guide.

First the basic requirements:

    1. 5000 CCY for each Masternode.
    2. The main computer (Your everyday computer) – This will run the control wallet, hold your collaterals of 5000 CCY and can be turned on and off without affecting the Masternodes.
    3. Server (VPS – The computer that will be on 24/7).
    4. A unique IP address for your VPS / Remote wallets.
    5. VPS server needs 200MB RAM memory for each Masternode.

The basic reasoning for these requirements is that you get to keep your coins in your local wallet and host your Masternodes remotely, securely.


**Configuration**

1) Using the control wallet, enter the debug console (Tools > Debug console) and type the following command:
`masternode genkey`. You need one Masternode private key for each Masternode (This will be the masternode’s privkey. We’ll use this later.).

2) Using the control wallet still, enter the following command: 

`getaccountaddress chooseAnyNameForYourMasternode`

You can use same address for many Masternodes, but better create new address for each Masternode.

3) Still in the control wallet, send 5000 CCY to the address you generated in step 2. Use coin control feature to send those coins, to avoid using previous 5000 coins. (Be 100% sure that you entered the address correctly. You can verify this when you paste the address into the “Pay To:” field, the label will auto-populate with the name you chose”, also make sure this is exactly 5000 CCY; No less, no more.)

4) Still in the control wallet, enter the command into the console:
`masternode outputs` (This gets the proof of transaction of sending 5000 CCY)

5) Still on the main computer, open Masternode configuration file by Tools > Open Masternode Configuration File and add the following line to it:

 <Name of Masternode(Use the name you entered earlier for simplicity)> <Unique IP address>:5535 <The result of Step 1> <Result of Step 4> <The number after the long line in Step 4>

Example: `MN1 31.14.135.27:5535 112WPpkqbr7sr6Si4fdsfssjjapuFzAXwETCrpPJubnrmU6aKzh aaf4965ea57a68d0e6dd384324dfd28cfbe0c801015b973e7331db8ce018716999 1`

`MN2 31.14.135.27:5535 222WPpkqbr7sr6Si4fdsfssjjapuFzAXwETCrpPJubnrmU6aKzh bbf4965ea57a68d0e6dd384324dfd28cfbe0c801015b973e7331db8ce018712777 0`

`MN3 31.14.135.27:5535 332WPpkqbr7sr6Si4fdsfssjjapuFzAXwETCrpPJubnrmU6aKzh ccf4965ea57a68d0e6dd384324dfd28cfbe0c801015b973e7331db8ce018711555 1`

Substitute it with your own values and without the “<>”s


**VPS Remote wallet install**

6) Log in to your VPS console as root or sudo user and copy paste lines:

    `cd ~ && sudo apt-get update && sudo apt-get install unzip nano build-essential libtool bsdmainutils autotools-dev autoconf pkg-config automake python3 libssl-dev libgmp-dev libzmq3-dev libevent-dev libboost-all-dev software-properties-common -y && sudo add-apt-repository ppa:bitcoin/bitcoin -y && sudo apt-get update && sudo apt-get install libdb4.8-dev libdb4.8++-dev libminiupnpc-dev libevent-2.0-5 libevent-pthreads-2.0-5 libevent-dev -y`

    `wget https://github.com/CCYofficial/CCY/releases/latest/download/cryptocurrency.ubuntu16.04.zip && unzip cryptocurrency.ubuntu16.04.zip && mkdir ccy1 && cp cryptocurrencyd ./ccy1 && cp cryptocurrency-cli ./ccy1 && cp cryptocurrency-tx ./ccy1 && cd ccy1 && wget https://github.com/CCYofficial/CCY/releases/latest/download/cryptocurrency-bootstrap.zip && unzip cryptocurrency-bootstrap.zip && rm cryptocurrency-bootstrap.zip && cd`

 
Configuration Cont.

7) Now on the VPS, create configuration file:

    `nano ~/ccy1/cryptocurrency.conf`

  Make the config look like this:


    rpcuser=YOURRANDOMUSERNAME
    rpcpassword=YOURRANDOMLONGPASSWORD
    rpcallowip=127.0.0.1
    server=1
    daemon=1
    logtimestamps=1
    maxconnections=90
    masternode=1
    rpcport=10001
    masternodeprivkey=Result of Step 1
    masternodeaddr=YOURVPSIP:5535
    bind=YOURVPSIP
    listen=0

Make sure to replace rpcuser, rpcpassword with your own. Change masternodeaddr and bind to your VPS IP.

Change rpcport to different for each next masternode, for example 10002 for 2nd masternode (do it later when editing config file for 2nd and another Masternode). 

Use different masternodeprivkey for each masternode, same as used in local Masternode Configuration File (one masternodeprivkey for each config file in VPS).

to exit the editor press 
Ctrl+o, enter and Ctrl+x
 

8) **Start first Masternode**

 Now, you need to start first masternode and let it sync to copy all files to 2nd Masternode directory to avoid fresh syncing of 2nd and another Masternode.
 
`cd ~/ccy1 && ./cryptocurrencyd -datadir=./`

To check wallet info use:

`./cryptocurrency-cli -datadir=./ getinfo`

When wallet is fully synced:

`./cryptocurrency-cli -datadir=./ stop`

`rm debug.log wallet.dat`

9) Make copy of 1st Masternode directory. Copy that directory many times you need, just change number of directory (for example ccy2, ccy3, etc.)

`cd && cp -r ccy1 ccy2`

`cd && cp -r ccy1 ccy3`

etc.

10) Start 1st Masternode again

`cd ~/ccy1 && ./cryptocurrencyd -datadir=./`

11) Start 2nd and another Masternode wallet

First you have to edit 2nd and another config files with different rpcport and masternodeprivkey:

`cd ~/ccy2 && nano cryptocurrency.conf`

Then start it:

`./cryptocurrencyd -datadir=./`

12) Start Masternodes in local wallet.
 
Now, restart Control wallet (local wallet), go to Masternode tab, select masternode and press "Start alias" (collateral transactions have to have minimum 15 confirmations to start Masternodes).


The following should appear:
“Alias: <yourmasternodename>“ 
“Successfully started masternode”,


– Back in the VPS (remote wallet) and check Masternode status (change ccy1 to ccy2 and another wallet directory for status of each Masternode)

`~/ccy1/./cryptocurrency-cli -datadir=./ masternode status`

You should see something like:

    {
    “txhash” : “334545645643534534324238908f36ff4456454dfffff51311”,
    “outputidx” : 0,
    “netaddr” : “45.11.111.111:5535”,
    “addr” : “G6fujc45645645445645R7TiCwexx1LA1”,
    “status” : 4,
    “message” : “Masternode successfully started”
    }

Congratulations! You have successfully created your Masternodes!