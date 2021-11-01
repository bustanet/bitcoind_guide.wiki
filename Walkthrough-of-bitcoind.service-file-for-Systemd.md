The Bitcoin Core github project provides several Linux based startup system templates. I have installed bitcoin core on Ubuntu 20.04, which uses the systemd startup system. I am also using bitcoin core 0.21. Here is a detailed walkthrough/explanation of the file and how it works. 

The first thing to note is that you need to pull the correct service file for the version of Bitcoin Core you are using. The service file in the [Master branch](https://github.com/bitcoin/bitcoin/blob/master/contrib/init/bitcoind.service) is different than say the [0.21 branch](https://github.com/bitcoin/bitcoin/blob/0.21/contrib/init/bitcoind.service). 
```
# It is not recommended to modify this file in-place, because it will
# be overwritten during package upgrades. If you want to add further
# options or overwrite existing ones then use
# $ systemctl edit bitcoind.service
# See "man systemd.service" for details.

# Note that almost all daemon options could be specified in
# /etc/bitcoin/bitcoin.conf, but keep in mind those explicitly
# specified as arguments in ExecStart= will override those in the
# config file.
```

```
[Unit]
Description=Bitcoin daemon
After=network.target
```

```
[Service]
ExecStart=/usr/bin/bitcoind -daemon \
                            -pid=/run/bitcoind/bitcoind.pid \
                            -conf=/etc/bitcoin/bitcoin.conf \
                            -datadir=/var/lib/bitcoind
```
A detailed explanation of the command line options used for bitcoind could be found [here](https://en.bitcoinwiki.org/wiki/Running_Bitcoind) and [here](https://en.bitcoinwiki.org/wiki/Bitcoind).
-daemon : used to run bitcoind in the background and is required when using service type forking (see below).
-pid : creates a file that contains the process ID generated when bitcoind is run.
-conf : specifies the locations of the bitcoind configurations file. As noted above the options configured in ExecStart will take precedence over the configuration file. 
-datadir : where bitcoind will store it's data such as debug info and blockchain datal 
 
# Make sure the config directory is readable by the service user
PermissionsStartOnly=true
ExecStartPre=/bin/chgrp bitcoin /etc/bitcoin

# Process management
####################

Type=forking
PIDFile=/run/bitcoind/bitcoind.pid
Restart=on-failure
TimeoutStopSec=600

# Directory creation and permissions
####################################

# Run as bitcoin:bitcoin
User=bitcoin
Group=bitcoin

# /run/bitcoind
RuntimeDirectory=bitcoind
RuntimeDirectoryMode=0710

# /etc/bitcoin
ConfigurationDirectory=bitcoin
ConfigurationDirectoryMode=0710

# /var/lib/bitcoind
StateDirectory=bitcoind
StateDirectoryMode=0710

# Hardening measures
####################

# Provide a private /tmp and /var/tmp.
PrivateTmp=true

# Mount /usr, /boot/ and /etc read-only for the process.
ProtectSystem=full

# Deny access to /home, /root and /run/user
ProtectHome=true

# Disallow the process and all of its children to gain
# new privileges through execve().
NoNewPrivileges=true

# Use a new /dev namespace only populated with API pseudo devices
# such as /dev/null, /dev/zero and /dev/random.
PrivateDevices=true

# Deny the creation of writable and executable memory mappings.
MemoryDenyWriteExecute=true

[Install]
WantedBy=multi-user.target



