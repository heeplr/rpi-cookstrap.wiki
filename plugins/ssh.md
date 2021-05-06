# [ssh](/heeplr/rpi-cookstrap/blob/master/bootstrap-plugins/ssh)
configure ssh

## Variables
| Name | Description | Default Value |
|------|-------------|---------------|
| RPI_SSH_KEY_TYPE | key type to generate | ed25519
| RPI_SSH_KEY_ROUNDS | KDF rounds for generated key | 100
| RPI_SSH_KEYGEN | generate a key for pi user | false
| RPI_SSH_AUTHORIZE | array of public keys to add to authorized_keys | 

## Distfiles
* /etc/ssh/sshd_config
* /home/pi/.ssh/authorized_keys
* /home/pi/.ssh/config
* /home/pi/.ssh/known_hosts

