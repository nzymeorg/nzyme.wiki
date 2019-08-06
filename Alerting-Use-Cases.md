This page is meant to give some inspiration and also to point out the obvious as well as some more specialized use-cases for alerting in nzyme.

## WiFi Integrity Monitoring

The classic use-case for nzyme is to monitor the integrity of your WiFi networks.  Integrity means that only devices you own and configure are serving all the devices and endpoints that connect to it. The moment an attacker lures your employees into an access point under her control, the flood gates for all kinds of attacks ranging from wiretapping to phishing are open.

After you define what your network looks like (access point BSSIDs, channels, beacon frequencies, fingerprints) nzyme alerts you whenever it observes a deviation from that state.

## Threat Landscape Monitoring

One of the first stages of an attack on your WiFi networks will most likely be the reconnaissance (recon) phase. In this phase, the attacker scans the 802.11 frequencies to gain an overview of access points, clients, device relationships and settings.

The [[KNOWN_BANDIT_FINGERPRINT|Alert Guidance: KNOWN_BANDIT_FINGERPRINT]] alert can detect several popular WiFi attack platforms and toolkits the moment they become active and are in range. This detection works even before they start interacting with your networks.

In short, nzyme lights up light a Christmas tree the moment someone turns on a WiFi Pineapple, deauther or wifiphisher.

## The Cuckoo's Egg

Imagine you have identified a rogue access point but it disappeared before you were able to track it down. The rogue access point could be someone setting up their own access point because the corporate WiFi is *too slow*, a penetration tester or a real attacker.

Just like Clifford Stoll in the book, you want to be alerted immediately when the rogue device comes back online. With nzyme, you could define the fingerprint of the previously observed rogue access point as a *known bandit* in your `nzyme.conf` file:

```
known_bandit_fingerprints: [
    {
      fingerprint: 7dbef27a673fea6454664f4fbe9685f3bc3cf1813eea89267bc99641e4d59517,
      bandit_names: [
        "Martha's friend with the rogue access point"
      ]
    }
]
```

From now on, when nzyme observes a frame from the previously observed rogue access point, you immediately receive a [[KNOWN_BANDIT_FINGERPRINT|Alert Guidance: KNOWN_BANDIT_FINGERPRINT]] alert and can act accordingly.