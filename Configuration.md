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