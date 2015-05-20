## Updating docker

Docker containers run on a separate machine to `ci.ksp-ckan.org`, and can be updated like so:

```
yourhost:~$ ssh root@jenkins-slave-1.ksp-ckan.org
jenkins-slave-1~# docker.io run -i -t jenkins-1 /bin/bash
(somehash)~# apt-get install ...; # Or whatever changes you wish to make.
(somehash)~# exit
jenkins-slave-1~# docker.io commit (somehash) jenkins-1
```

Obviously you'll need access to `jenkins-slave-1` to do this. Contact nlight or pjf for permissions.

## Restarting docker slaves

You'll need jenkins admin access (login will auth you via github), and can restart the docker processes at http://ci.ksp-ckan.org:8080/docker-plugin/server/Docker%20Slave%201/ .

## Giving people admin access

http://ci.ksp-ckan.org:8080/configureSecurity/ and add their username to the list.