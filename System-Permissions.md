**This is not required on Raspbian based systems.**


```
$ sudo setcap cap_net_raw,cap_net_admin=eip /usr/lib/jvm/java-XXXXXX-openjdk-XXXXXX/jre/bin/java
$ sudo setcap cap_net_raw,cap_net_admin=eip /usr/bin/python2.7
```

```
$ sudo visudo

# Add this line BELOW the "%sudo   ALL=(ALL:ALL) ALL" line:
your_username   ALL=(ALL:ALL) NOPASSWD: /sbin/iwconfig
``` 
