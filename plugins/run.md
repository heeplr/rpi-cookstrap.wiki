[/bootstrap-plugins/run](/heeplr/rpi-cookstrap/blob/master/bootstrap-plugins/run)


run commands on image after boot/login



## Variables
| Name | Description | Default Value |
|------|-------------|---------------|
| RPI_RUN_ONCE | command to run once (on setup) | 
| RPI_RUN_ON_BOOT | if true, run command on boot from rc.local otherwise run on login from .bashrc | false



## Distfiles
none



## Examples
```RPI_BOOTSTRAP_PLUGINS+=("run")``` to append the plugin or ```RPI_BOOTSTRAP_PLUGINS=( ...  "run" ... )``` to place at some position in the current list.


No examples, yet.



[/bootstrap-plugins/run](/heeplr/rpi-cookstrap/blob/master/bootstrap-plugins/run) - *run commands on image after boot/login*

## Variables
| Name | Description | Default Value |
|------|-------------|---------------|
| RPI_RUN_ONCE | command to run once (on setup) | 
| RPI_RUN_ON_BOOT | if true, run command on boot from rc.local otherwise run on login from .bashrc | false



## Distfiles
none



## Examples
```RPI_BOOTSTRAP_PLUGINS+=("run")``` to append the plugin or ```RPI_BOOTSTRAP_PLUGINS=( ...  "run" ... )``` to place at some position in the current list.


No examples, yet.



