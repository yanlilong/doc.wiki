##  docker container networking modes
Docker’s networking subsystem is pluggable, using drivers. Several drivers exist by default, and provide core networking functionality:
1. bridge

Bridge is the default network driver. Containers on different bridge networks cannot communicate directly with each other.

2. host

Container shares shares the host’s networking namespace.

Use case:
一个Kafka server 运行在宿主机上，alfresco content service 运行在docker container 上，在acs里通过一个kafka producer 客户机向宿主机的kafka serve发送 message,并通过宿主机上的kafka consumer client 接收message.
一种方式是kafka server 的bootstrapservers 配置参数用docker 的宿主机 docker0 ip:172.17.0.1

Command: `ip addr show docker0`

`3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default`
 
    `link/ether 02:42:9b:8d:30:52 brd ff:ff:ff:ff:ff:ff`

    `inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0`

       `valid_lft forever preferred_lft forever`
另一种是配置 host,
Command: --network host


3. overlay

Overlay networks connect multiple Docker daemons together and enable swarm services to communicate with each other.
 
4. macvlan



assign MAC address to a container

5. none

disable all networking

6. Network plugins
use third-party network plugins with Docker, e.g. weave net