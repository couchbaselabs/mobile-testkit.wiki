
## Install docker

First you will need to [install docker](https://docs.docker.com/mac/step_one/).

## Start a Docker container for the Ansible Controller

```shell
$ docker run -ti tleyden5iwx/sync-gateway-testcluster /bin/bash
```

## Upgrade ansible

```shell
$ docker exec -ti <container-id> bash
# pip uninstall ansible && pip install ansible
```

## Follow README steps

Start with the **Clone Repo** step

## Add ssh keys

See https://github.com/couchbaselabs/sync-gateway-testcluster/wiki/Docker-Container---SSH-Keys