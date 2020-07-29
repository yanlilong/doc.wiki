##  docker container networking modes
Docker’s networking subsystem is pluggable, using drivers. Several drivers exist by default, and provide core networking functionality:
1. bridge

Bridge is the default network driver. Containers on different bridge networks cannot communicate directly with each other.

2. host

Container shares shares the host’s networking namespace

3. overlay

Overlay networks connect multiple Docker daemons together and enable swarm services to communicate with each other.
 
4. macvlan



assign MAC address to a container

5. none

disable all networking

6. Network plugins
use third-party network plugins with Docker, e.g. weave net