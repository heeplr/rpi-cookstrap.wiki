
### [/bootstrap-plugins/run](/heeplr/rpi-cookstrap/blob/master/bootstrap-plugins/run) - *run commands on image after boot, login or manually*

## Config parameters
| Name | Description | Default Value |
|------|-------------|---------------|
| RPI_RUN | command or path to script to run | 
| RPI_RUN_PHASE | boot (run on boot), login (run on login), bake (run on host during image generation) | login
| RPI_RUN_ONCE | only run once if set | 



## Distfiles
none



## Examples
```RPI_BOOTSTRAP_PLUGINS+=("run")``` to append the plugin or ```RPI_BOOTSTRAP_PLUGINS=( ...  "run" ... )``` to place at some position in the current list.


### print a custom message once

```
RPI_RUN_ONCE=true
RPI_RUN=(
'echo "*********************************************************"'
'echo "Welcome to this install."'
'echo "It is $(date) and we are about to bake this pi."'
'echo "Please standby..."'
)
```


## Tests
* [run](/heeplr/rpi-cookstrap/blob/master/test/run.bats)



