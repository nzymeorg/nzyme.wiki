The [[Installation]] section of this documentation covers the installation procedure. This section covers specific topics in more detail. Please use the sidebar to pick a topic you would like to learn more about in more detail.

Some configuration variables are documented in the example configuration file and do not need any further documentation. This page covers some variables in more detail.

### `general.admin_password_hash`

Until nzyme implements a more sophisticated authentication model (multi-user accounts, SSO and other related features), there is only one account (*admin*) and a hard-coded password. Of course, we don't want to store the hardcoded password in plaintext somewhere, so we store the [SHA256](https://en.wikipedia.org/wiki/SHA-2) hash representation of it.

You can use any tool to create the SHA256 hash of your password. There are online tools that do it if you feel like pasting your password into them, but there is also an easy way to generate it on Linux. For example, if you want to use `secret` as your password (please don't), you could generate it like this:

```
$ echo -n secret | sha256sum
```

The `-n` flag is crucial because it instructs `echo` to not add a new line or line break at the end of the string. If you left it out, the line break would become a part of the SHA256 sum, and your passwords would never match.

See also: [[Authentication]]

### `general.database_path`

The connection string that describes how nzyme connects to the PostgreSQL database. A typical example looks like this:

```
database_path: "postgresql://localhost:5432/nzyme?user=nzyme&password=YOUR_PASSWORD"
```

In this case, nzyme is instructed to connect to a PostgreSQL server running on `localhost` at port 5432. The value `nzyme` behind the first `/` is the database name. The connection uses the URL parameters `user` and  `password` for authentication.

The [[Installation]] page describes how to set up PostgreSQL for nzyme.

Do you have other connection requirements? Open an issue, and we can potentially extend this documentation.


### `general.fetch_ouis`

If enabled, nzyme downloads and regularly updates a [list of OUIs from the IEEE web servers](http://standards-oui.ieee.org/oui/oui.txt). This list is parsed, cleaned up and then kept in memory for vendor lookups.

The OUI list allows nzyme to tell you what vendor a MAC address or BSSID belongs to.

With this flag set to `false`, nzyme does not download the list, and all vendor information is always set to `unknown`.

Note that the initial download can take a while because the list is extensive. Nzyme does not start full operation until the list download finished or a timeout is reached.

OUI stands for *organizationally unique identifier* and describes the first part of a MAC address. For example, in the MAC address `E0:33:8E:36:AC:FA`, the OUI is `E0:33:8E` and stands for Apple, Inc.

### `general.python.*`

The deception functionality of nzyme uses Python, specifically the [scapy](https://scapy.net/) library for two reasons:

* Scapy has a very stable and reliable API that works with all tested adapters.
* In the future, nzyme will allow to easily modify the way frames are crafted, and more people are familiar with Python than with Java.
  * It makes sense to change the way frames are crafted to circumvent future fingerprinting efforts of attackers or to adapt to specific hardware requirements.

Nzyme ships with Python scripts compiled into its own `.jar` file. During runtime and before execution, the scripts are copied out of the `.jar` file and into the directory you specify in the `general.python.script_directory` directory using the `general.python.script_prefix` to avoid file name collisions. After this copy operation, the script is executed using the Python binary specified in `general.python.path`.

### `general.versionchecks`

If set to `true`, nzyme regularly checks if there is a more current stable release available and alerts you if this is the case. Currently, a positive check writes a log message to the nzyme log file, but in the future, new releases can also raise an alert visible in the web interface.

Nzyme performs the check by requesting the version of the latest stable release from `http://versionchecks.nzyme.org/`.

### `interfaces.rest_listen_uri`

This is the address that the REST API and web interface listens on. For example, if you set it to `http://172.16.0.100:22900/` it will attempt to bind on your local interface at `172.16.0.100` on port 22900 and serve HTTP requests. A local interface with the specified address must exist and you can't use a hostname.

If you are running behind a load balancer or NAT, bind to the local address that the requests will eventually translate to and configure the `interfaces.http_external_uri` properly.

### `interfaces.http_external_uri`

This is the address that the browser will use to connect to the nzyme REST APIs.

If you are accessing the nzyme web interface directly on the address that the web interface has bound to (`interfaces.rest_listen_uri`), you should set this to the same address as `interfaces.rest_listen_uri`.

In case of a load balancer or NAT, set this variable to the address that your browser can reach. For example, if you are running nzyme on `172.16.0.100` but your workstation can only reach it via NAT at `93.184.216.34`, then this variable should be set to `http://93.184.216.34:22900`.

Note that you can also use a hostname here. You could set it to `https://nzyme.example.org/`.

### `interfaces.use_tls`

See [[HTTPs]]. (Same for `interfaces.tls_certificate_path` and `interfaces.tls_key_path`)

### `graylog_uplinks`

List of [Graylog](https://www.graylog.org/) GELF TCP input address and port tuples. Nzyme sends every received frame and raised alert to the defined Graylog instances.

```
graylog_uplinks: [
  "graylog.example.org:13999"
  "another-graylog-cluster.example.org:13999"
]
```

See [[WiFi Threat Hunting]].

### `802_11_monitors`

This section describes what WiFi adapters you want to configure to listen for WiFi frames, which channels to use and how to hop between channels.

Here is an example that configures nzyme to use two WiFi adapters:

```
802_11_monitors: [
  {
    device: wlx00c0ca971201
    channels: [1,6,11]
    channel_hop_command: "sudo /sbin/iwconfig {interface} channel {channel}"
    channel_hop_interval: 1
  }
  {
    device: wlx00c0ca546d6c
    channels: [2,3,4,5,7,8,9,10]
    channel_hop_command: "sudo /sbin/iwconfig {interface} channel {channel}"
    channel_hop_interval: 1
  }
]
```

In this case, we have the first adapter (interface name `wlx00c0ca971201` from `ifconfig`) hop through channels 1, 6 and 11, switching to a new channel every second. The second adapter (`wlx00c0ca546d6c`) is switching through the remaining 2.4 GHz channels. The reason we are splitting the channels up like this is that in North America, channels 1, 6 and 11 are not overlapping and preferred by many devices. We catch the most frames this way. See also [List of WLAN Channels on Wikipedia](https://en.wikipedia.org/wiki/List_of_WLAN_channels).

All adapters should support all 2.4 GHz channels. In practice, you  most likely also want to monitor the 5 GHz spectrum (See [[Requirements]] to find a list of tested adapters and the spectrum they support) and you can find the support channel numbers like this:

```
$ iwlist wlan0 channel
wlx00c0ca546d6c 32 channels in total; available frequencies :
                Channel 01 : 2.412 GHz
                Channel 02 : 2.417 GHz
                Channel 03 : 2.422 GHz
                Channel 04 : 2.427 GHz
                Channel 05 : 2.432 GHz
                Channel 06 : 2.437 GHz
                Channel 07 : 2.442 GHz
                Channel 08 : 2.447 GHz
                Channel 09 : 2.452 GHz
                Channel 10 : 2.457 GHz
                Channel 11 : 2.462 GHz
                Channel 12 : 2.467 GHz
                Channel 13 : 2.472 GHz
                Channel 14 : 2.484 GHz
                Channel 36 : 5.18 GHz
                Channel 38 : 5.19 GHz
                Channel 40 : 5.2 GHz
                Channel 44 : 5.22 GHz
                Channel 46 : 5.23 GHz
                Channel 48 : 5.24 GHz
                Channel 52 : 5.26 GHz
                Channel 54 : 5.27 GHz
                Channel 56 : 5.28 GHz
                Channel 60 : 5.3 GHz
                Channel 62 : 5.31 GHz
                Channel 64 : 5.32 GHz
                Channel 100 : 5.5 GHz
                Channel 102 : 5.51 GHz
                Channel 104 : 5.52 GHz
                Channel 108 : 5.54 GHz
                Channel 110 : 5.55 GHz
                Channel 112 : 5.56 GHz
                Current Frequency:2.432 GHz (Channel 5)
```

You can mix supported channels from a different spectrum in a channel list as you wish:

```
channels: [1,2,3,54,56,102,104,112]
```

Make sure that the user that runs nzyme is allowed to execute the `channel_hop_command` with `sudo` and without entering a password. See [[System Permissions]]. (This works on Raspbian based systems out of the box because `sudo` never requires a password for any command. Consider hardening the system.)

Choosing the right channels and hop intervals is a bit of an art and depends on your environment. If you have one interface that hops over many channels, it only spends a little bit of time on each channel. If you leave out channels, you might miss important frames. By splitting up the channels across several interfaces, you can get smart with how much time nzyme spends on which channels. For example, if you don't run your networks on 5 GHz at all, you could have one interface hop across all 5 GHz channels and raise an alert if your network should ever appear (`UNEXPECTED_CHANNEL`). You won't need the high fidelity frame recording that multiple adapters would provide and can save money. Another adapter could monitor the legitimate 2.4 GHz frequencies and apply the rest of the nzyme alerting capabilities.

Think about your environment, the threat model, and set up the `802_11_monitors` accordingly.

### `802_11_networks`

A list of all your 802.11/WiFi networks. This means all the networks under your control that you want to monitor. Think of this as the state of your WiFi setup that you consider normal or not under attack.

It is recommended to leave this list empty during your first steps with nzyme. Once you feel like nzyme is running stable, add your networks using information that nzyme should have already collected.

Here is an example network:

```
{
  ssid: mywifinetwork
  channels: [1,2,3,4,5,6,7,8,9,10,11,12,13]
  security: [WPA2-PSK-CCMP]
  beacon_rate: 40
  bssids: [
    {
      address: "f0:9f:c2:dd:18:f6",
      fingerprints: [ 8ba95bfb6207749c01479235017a76b15ad63c387fd0bcc74593388f81326ca0 ]
    }
    {
      address: "f0:9f:c2:dd:cc:27 ",
      fingerprints: [ 8ba95bfb6207749c01479235017a76b15ad63c387fd0bcc74593388f81326ca0 ]
    }
  ]
}
```

Let's go over the elements of this network:

* `ssid`: The network name.
* `channels`: List of channels that your network operates on. Nzyme will raise an alert if it records any frames advertising your network on any other channel. If you are unsure what channels your network operates on, look at the networks list in the nzyme web interface. Note that some access points will dynamically switch channels based on RF congestion so be prepared for more channels to pop up over time.
* `security`: List of strings describing the available security mechanisms that the network supports and allows. Simply copy it from the nzyme web interface networks list. For example, `WPA2-PSK-CCMP` means that the network supports WPA2 with a pre-shared key and CCM mode protocol. There are many combinations and nzyme builds this string for you, ready to copy and paste it. Nzyme will raise an alert if it records any frames advertising your network with a different security configuration.
* `beacon_rate`: A number representing what frequency your access points are sending `beacon` frames in. A `beacon` frame is the kind of frame that access points to announce that they are serving a network. The list of networks in range is built using received `beacon` frames. An attacker trying to lure victims into her [evil-twin](https://en.wikipedia.org/wiki/Evil_twin_(wireless_networks)) access point could send `beacon` frames, but can't stop your access points from sending their legitimate `beacon` frames. This will lead to and increase in the `beacon_rate` and an alarm is raised by nzyme. Note that the chance of success highly depends on how close you can get the `beacon_rate` to the effective beacon frequency. Unfortunately, the beacon frequency can fluctuate and the more it fluctuates, the harder it is to find a good `beacon_rate` setting. The parameter is mandatory but you can always disable the alert completely if you are receiving false positives. A chart of the beacon frequency of the last 24 hours can be found on the network detail page in the nzyme web interface. Use it to find a good value.
* `bssids`: A list of access points serving your network. Each BSSID definition has two configuration options: The mac address and a list of fingerprints that nzyme calculated for it. Copy the fingerprints from the nzyme web interface. Learn more about what [[Fingerprints|Fingerprinting]] are and how they are calculated here. Nzyme will raise an alarm when one of your access points shows up with an unexpected fingerprint, very likely a spoofing attack.

You see that you will possibly copy a lot of information here. Make sure to verify everything you copy with the actual settings of your access points. You don't want to define a compromised state of the network in case you are currently under attack already. 