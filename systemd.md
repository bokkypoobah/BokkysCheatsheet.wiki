## Go Ethereum As A Service

    user@host:~$ more /etc/systemd/system/geth.service 
    [Unit]
    Description=Geth

    [Service]
    Type=simple
    User={user}
    Environment={KEY}={VALUE}
    EnvironmentFile=/home/user/.{service}.passwords
    Restart=always
    ExecStart=/usr/bin/geth --rpc

    [Install]
    WantedBy=default.target

And `/home/user/.{service}.passwords

    KEY=VALUE

## systemd commands

    # Reload the configuration
    user@host:~$ sudo systemctl daemon-reload

    # Start / stop / restart
    user@host:~$ sudo systemctl start {service}
    user@host:~$ sudo systemctl stop {service}
    user@host:~$ sudo systemctl restart {service}

    # View the logs
    user@host:~$ sudo journalctl -u {service}

    # Tail the logs
    user@host:~$ sudo journalctl -f -u {service}