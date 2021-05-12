
### [/bootstrap-plugins/run](/heeplr/rpi-cookstrap/blob/master/bootstrap-plugins/run) - *run commands on image after boot/login*

## Config parameters
| Name | Description | Default Value |
|------|-------------|---------------|
| RPI_RUN_ONCE | command to run once (on setup) | 
| RPI_RUN | command to run on every boot/login | 
| RPI_RUN_ON_BOOT | if true, run command on boot from rc.local otherwise run on login from .bashrc | false



## Distfiles
none



## Examples
```RPI_BOOTSTRAP_PLUGINS+=("run")``` to append the plugin or ```RPI_BOOTSTRAP_PLUGINS=( ...  "run" ... )``` to place at some position in the current list.


### run a command once (via rc.local on boot if RPI_RUN_ON_BOOT=="true", via .bashrc on first login otherwise)

```
RPI_RUN_ONCE=(
'echo "*********************************************************"'
'echo "Welcome to this install."'
'echo "It is $(date) and we are about to bake this pi."'
'echo "Please standby..."'
)
```





