
### [/bootstrap-plugins/append](/heeplr/rpi-cookstrap/blob/master/bootstrap-plugins/append) - *append string, file, stdin to file & avoid doubles*

## Config parameters
| Name | Description | Default Value |
|------|-------------|---------------|
| RPI_APPEND_FILE | the file to append to | 
| RPI_APPEND_STRING | string to append | 
| RPI_APPEND_APPENDIX | file which contents should be appended | 



## Distfiles
none



## Examples
```RPI_BOOTSTRAP_PLUGINS+=("append")``` to append the plugin or ```RPI_BOOTSTRAP_PLUGINS=( ...  "append" ... )``` to place at some position in the current list.


No examples, yet.
## Tests
* [append](/heeplr/rpi-cookstrap/blob/master/test/append.bats)



