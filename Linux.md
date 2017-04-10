## systemd
### Go Ethereum As A Service

    $ more /etc/systemd/system/geth.service 
    [Unit]
    Description=Geth

    [Service]
    Type=simple
    User={user}
    # Environment={KEY}={VALUE}
    # EnvironmentFile=/home/user/.{service}.passwords
    Restart=always
    ExecStart=/usr/bin/geth --rpc

    [Install]
    WantedBy=default.target

And `/home/user/.{service}.passwords`

    KEY=VALUE

### systemd Commands

    # Reload the configuration
    $ sudo systemctl daemon-reload

    # Start / stop / restart
    $ sudo systemctl start {service}
    $ sudo systemctl stop {service}
    $ sudo systemctl restart {service}

    # View the logs
    $ sudo journalctl -u {service}

    # Tail the logs
    $ sudo journalctl -f -u {service}

### Bash 

* Command line editing using vi mode

        set -o vi

* Command line editing not using vi mode (which is the emacs mode)

        set -o emacs