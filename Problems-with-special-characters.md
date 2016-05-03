###Records with special characters are not shown (including accents)

In Linux systems the driver version must be set in `freetds.conf` to the right use of charset pages.

The file is usually found in `/etc/freetds/freetds.conf`. Set the configuration at global section as the following example:

    [global]
        # TDS protocol version
        tds version = 5.0
