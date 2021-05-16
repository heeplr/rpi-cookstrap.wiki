
### [/bootstrap-plugins/ask](/heeplr/rpi-cookstrap/blob/master/bootstrap-plugins/ask) - *ask user interactively for input and store it in a variable*

## Config parameters
| Name | Description | Default Value |
|------|-------------|---------------|
| RPI_ASK_METHOD | method used to ask the user (read) | read
| RPI_ASK_QUESTION | prompt user for input | 
| RPI_ASK_VARIABLE | name of variable. will be uppercased and prefixed by RPI_ | 



## Distfiles
none



## Examples
```RPI_BOOTSTRAP_PLUGINS+=("ask")``` to append the plugin or ```RPI_BOOTSTRAP_PLUGINS=( ...  "ask" ... )``` to place at some position in the current list.


### ask user for RPI_ASK_WHAT and RPI_ASK_WHY

```
RPI_ASK_QUESTION=("What ?" "Why ?")
RPI_ASK_VARIABLE=("ASK_WHAT" "ASK_WHY")
```


## Tests
TODO



