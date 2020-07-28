##  docker container networking modes
Docker’s networking subsystem is pluggable, using drivers. Several drivers exist by default, and provide core networking functionality:
1. bridge
containers on different bridge networks cannot communicate directly with each other.
2. host
3. overlay
4. macvlan
5. none
6. Network plugins