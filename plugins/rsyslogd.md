[/bootstrap-plugins/rsyslogd](/heeplr/rpi-cookstrap/blob/master/bootstrap-plugins/rsyslogd)


configure remote logging



## Variables
| Name | Description | Default Value |
|------|-------------|---------------|
| RPI_RSYSLOGD_TARGET | target syslog server | 127.0.0.1
| RPI_RSYSLOGD_PORT | target port | 55514
| RPI_RSYSLOGD_LOCAL | enable/disable local logfiles | false
| RPI_RSYSLOGD_PROTOCOL | network protocol | tcp
| RPI_RSYSLOGD_RESUME_RETRY_COUNT | amount of resume retries | 100
| RPI_RSYSLOGD_QUEUE_TYPE | message queue type | linkedList
| RPI_RSYSLOGD_QUEUE_SIZE | message queue size | 10000



## Distfiles
* /etc/rsyslog.conf
* /etc/rsyslog.d/*



## Examples
```RPI_BOOTSTRAP_PLUGINS+=("rsyslogd")``` to append the plugin or ```RPI_BOOTSTRAP_PLUGINS=( ...  "rsyslogd" ... )``` to place at some position in the current list.


No examples, yet.



[/bootstrap-plugins/rsyslogd](/heeplr/rpi-cookstrap/blob/master/bootstrap-plugins/rsyslogd) - *configure remote logging*

## Variables
| Name | Description | Default Value |
|------|-------------|---------------|
| RPI_RSYSLOGD_TARGET | target syslog server | 127.0.0.1
| RPI_RSYSLOGD_PORT | target port | 55514
| RPI_RSYSLOGD_LOCAL | enable/disable local logfiles | false
| RPI_RSYSLOGD_PROTOCOL | network protocol | tcp
| RPI_RSYSLOGD_RESUME_RETRY_COUNT | amount of resume retries | 100
| RPI_RSYSLOGD_QUEUE_TYPE | message queue type | linkedList
| RPI_RSYSLOGD_QUEUE_SIZE | message queue size | 10000



## Distfiles
* /etc/rsyslog.conf
* /etc/rsyslog.d/*



## Examples
```RPI_BOOTSTRAP_PLUGINS+=("rsyslogd")``` to append the plugin or ```RPI_BOOTSTRAP_PLUGINS=( ...  "rsyslogd" ... )``` to place at some position in the current list.


No examples, yet.



