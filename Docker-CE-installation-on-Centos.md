### Docker-CE installation
```
]#yum install -y yum-utils device-mapper-persistent-data lvm2
]#yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
]#yum update -y
]#yum install docker-ce -y
]#systemctl enable docker && systemctl start docker && systemctl status docker

None docker user won't be able to execute any docker commands since /var/run/docker.sock permission for that user is not there
]#usermod -aG docker <user>
*logout and login
```