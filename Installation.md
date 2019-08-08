## Things to keep in mind

A few general things to know before you get started:

* Success will highly depend on how well supported your WiFi adapters and drivers are. Use the [[recommended adapters|Requirements]] for best results. You can get them from Amazon Prime and have them ready in one or two days.
* At least on OSX, your adapter will not switch channels when already connected to a network. Make sure to disconnect from networks before using nzyme with the on-board WiFi adapter. On other systems, switching to monitor mode should disconnect the adapter from a possibly connected network.
* Nzyme works well with both the OpenJDK or the Oracle JDK and requires Java 8. 
* Wifi adapters can draw quite some current and I have seen Raspberry Pi 3’s shut down when connecting more than 3 ALFA adapters. Consider this before buying tons of adapters.
* * Some Linux distributions will try to manage the network adapters for you and interfere with nzyme. For example, on Ubuntu, you have to disable `NetworkManager`. There is plenty of documentation for this available and I will not duplicate it. **I also did not encounter this on any Raspbian based Raspberry Pi yet.** The `airmon-ng` project has a built in way to find and kill processes that might interfere:

```
~# airmon-ng check
Found 5 processes that could cause trouble.
If airodump-ng, aireplay-ng or airtun-ng stops working after
a short period of time, you may want to kill (some of) them!

  PID Name
  718 NetworkManager
  870 dhclient
 1104 avahi-daemon
 1105 avahi-daemon
 1115 wpa_supplicant
```

If you are running or developing nzyme on a Ubuntu machine, you can exclude your WiFi adapters from management by `NetworkManager` by configuring this in `/etc/NetworkManager/NetworkManager.conf`:

```
[keyfile]
unmanaged-devices=mac:00:c0:ca:97:12:0e;mac:00:c0:ca:97:12:16;mac:00:c0:ca:97:12:01
```

Remember to restart `NetworkManager` after the change:

```
sudo service network-manager restart
```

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
