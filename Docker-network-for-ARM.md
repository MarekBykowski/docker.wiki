We have created two favors of ARM eco-system Docker based for the reason the system with `imx-builds` is large and may not be a fit for everybody.

- `armds - a55`
  - includes `armds` + `fvp-aem Cortex-A55`. `fvp-aem Cortex-A55` is Yocto built
  - is ~10GB
- `armds - a55 - imx-builds`:
  - includes `armds` + `fvp-aem Cortex-A55` + `imx93`. `fvp-aem Cortex-A55` and `imx93` is Yocto built
  - is ~80GB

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

### `armds - a55 - imx-builds`

`imx93` artifacts takes ~81GB. `armds` and `a55` takes another ~10GB- it may be too much for a quickly take-digest. Additionally imx artifacts can be built from known state- it takes time and disk that disk space.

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