## Things to keep in mind

A few general things to know before you get started:

* Success will highly depend on how well supported your WiFi adapters and drivers are. You have to be able to configure the adapters into [monitor mode](https://en.wikipedia.org/wiki/Monitor_mode) and for the nzyme deception techniques they also have to support [packet injection](https://en.wikipedia.org/wiki/Packet_injection). The onboard WiFi chips of recent Raspberry Pi models can be put into monitor mode with the alternative [nexmon](https://github.com/seemoo-lab/nexmon) driver. The problem is, that the onboard antenna is not very good. Use the [[recommended adapters|Requirements]] for best results. You can get them from Amazon Prime and have them ready in one or two days.
* At least on OSX, your adapter will not switch channels when already connected to a network. Make sure to disconnect from networks before using nzyme with the on-board WiFi adapter. On other systems, switching to monitor mode should disconnect the adapter from a possibly connected network.
* Nzyme works well with both the OpenJDK or the Oracle JDK and requires at least Java 8. The OpenJDK comes directly out of the Raspbian package repositories so you should use it.
* Wifi adapters can draw quite some current and I have seen Raspberry Pis shut down when connecting more than 3 ALFA adapters. Consider this before buying tons of adapters.
* Some Linux distributions will try to manage the network adapters for you and interfere with nzyme. For example, on Ubuntu, you have to disable your WiFi adapters in the `unmanaged-devices` section of your `NetworkManager` configuration. There is plenty of documentation for this available and I will not duplicate it. **I also did not encounter this on any Raspbian based Raspberry Pi yet.** 
* This guide assumes that you have hardened your Raspberry Pi and went through the standard configuration like time zone, locales, etc.dd$y

***

## Installation and configuration on a Raspberry Pi

This guide assumes that you are starting with a fresh image of [Raspbian Buster Lite](https://www.raspberrypi.org/downloads/raspbian/) as operating system. We are using three USB WiFi adapters in this guide but you can also just start with one and skip the multi-monitor probe and trap parts of this guide. 

#### Install pre-requisites

Install Java and verify it is available. Note that the exact revision and build does not matter.

```
$ sudo apt update && sudo apt install openjdk-8-jre-headless
$ java -version
openjdk version "1.8.0_212"
OpenJDK Runtime Environment (build 1.8.0_212-8u212-b01-1+rpi1-b01)
OpenJDK Client VM (build 25.212-b01, mixed mode)
```

Also install `libpcap`. We will use this library to interface with your WiFi adapters.

```
$ sudo apt install libpcap0.8
```

We need Python for the package injection used during deception trap execution. It should be pre-installed but please double check like this:

```
$ python --version
Python 2.7.16
```

### Installing PostgreSQL and creating a database

We'll use PostgreSQL to store some state and statistical information.

Start by installing PostgreSQL:

```
$ sudo apt install postgresql
```

Confirm it is installed and available:

```
$ psql --version
psql (PostgreSQL) 11.5 (Raspbian 11.5-1+deb10u1)
```

After PostgreSQL is installed, we have to create a database and a user for nzyme:

```
$ sudo -u postgres psql
postgres=# create database nzyme;
postgres=# create user nzyme with encrypted password 'YOUR_PASSWORD_HERE';
postgres=# grant all privileges on database nzyme to nzyme;
```

Exit the `psql` shell with `Ctrl+d`. Write down the database name, username and password. You will need it later in the nzyme configuration file.

To make the configuration of nzyme easier, it is recommended to configure [[Predictable Interfaces|Predictable-Interfaces]] at this point. Return to this installation guide after you confirmed that predictable interface names are working.

That's it! All pre-requisites are installed and we can get started with the actual installation of nzyme.

#### Download and configure

Download the most recent Debian package (`.DEB`) from the [Releases](https://github.com/lennartkoopmann/nzyme/releases) page.

Install the package:

```
$ sudo dpkg -i [nzyme deb file]
```

Copy the automatically installed config file:

```
$ sudo cp /etc/nzyme/nzyme.conf.example /etc/nzyme/nzyme.conf
```

The parameters in the configuration file *should* be self-explanatory for initial start up of nzyme. Please open an issue for anything that is too confusing or unclear. After you finished the installation, head over to the [[Configuration|Configuration]] page for fine-tuning and setting up of alerts, etc. 

Now enable the `nzyme` service to make it start on boot of the Raspberry Pi:

```
$ sudo systemctl enable nzyme
```

Because we are not rebooting, we have to start the service manually once:

```
$ sudo systemctl start nzyme
$ sudo systemctl status nzyme
```

If the status shows something like `(code=exited, status=1/FAILURE)`, check the log file for error messages:

$ tail -f /var/log/nzyme/nzyme.log

If it shows `active (running)`, you should be able to reach the web interface at the address that you configured 

Log rotation is enabled by default. You can change logging and log rotation settings in `/etc/nzyme/log4j2-debian.xml`. 

That's it! Now explore the rest of this documentation to learn what to do with a working nzyme setup. Congratulations!

[[images/web_interface_login.png]]

---------------------------------

```
$ sudo setcap cap_net_raw,cap_net_admin=eip /usr/lib/jvm/java-XXXXXX-openjdk-XXXXXX/jre/bin/java
$ sudo setcap cap_net_raw,cap_net_admin=eip /usr/bin/python2.7
```

```
$ sudo visudo

# Add this line BELOW the "%sudo   ALL=(ALL:ALL) ALL" line:
your_username   ALL=(ALL:ALL) NOPASSWD: /sbin/iwconfig
``` 
