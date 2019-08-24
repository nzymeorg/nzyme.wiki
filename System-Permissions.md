**None of this is required on Raspbian based systems.**

## Allowing Java and Python to open a PCAP handle

On some systems, you have to allow your local user to open PCAP handles. Nzyme will complain with a permission error if this change is required:

```
$ sudo setcap cap_net_raw,cap_net_admin=eip /usr/lib/jvm/java-XXXXXX-openjdk-XXXXXX/jre/bin/java
$ sudo setcap cap_net_raw,cap_net_admin=eip /usr/bin/python2.7
```

If your `sudo` configuration requires you to enter a password, the `channel_hop_command` cannot succeed and will hang, waiting for someone to enter a password. A workaround is to allow your local user to execute sudo for the `channel_hop_command` binary without entering a password:

```
$ sudo visudo

# Add this line BELOW the "%sudo   ALL=(ALL:ALL) ALL" line:
your_username   ALL=(ALL:ALL) NOPASSWD: /sbin/iwconfig
``` 
