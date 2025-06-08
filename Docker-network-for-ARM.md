We have two favors wanted one but for the size split it to two

### With imx artifacts

`imx93` artifacts takes ~81GB plus ~10GB from `armds` and `a55` may be too much to quickly take-digest. Additionally imx artifacts can be built from known state.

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

### Without imx artifacts 

```mermaid
---
title: HOST
---
graph TD;
    A[image:marekbykowski/ubuntu-vnc:22.04-armds]-->|created from|C{{container:armds}};
    B[image:marekbykowski/ubuntu-vnc:22.04-aem-a55]-->|created from|D{{container:a55}};
    E<-->|uses|G[network:network1]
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



#### Connect all the containers to the network so that they can talk to each other

##### `bash` way

Create network `network1` and connect multiple containers to it
``` 
docker network create --driver=bridge network1
docker run --rm --name imx-yocto -p 7660:22 -p 7661:5900 -p 7662:6080 --network network1 --hostname imx-yocto --privileged -e XRES=1920x966x24  marekbykowski/ubuntu-vnc:22.04-imx-yocto-artifacts & 
docker run --rm --name armds -p 8660:22 -p 8661:5900 -p 8662:6080 --network network1 --hostname armds --privileged -e XRES=1920x966x24 marekbykowski/ubuntu-vnc:22.04-armds &
docker run --rm --name a55 -p 9660:22 -p 9661:5900 -p 9662:6080 --network network1 --hostname a55  --privileged -e XRES=1920x966x24 marekbykowski/ubuntu-vnc:22.04-aem-a55 &
```

##### Use Docker compose

First check if you have `Docker compose`
```
$ docker compose version
Docker Compose version v2.35.1
```

Then create a file

```
cat << 'EOF' > compose.yml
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

Build it all up

```
docker compose -f ./compose.yml up 
```

Tear it all down. On a terminal scheduled compose you can simply `Ctrl+C`. Elsewhere
```
docker compose -f ./compose.yml down
```