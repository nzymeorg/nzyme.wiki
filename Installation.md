## Things to keep in mind

A few general things to know before you get started:

* Success will highly depend on how well supported your WiFi adapters and drivers are. Use the [[recommended adapters|Requirements]] for best results. You can get them from Amazon Prime and have them ready in one or two days.
* At least on OSX, your adapter will not switch channels when already connected to a network. Make sure to disconnect from networks before using nzyme with the on-board WiFi adapter. On other systems, switching to monitor mode should disconnect the adapter from a possibly connected network.
* Nzyme works well with both the OpenJDK or the Oracle JDK and requires Java 8. 
* Wifi adapters can draw quite some current and I have seen Raspberry Pi 3’s shut down when connecting more than 3 ALFA adapters. Consider this before buying tons of adapters.
* Some Linux distributions will try to manage the network adapters for you and interfere with nzyme. For example, on Ubuntu, you have to disable your WiFi adapters in the `unmanaged-devices` section of your `NetworkManager` configuration. There is plenty of documentation for this available and I will not duplicate it. **I also did not encounter this on any Raspbian based Raspberry Pi yet.** 

## Installing PostgreSQL and creating a database

```
sudo apt install postgresql
```

```
sudo -u postgres psql
```

```
create database nzyme;
create user nzyme with encrypted password 'YOUR_PASSWORD_HERE';
grant all privileges on database nzyme to nzyme;
```

Exit with `Ctrl+d`. Write down the database name, username and password. 
You will need it later in the nzyme configuration file.


```
$ sudo setcap cap_net_raw,cap_net_admin=eip /usr/lib/jvm/java-XXXXXX-openjdk-XXXXXX/jre/bin/java
$ sudo setcap cap_net_raw,cap_net_admin=eip /usr/bin/python2.7
```


```
$ sudo visudo

# Add this line BELOW the "%sudo   ALL=(ALL:ALL) ALL" line:
your_username   ALL=(ALL:ALL) NOPASSWD: /sbin/iwconfig
``` 