Docker commands
1. docker exec:
into a docker container and review all files of this container

`$ sudo docker exec --help`

`$ sudo docker ps`

`$ sudo docker ps -a` Show all containers info, include not running container (default shows just running)

grep search
`$ docker logs containername 2>&1 | grep "15/Dec/2020"`

`$ sudo docker exec -it e9df95f4b1e3 /bin/bash`

`[root@e9df95f4b1e3 tomcat]# ls
alf_data      alfresco-mmt  bin           conf             include  LICENSE  native-jni-lib  README.md      RUNNING.txt  temp     work
alfresco.log  amps          BUILDING.txt  CONTRIBUTING.md  lib      logs     NOTICE          RELEASE-NOTES  shared       webapps`

2. remove docker volume:

stop docker container and remove docker volume

`docker volume rm --force docrobot-db-volume`

find file in container:

`Run the image as docker run -it yourimage /bin/bash`
`Now you are in interactive mode.`
`Then use find / -name filename`

3. restart docker container

`docker restart prod_libreoffice_1`

4.`ip addr show docker0`

get host maschine ip adresse of docker

4: `docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether 02:42:91:72:0b:d4 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
    inet6 fe80::42:91ff:fe72:bd4/64 scope link 
       valid_lft forever preferred_lft forever`

grep "text"  alfresco.log.2020-08-25

5. `docker-compose down --rmi all`

6.service context config in docker-compose:
context

Either a path to a directory containing a Dockerfile, or a url to a git repository.

When the value supplied is a relative path, it is interpreted as relative to the location of the Compose file. This directory is also the build context that is sent to the Docker daemon.

Compose builds and tags it with a generated name, and uses that image thereafter.

build:
  context: ./dir

dockerfile

Alternate Dockerfile.

Compose uses an alternate file to build with. A build path must also be specified.

build:
  context: .
  dockerfile: Dockerfile-alternate


### 7.Docker UI
docker run -d -p 9000:9000 --restart always -v /var/run/docker.sock:/var/run/docker.sock -v /opt/portainer:/data portainer/portainer
