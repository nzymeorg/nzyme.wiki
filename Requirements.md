Everything you need is available from Amazon Prime and is not very expensive. There even is a good chance you have the parts around already.

## One or more WiFi adapters that support monitor mode on your operating system.

The most important component is one (or more) WiFi adapters that support monitor mode. Monitor mode is the special state of a WiFi adapter that makes it read and report all 802.11 frames and not only certain management frames or frames of a network it is connected to. You could also call this mode *sniffing mode*: The adapter just spits out everything it sees on the channel it is tuned to.

The problem is, that many adapter/driver/operating system combinations do not support monitor mode.

The internet is full of compatibility information but here are the adapters I run nzyme with on a Raspberry Pi 3 Model B:

* ALFA AWUS036NH - 2.4Ghz and 5Ghz (Amazon Prime, about $40)
* ALFA AWUS036NEH - 2.4Ghz (Amazon Prime, about $50)
* ALFA AWUS036ACH - 2.4Ghz and 5Ghz (Amazon Prime, about $50) (with the [aircrack-ng/rtl8812au](https://github.com/aircrack-ng/rtl8812au) driver)
* Panda PAU05 - 2.4Ghz (Amazon Prime, about $15)

If you have another one that supports monitor mode, you can use that one. Nzyme does by far not require any specific hardware.

## A small computer to run nzyme on.

I recommend to run nzyme on a Raspberry Pi 3 Model B. This is pretty much the reference architecture, because that is what I run it on. A Raspberry Pi 3 Model B running Nzyme with three WiFi adapters in monitor mode has about 25% CPU utilization in the busy frequencies of Downtown Houston, TX.

In the end, it shouldn’t really matter what you run it on, but the docs and guides will most likely refer to a Raspberry Pi with a Raspbian on it.

## Optional: A Graylog setup

Optionally, and for [[threat hunting|WiFi Threat Hunting]], you can connect a Graylog setup with ah GELF TCP input that is reachable by your nzyme sensors. GELF is a Graylog-specific and structured log format. Because nzyme sends GELF, you don't have to set up any kind of parsing rules in Graylog and still have all fields available as key:value pairs for powerful search and analysis.

Once a Graylog setup is connected, each collected WiFi frame will be available for search and analysis. Think of it like a long-term PCAP.

You can start a GELF input for nzyme using your Graylog Web Interface. Navigate to *System* -> *Inputs*, select *GELF TCP* in the dropdown menu and hit *Launch new input*. A modal dialog will open and ask you a few questions about, for example, which address to bind on and what port to use. The input will be immediately available for nzyme after pressing *Save*.

![How to start a Graylog input](https://github.com/lennartkoopmann/nzyme/blob/master/launch_input.png)