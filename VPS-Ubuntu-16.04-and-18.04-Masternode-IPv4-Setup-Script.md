**Setup/Update/Reinstall Cryptocurrency Masternode IPv4 script:**


`sudo apt-get update -y && cd ~/ && sudo apt-get install curl -y && bash <(curl -s https://raw.githubusercontent.com/CCYofficial/MN-Script-IPv4/master/ccy_IPv4.sh) | tee ~/ccy_masternode_installation.log`



**Commands to operate Cryptocurrency node:**

`cryptocurrency-cli getinfo` Returns an object containing various state info.

`cryptocurrency-cli masternode status` Print masternode status.

`cryptocurrency-cli stop` Stop node.

`cryptocurrencyd` Start node.


`ufw disable` Disable firewall - use it when you have different masternodes on same VPS.