## Method 1: Copy your host ssh key into the docker container

This assumes that you have a key on your host called `id_rsa` which corresponds to the AWS key you used to kick off the cluster.

### In the docker container:

```
$ mkdir ~/.ssh
```

### From the host:

Find the container id 

```
$ docker ps
```

Assume it's `9109e0e544b6`.  

Copy the keys from the host->container:

```
$ docker cp ~/.ssh/id_rsa 9109e0e544b6:/root/.ssh
$ docker cp ~/.ssh/id_rsa.pub 9109e0e544b6:/root/.ssh
```

NOTE: if you are using a different keyname than `id_rsa`/`ida_rsa.pub`, you will need to tell your ssh client to use that key with these steps:

```
$ eval "$(ssh-agent)"
$ ssh-add ~/.ssh/id_rsa_tleyden
```

### Verify SSH key

Find one of the hostnames from the AWS console and then ssh into it with the `centos` user:

```
$ ssh centos@ec2-54-237-94-9.compute-1.amazonaws.com 
``` 

(replacing ec2-54.. with actual hostname)


## Method 2: Generate a new key inside docker container and authorize key on all AWS instances

Lets say you have a key on your osx workstation called you_id_rsa_osx, and you’ve created a docker container and inside your docker container you’ve created a second key, called you_id_rsa_docker.  You started the cluster on your OSX workstation, and used the you_id_rsa_osx as the key in the aws cloudformation settings.  

but since you want to also be able to connect to your cluster from inside the docker container, you need to get the you_id_rsa_docker into all of the aws instances.  The way you can do that is:

* Save you_id_rsa_docker somewhere on your osx workstation
* Update the `putkey.yml` file to point to the you_id_rsa_docker file
* `ansible-playbook -l $KEYNAME putkey.yml`

