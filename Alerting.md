There are three general groups of alerting capabilities in nzyme:

* Classic alerts that trigger when the observed configuration of wireless networks deviates from the expected state. For example, when an unexpected BSSID is advertising one of your networks or security/encryption settings changed.
* Threat landscape alerts that trigger when a known bad device (*BANDIT*) is unveiled by it's fingerprint. For example when someone turns on a [WiFi Pineapple](https://shop.hak5.org/products/wifi-pineapple) in your range.
* Alerts that trigger when nzyme detects an unexpected change in behaviour of your access points. For example when nzyme suddenly starts to record some frames with unexpectedly low signal strength (an attacker might be sitting in the parking lot) or when the beacon frequency exceeds a configured threshold ([evil twin attack](https://en.wikipedia.org/wiki/Evil_twin_(wireless_networks))).
* Alerts that trigger after an attacker fell for a deception trap. See: [[Deception/Traps]]

See also: [[Alerting Use-Cases]] and the pages listed in the sidebar.