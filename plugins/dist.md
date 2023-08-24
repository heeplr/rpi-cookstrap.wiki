
### [/bootstrap-plugins/dist](/heeplr/rpi-cookstrap/blob/master/bootstrap-plugins/dist) - *transfer files from dist directory to disk image*

## Config parameters
| Name | Description | Default Value |
|------|-------------|---------------|
| RPI_DIST_COPY | array of files to copy to disk image | 
| RPI_DIST_COPY_BOOT | array of files to copy when the pi is booting | 
| RPI_DIST_APPEND | array of files to append to files on disk image | 



## Distfiles
none



## Examples
```RPI_BOOTSTRAP_PLUGINS+=("dist")``` to append the plugin or ```RPI_BOOTSTRAP_PLUGINS=( ...  "dist" ... )``` to place at some position in the current list.


### copy "etc/timezone" from ./bootstrap-dist or ~/.bootstrap-dist to image

```
RPI_DIST_COPY="/etc/timezone"
```


### copy directories "etc", "home" and "usr" from ./bootstrap-dist or ~/.bootstrap-dist to image

```
RPI_DIST_COPY=( "/etc", "/home", "/usr" )
```


## Tests
TODO



