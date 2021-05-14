
### [/bootstrap-plugins/run](/heeplr/rpi-cookstrap/blob/master/bootstrap-plugins/run) - *run commands on image after boot, login or manually*

## Config parameters
| Name | Description | Default Value |
|------|-------------|---------------|
| RPI_RUN_ONCE | command to run once (on setup) | 
| RPI_RUN | command to run regularly (on every boot/login/script call) | 
| RPI_RUN_MODE | decides how to run the command: login (from .bashrc when pi user logs in), boot (rc.local when pi boots), script (external script) | login



## Distfiles
none



## Examples
```RPI_BOOTSTRAP_PLUGINS+=("run")``` to append the plugin or ```RPI_BOOTSTRAP_PLUGINS=( ...  "run" ... )``` to place at some position in the current list.


### print a custom message once

```
RPI_RUN_ONCE=(
'echo "*********************************************************"'
'echo "Welcome to this install."'
'echo "It is $(date) and we are about to bake this pi."'
'echo "Please standby..."'
)
```


## Tests
* [run](/heeplr/rpi-cookstrap/blob/master/test/run.bats)



