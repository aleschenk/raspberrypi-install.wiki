# Welcome to the raspberrypi-install wiki!

## Wifi
/etc/netplan/

```
network:
   version: 2
   wifis:
     wlan0:
       dhcp4: yes
       dhcp6: no
       access-points:
         "<your network ESSID>":
           password: "<your wifi password>"
```

`$ netplan try`

## Docker

### Uninstall old versions
```
sudo apt-get remove docker docker-engine docker.io containerd runc
```

### Install Docker
```
$ sudo apt-get update
$ sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
$ sudo apt-key fingerprint 0EBFCD88
$ sudo add-apt-repository \
   "deb [arch=arm64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
$ sudo apt-get update
$ sudo apt-get install docker-ce docker-ce-cli containerd.io
```

## Install Docker-Compose
```
sudo apt-get install libffi-dev libssl-dev
sudo apt-get install -y python python-pip
sudo apt-get remove python-configparser
sudo pip install docker-compose
```