The _System Overview_ page is showing the current _Status_ of nzyme. A green text means that the system is currently in that status, a grey text means that the system is currently not in that status.

Note that the system can have multiple active statuses at once.

The following section explains all possible statuses:

### RUNNING

The system is running and not currently in the process of shutting down.

### TRAINING

The system is in training state. During this state, it's internal models are gathering baseline data that help to find anomalies later. Some alerts are not active until the training phase is over.

The duration of the training phase is configured in your `nzyme.conf` at `general/alerting/training_period_seconds`.

### SHUTTING_DOWN

The system is in the process of shutting down.