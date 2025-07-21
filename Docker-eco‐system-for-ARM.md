[Note, this wiki is alive. Some info in here may get outdated but the idea remains valid]

We have built the ARM development system using the Docker containerization. We have in total 3x containers. We can compose any eco-system based on it, that is a system comprising a container 1st and 2nd or 1st and 3rd or all of the 3x. Within the system the containers communicate over a dedicated network. The eco-system can run any OS, tested on Linux Ubuntu and CentOS and Windows, not MAC though. Each image runs `Ubuntu 22.04 LTS`. 

The 3x containers are:

- `armds` image contains `armds`. We connect it using `IRIS` to the container running `a55`
- `fvp-base` image is fully fledged system with armv8.2-a simulator + SW stack Yocto built
- `fvp-base-arm32` contains armv8.2-a simulator run in `aarch32` + SW ready to be run on it
 
## Eco-system with `armds` and `a55`

The containers talk to each other over a dedicated network `network1` so that you can do `ssh` or `vnc` to each other. For development we run `armds` debugger on the `armds` container and connect over `IRIS` to `FVP AEM Cortex-A55` on the container `a55`. The SW stack aka the BSP components for A55 is built using Yocto. The SW runs on the `FVP AEM Cortex-A55` simulator available free of charge from ARM.

```mermaid
---
title: HOST
---
graph TD;
    A[image:marekbykowski/ubuntu-vnc:22.04-armds]-->|creates|D{{container:armds}};
    B[image:marekbykowski/ubuntu-vnc:22.04-fvp-base]-->|creates|E{{container:fvp-base}};
    C[image:marekbykowski/ubuntu-vnc:22.04-fvp-base-arm32]-->|creates|F{{container:fvp-base-arm32}};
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

## Create container eco system

### `bash` way

Please **forget of it** and move onto the [Docker compose](#docker-compose) below. Left is for the archive purpose.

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

Download `Docker compose` files from `gihub`
```
curl -LO https://raw.githubusercontent.com/MarekBykowski/docker/refs/heads/arm/compose-armds-a55.yml
curl -LO https://raw.githubusercontent.com/MarekBykowski/docker/refs/heads/arm/compose-armds-a55-imx.yml
curl -LO https://raw.githubusercontent.com/MarekBykowski/docker/refs/heads/arm/compose-armds-imx.yml
```

Build it all up

```
docker compose -f <compose file> up 
```

Tear it all down. On a terminal scheduled `Docker compose` you can simply `Ctrl+C`. Elsewhere
```
docker compose -f <compose file> down
```

### Build a system `armds` + `a55` from zero

You just need to run two commands. Note ☝️  `Docker compose` will try to download ~100G from the internet.
```
curl -LO https://raw.githubusercontent.com/MarekBykowski/docker/refs/heads/arm/compose-armds-a55.yml
docker compose -f compose-armds-a55.yml up
```

Once done tear the system down
```
docker compose -f compose-armds-a55.yml down
```

If you really want to remove everything or run from pristine prune it all (eg. containers, images, networks and caches)
```
docker system prune --all
```