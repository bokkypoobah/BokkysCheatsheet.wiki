## Ethereum Node Setup

For setting up Ethereum nodes on the ETH and ETC chain using Ubuntu 16x LTS Linux services like Linode or Digital Ocean.

## Requirements

Some minimum requirements. These are just conservatives estimates:
* 4 GB RAM
* 2 CPU threads
* 4 GB swap file
* 40 GB SSD drive

## Linux Setup
* Firewall
  * ufw

<br />

<hr />

## Setting Up A Go Etherem (Geth) Node - ETH Chain Only

### Install Geth

From https://github.com/ethereum/go-ethereum/wiki/Installation-Instructions-for-Ubuntu:

    $ sudo apt-get install software-properties-common
    $ sudo add-apt-repository -y ppa:ethereum/ethereum
    $ sudo apt-get update
    $ sudo apt-get install ethereum

    $ which geth
    /usr/bin/geth

#### Geth Maintenance

    $ sudo apt-get update
    $ sudo apt-get upgrade

#### Setup Geth Service

Set up the following systemd service:

    $ cat /etc/systemd/system/geth.service
    [Unit]
    Description=Geth
    
    [Service]
    Type=simple
    User={your username}
    Restart=always
    ExecStart=/usr/bin/geth --rpc 
    
    [Install]
    WantedBy=default.target

#### Using The Geth Service

    # Start service
    sudo systemctl start geth
    # Stop service
    sudo systemctl stop geth
    # View all geth logs
    sudo journalctl -u geth
    # Tail geth log
    sudo journalctl -f -u geth

#### Geth Blockchain Data Maintenance

* Stop the Geth service
* Remove the `$HOME/.ethereum/geth/chaindata` directory periodically or run `geth removedb`
* Start the Geth Service and it will fast sync

<br />

<hr />

## Setting Up A Parity Node - ETH or ETC Chains

### Install Parity

From https://github.com/paritytech/parity/releases, download the Linux x86_64 .deb file.

    $ wget http://d1h4xl4cr1h0mo.cloudfront.net/v1.6.6/x86_64-unknown-linux-gnu/parity_1.6.6_amd64.deb
    $ sudo apt install ./parity_1.6.6_amd64.deb

    $ which parity
    /usr/bin/parity

#### Parity Maintenance

* Manually update the parity binaries

#### Parity Blockchain Data Maintenance

* Stop the Parity service
* Remove the `$HOME/.local/share/io.parity/ethereum/chains/ethereum` for the ETH chain and `$HOME/.local/share/io.parity/ethereum/chains/classic` for the ETC chain
* Start the Parity service
