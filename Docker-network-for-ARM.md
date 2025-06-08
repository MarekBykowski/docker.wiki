We have built the ARM development system using the Docker containerization. We have in total 3x containers communicating over dedicated network. All the 3x images run Ubuntu 22.04 LTS. The eco-system composed from a combination of images can run any OS, tested on Linux Ubuntu and CentOS and Windows, not MAC though.

The SW stack for the targets are built using Yocto, Yocto typically is large as it builds all the BSP components from scrtach so that the sizes of images may matter, that is why we note them as well.

- `armds` image contains `armds`. We connect it using `IRIS` to the container running `a55`. Its size is ~10GB
- `a55` image is fully fledged that is contains `fvp-aem Cortex-A55` simulator + SW stack Yocto built so that it is ready to use. Its ~55GB
- `imx` includes SW stack Yocto built for NXP imx93 but no simulator in it. The only simulator available is AVH that has limitations. However we have validated the SW against AVH. It is size is ~81GB
 
### `armds - a55`

```mermaid
---
title: HOST
---
graph TD;
    A[image:marekbykowski/ubuntu-vnc:22.04-armds]-->|created from|C{{container:armds}};
    B[image:marekbykowski/ubuntu-vnc:22.04-aem-a55]-->|created from|D{{container:a55}};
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

### `armds - a55 - imx`



```mermaid
---
title: HOST
---
graph TD;
    A[image:marekbykowski/ubuntu-vnc:22.04-armds]-->|created from|D{{container:armds}};
    B[image:marekbykowski/ubuntu-vnc:22.04-imx-yocto-artifacts]-->|created from|E{{container:imx-yocto}};
    C[image:marekbykowski/ubuntu-vnc:22.04-aem-a55]-->|created from|F{{container:a55}};
    D<-->|uses|G[network:network1]
    E<-->|uses|G
    F<-->|uses|G
   subgraph static
      A
      B
      C
    end
    subgraph alive
      D
      E
      F
      G
    end
```

### Create container eco system

#### ~`bash` way~

Forget of it!!!

Create network `network1` and connect multiple containers to it
``` 
docker network create --driver=bridge network1
docker run --rm --name imx-yocto -p 7660:22 -p 7661:5900 -p 7662:6080 --network network1 --hostname imx-yocto --privileged -e XRES=1920x966x24  marekbykowski/ubuntu-vnc:22.04-imx-yocto-artifacts & 
docker run --rm --name armds -p 8660:22 -p 8661:5900 -p 8662:6080 --network network1 --hostname armds --privileged -e XRES=1920x966x24 marekbykowski/ubuntu-vnc:22.04-armds &
docker run --rm --name a55 -p 9660:22 -p 9661:5900 -p 9662:6080 --network network1 --hostname a55  --privileged -e XRES=1920x966x24 marekbykowski/ubuntu-vnc:22.04-aem-a55 &
```

#### Docker compose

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