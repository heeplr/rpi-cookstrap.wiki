[/bootstrap-plugins/ssh](/heeplr/rpi-cookstrap/blob/master/bootstrap-plugins/ssh)


configure ssh



## Variables
| Name | Description | Default Value |
|------|-------------|---------------|
| RPI_SSH_KEY_TYPE | key type to generate | ed25519
| RPI_SSH_KEY_ROUNDS | KDF rounds for generated key | 100
| RPI_SSH_KEYGEN | use local ssh-keygen to generate a key for the pi user | false
| RPI_SSH_KEYGEN_SERVER | (re)generate server keys on the pi | false
| RPI_SSH_AUTHORIZE | array of public keys to add to authorized_keys for the pi user | 



## Distfiles
* /etc/ssh/sshd_config
* /home/pi/.ssh/authorized_keys
* /home/pi/.ssh/config
* /home/pi/.ssh/known_hosts



## Examples
```RPI_BOOTSTRAP_PLUGINS+=("ssh")``` to append the plugin or ```RPI_BOOTSTRAP_PLUGINS=( ...  "ssh" ... )``` to place at some position in the current list.


No examples, yet.



[/bootstrap-plugins/ssh](/heeplr/rpi-cookstrap/blob/master/bootstrap-plugins/ssh) - *configure ssh*

## Variables
| Name | Description | Default Value |
|------|-------------|---------------|
| RPI_SSH_KEY_TYPE | key type to generate | ed25519
| RPI_SSH_KEY_ROUNDS | KDF rounds for generated key | 100
| RPI_SSH_KEYGEN | use local ssh-keygen to generate a key for the pi user | false
| RPI_SSH_KEYGEN_SERVER | (re)generate server keys on the pi | false
| RPI_SSH_AUTHORIZE | array of public keys to add to authorized_keys for the pi user | 



## Distfiles
* /etc/ssh/sshd_config
* /home/pi/.ssh/authorized_keys
* /home/pi/.ssh/config
* /home/pi/.ssh/known_hosts



## Examples
```RPI_BOOTSTRAP_PLUGINS+=("ssh")``` to append the plugin or ```RPI_BOOTSTRAP_PLUGINS=( ...  "ssh" ... )``` to place at some position in the current list.


No examples, yet.



