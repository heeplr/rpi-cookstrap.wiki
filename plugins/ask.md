
### [/bootstrap-plugins/ask](/heeplr/rpi-cookstrap/blob/master/bootstrap-plugins/ask) - *ask for input*

## Config parameters
| Name | Description | Default Value |
|------|-------------|---------------|
| RPI_ASK_ON | when to ask question: "bootstrap" or "boot" | bootstrap
| RPI_ASK_QUESTIONn | question number n (starting from 0) | 
| RPI_ASK_VARIABLEn | name of variable to store answer for question n | 
| RPI_ASK_ARGUMENTSn | method specific arguments to pass to method (s. manual of specific method) | 



## Distfiles
none



## Examples
```RPI_BOOTSTRAP_PLUGINS+=("ask")``` to append the plugin or ```RPI_BOOTSTRAP_PLUGINS=( ...  "ask" ... )``` to place at some position in the current list.


### ask user for current mood and store answer in RPI_MOOD variable

```
RPI_ASK_QUESTION0="How are you?"
RPI_ASK_VARIABLE0="RPI_MOOD"
```


### ask user for mood but use GUI zenity instead of CLI read

```
RPI_ASK_QUESTION0="How are you?"
RPI_ASK_VARIABLE0="RPI_MOOD"
RPI_ASK_METHOD="zenity"
```


### ask user for mood and pass custom parameters to zenity

```
RPI_ASK_QUESTION0="How are you?"
RPI_ASK_VARIABLE0="RPI_MOOD"
RPI_ASK_ARGUMENTS0="--entry,--entry-text=totally\ fine,--title=the\ big\ questions..."
```


## Tests
TODO



