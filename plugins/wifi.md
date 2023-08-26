
### [/bootstrap-plugins/wifi](/heeplr/rpi-cookstrap/blob/master/bootstrap-plugins/wifi) - *configure wifi*

## Config parameters
| Name | Description | Default Value |
|------|-------------|---------------|
| RPI_WIFI_SSID | SSID of network | 
| RPI_WIFI_PSK | network password | 
| RPI_WIFI_COUNTRY | wifi country standard. optional. | DE
| RPI_WIFI_POWERSAVE | turn wifi powersave on/off on boot | false



## Distfiles
* /etc/wpa_supplicant/wpa_supplicant.conf



## Examples
```RPI_BOOTSTRAP_PLUGINS+=("wifi")``` to append the plugin or ```RPI_BOOTSTRAP_PLUGINS=( ...  "wifi" ... )``` to place at some position in the current list.


### configure wifi

```
RPI_WIFI_SSID="name-of-the-network"
RPI_WIFI_PSK="very_secret_password"
```


## Tests
TODO



