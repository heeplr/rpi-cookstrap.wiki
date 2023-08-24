
### [/bootstrap-plugins/sshfs](/heeplr/rpi-cookstrap/blob/master/bootstrap-plugins/sshfs) - *mount local filesystem on raspberry pi via ssh + fuse*

## Config parameters
| Name | Description | Default Value |
|------|-------------|---------------|
| RPI_SSHFS_URL | sftp url | 
| RPI_SSHFS_MOUNTPOINT | directory to mount fs | /mnt/net
| RPI_SSHFS_OPTS | mount options (comma separated) | user,noauto,defaults,uid=1000,gid=1000,_netdev,reconnect,compression=yes



## Distfiles
none



## Examples
```RPI_BOOTSTRAP_PLUGINS+=("sshfs")``` to append the plugin or ```RPI_BOOTSTRAP_PLUGINS=( ...  "sshfs" ... )``` to place at some position in the current list.


### mount remote filesystem using sshfs

```
RPI_SSHFS_URL=( "user@host:/home/user" )
RPI_SSHFS_MOUNTPOINT=( "/mnt/user_home" )
RPI_SSHFS_OPTS=( "user,noauto,defaults,uid=1000,gid=1000,_netdev,reconnect,compression" )
```


## Tests
TODO



