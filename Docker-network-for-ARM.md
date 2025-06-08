We have built the ARM development system using the Docker containerization. We have in total 3x containers. We can compose any eco-system based on it, that is a system comprising a container 1st and 2nd or 1st and 3rd or having all the 3x containers. Within the system the containers communicate over a dedicated network. The eco-system can run any OS, tested on Linux Ubuntu and CentOS and Windows, not MAC though. Each image runs `Ubuntu 22.04 LTS`. 

The SW stack for the `a55` and `imx` is built using Yocto so that the sizes of images containing it are rather large. I noted the sizes of the images below. 

- `armds` image contains `armds`. We connect it using `IRIS` to the container running `a55`. Its size is ~10GB
- `a55` image is fully fledged system with the `fvp-aem Cortex-A55` simulator + SW stack Yocto built. It is ~55GB
- `imx` includes SW stack Yocto built for NXP imx93 but no simulator in it. The only simulator available is AVH that has limitations. However we have validated the SW against AVH. It is size is ~81GB
 
## Eco-system with `armds` and `a55`

The containers talk to each other over a dedicated network `network1` so that you can do `ssh` or `vnc` to each other. For development we run `armds` debugger on the `armds` container and connect over `IRIS` to `FVP AEM Cortex-A55` on the container `a55`. The SW stack aka the BSP components for A55 is built using Yocto. The SW runs on the `FVP AEM Cortex-A55` simulator available free of charge from ARM.

```mermaid
---
title: HOST
---
graph TD;
    A[image:marekbykowski/ubuntu-vnc:22.04-armds]-->|creates|C{{container:armds}};
    B[image:marekbykowski/ubuntu-vnc:22.04-aem-a55]-->|creates|D{{container:a55}};
    C<-->|uses|E[network:network1]
    D<-->|uses|E
subgraph static
      A
      B
    end
    subgraph alive
      C
      D
      E
    end
```

## Create container eco system

### `bash` way

Please **forget of it** and move onto the `Docker compose` below. Left is for the archive purpose.

Create network `network1` and connect multiple containers to it
``` 
docker network create --driver=bridge network1
docker run --rm --name imx-yocto -p 7660:22 -p 7661:5900 -p 7662:6080 --network network1 --hostname imx-yocto --privileged -e XRES=1920x966x24  marekbykowski/ubuntu-vnc:22.04-imx-yocto-artifacts & 
docker run --rm --name armds -p 8660:22 -p 8661:5900 -p 8662:6080 --network network1 --hostname armds --privileged -e XRES=1920x966x24 marekbykowski/ubuntu-vnc:22.04-armds &
docker run --rm --name a55 -p 9660:22 -p 9661:5900 -p 9662:6080 --network network1 --hostname a55  --privileged -e XRES=1920x966x24 marekbykowski/ubuntu-vnc:22.04-aem-a55 &
```

### Docker compose

First check if you have `Docker compose`
```
$ docker compose version
Docker Compose version v2.35.1
```

#### `Compose-imx.yml` for `armds - a55 - imx-builds`

```
cat << 'EOF' > compose-imx.yml
services:
  imx-yocto:
    image: marekbykowski/ubuntu-vnc:22.04-imx-yocto-artifacts
    ports:
      - '7660:22'
      - '7661:5900'
      - '7662:6080'
    hostname: imx-yocto
    networks:
      - network1
    #stdin_open: true # docker run -i
    #tty: true        # docker run -t
  armds:
    image: marekbykowski/ubuntu-vnc:22.04-armds
    ports:
      - '8660:22'
      - '8661:5900'
      - '8662:6080'
    hostname: armds
    networks:
      - network1
    #stdin_open: true # docker run -i
    #tty: true        # docker run -t
  a55:
    image: marekbykowski/ubuntu-vnc:22.04-aem-a55
    ports:
      - '9660:22'
      - '9661:5900'
      - '9662:6080'
    hostname: a55
    networks:
      - network1
    #stdin_open: true # docker run -i
    #tty: true        # docker run -t

networks:
  network1:
    driver: bridge
EOF
```

#### `compose-a55.yml` for `armds - a55`
```
cat << 'EOF' > compose-a55.yml
services:                                                                       
  armds:                                                                        
    image: marekbykowski/ubuntu-vnc:22.04-armds                                 
    ports:                                                                      
      - '8660:22'                                                               
      - '8661:5900'                                                             
      - '8662:6080'                                                             
    hostname: armds                                                             
    networks:                                                                   
      - network1                                                                
    #stdin_open: true # docker run -i                                           
    #tty: true        # docker run -t                                           
  a55:                                                                          
    image: marekbykowski/ubuntu-vnc:22.04-aem-a55                               
    ports:                                                                      
      - '9660:22'                                                               
      - '9661:5900'                                                             
      - '9662:6080'                                                             
      - '7101:7101'                                                             
    hostname: a55                                                               
    networks:                                                                   
      - network1                                                                
    #stdin_open: true # docker run -i                                           
    #tty: true        # docker run -t                                           
                                                                                
networks:                                                                       
  network1:                                                                     
    driver: bridge    
```

Build it all up

```
docker compose -f ./compose.yml up 
```

Tear it all down. On a terminal scheduled compose you can simply `Ctrl+C`. Elsewhere
```
docker compose -f ./compose.yml down
```