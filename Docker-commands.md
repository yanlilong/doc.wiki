Docker commands
1. docker exec:
into a docker container and review all files of this container

`$ sudo docker exec --help`

`$ sudo docker ps`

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
