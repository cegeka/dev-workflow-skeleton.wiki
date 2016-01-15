### Links are deprecated
[Container linking](https://docs.docker.com/engine/userguide/networking/default_network/dockerlinks/) used to be the way to make interactions between different containers possible. When containers are linked several environment variables are created exposing information such as the IP address and exposed ports of the linked container. Besides these environment variables an entry in the hosts file is also added to map the name of the linked container to an IP address. This information can then be used to connect to linked containers. Container linking is now deprecated and the way to go nowadays is to create networks and run containers that need to communicate in the same network.

### Networks
Two different types of networks are supported: overlay and bridge networks.[Overlay networks](https://docs.docker.com/engine/userguide/networking/get-started-overlay/) make it possible to create networks over several docker hosts. [Bridge networks](https://docs.docker.com/engine/userguide/networking/dockernetworks/) can be used to create networks within one host.

On user defined networks each container will have a mapping in its hosts file for each container on that network. This way it is possible to communicate with another container on the same network using its name. Ports which are exposed in the Dockerfile are also accessible by other containers on the same network without having to publish them on the host. If a port needs to be accessible externally it is still required to publish it on the host. Container linking is not supported on user defined networks.

### Default bridge network
The default bridge network is kind of a special network. It is the only network that still supports container linking. But all the features of user defined networks are not applicable to the default bridge network.

### Example
[![Docker Bridge Network](https://docs.google.com/drawings/d/1LeBiKr7bSNCefLrKVpJFvSGDYNqeH3gmdRXBxgIJK00/pub?w=960&h=720)](https://camo.githubusercontent.com/77cad91ff591c06260ca032167b77d55ed5192eb/68747470733a2f2f646f63732e676f6f676c652e636f6d2f64726177696e67732f642f314c6542694b723762534e4365664c724b56704a4676534744594e71654833676d645258427867494a4b30302f7075623f773d39363026683d373230)

The network above can be created with the following [commands](https://docs.docker.com/engine/userguide/networking/work-with-networks/):
``` bash
(1) docker network create -d bridge dws-prd
(2) docker run -d --net dws-prd --name database dws/db
(3) docker run -d --net dws-prd --name backend 
    --env db.host=database:5432 dws/back-end
(4) docker run -d --net dws-prd --name frontend -p 80:80 
    --env dws_api_proxy=backend:8080 dws/front-end
```
