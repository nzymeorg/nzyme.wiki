tbd

TODO describe terms like signal index and threshold etc.

## Tuning the detection parameters

Nzyme is shipping with field-tested default values that define how the signal anomaly detection operates, but RF environments can be so vastly different that they might lead to missing or overly active alerts. The following section describes the available tuning parameters and what they control:

* `signal_quality_table_size_minutes` (default: `5`)
  * How many most recent minutes to consider when calculatng expected signal strength. **Increase this value to smoothen over short fluctuations in signal strength**.
* `expected_signal_delta_modifier` (default: `3.0`)
  * The modifier to use for calculating the `lower` and `upper` bounds of the expected signal quality. Nzyme is constantly evaluating an exact expected signal quality per BSSID/SSID/channel combination and this factor defines how much it adds (`upper` bound) or subtracts (`lower` bound.) A higher modifier reduces the amount that is added or subtracted. **Reduce this value if you have a network that breaches the expected signal delta regularly during normal operation to add some cushion** but do not make it **too** large or you will miss possible alerts that no longer trigger because even rogue signals are in the expected bounds.
* `anomaly_alert_lookback_minutes` (default: `3`)
  * How many most recent minutes of signal index threshold violations to look at when deciding if to trigger a `SIGNAL_ANOMALY` alert or not. **Increase this value if you have short periods of a mostly out-of-bounds state during normal operations to add some cushion** but do not increase it too much or you will miss possible alerts that no longer trigger because even rogue signals.
* `anomaly_alert_trigger_ratio` (default: `0.8`)
  * Ratio of how many signals during the `anomaly_alert_lookback_minutes` time frame have to have violated the signal index threshold for a `SIGNAL_ANOMALY` alert to trigger. Example: If we look at the last `3` minutes and configured a ratio of `0.8`, then 80% of the last 3 minutes have to have violated the signal index threshold for a `SIGNAL_ANOMALY` alert to trigger. **Fine-tune this if you have a certain amount of out-of-bounds states during normal operations**.

These variables are part of the `tuning_parameters` section of your [nzyme configuration file](https://go.nzyme.org/example-config-file).