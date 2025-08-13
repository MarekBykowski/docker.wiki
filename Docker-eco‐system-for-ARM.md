[Note, this wiki is alive. Some info in here may get outdated as the environment grows and gets changed]

We have built the pre-silicon ARM development system using `Docker` containerization. The eco-system comprises one container containing `armds`, a debug and trace hardware, connecting to a number of containers with the ARM platform models based on `IP` and `port` number over an `IRIS` protocol. The eco-system can be customized based on a startup Docker compose file, namely it may have one `armds` container and one through multiple ARM platform models `armds` connects to differentiated based on an IP and port of the container with a platform model. 

For example a sample eco-system may comprise: 

- `armds`. `armds` uses an `IRIS` protocol over network to connect to a container or containeres running a platform model. `armds` requires licensing but the absolute benefit of it is that you license the `armds` only once and use it against a number of platform models 
- `fvp-base`. It runs armv8.2-a simulator with `Yocto` built SW stack on it
- `fvp-base-arm32`. It has armv8.2-a simulator in `aarch32` running `Yocto` SW on it
 
## Benefits

- facilitate building the hub of excellence for ARM based products from IoT, Automotive through Network Communcations Processors and Server Machines
- build up the competences, facilitate pre-silicon development, suport pre-sales 
- gain expertiss contributing to SoC based open-sources, such as Linux kernel, arm-trusted-firmware, U-Boot, Yocto 
- teach and propaggate knowhow to others

## Eco-system with `armds` and `a55`

The containers talk to each other over a dedicated network `network1` so that you can do `ssh` or `vnc` to each other. `armds` container contains an `armds` debugger and connects to `a55` container over `IRIS`. The BSP components for A55 are built using Yocto.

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

### Build a system with `armds` and `a55` from pristine

[Pre-requisite: you need to have Docker installed https://docs.docker.com/engine/install/]  
It is super easy to acquire it all. You just need to run two commands. Note ☝️  `Docker compose` will try to download ~100G from the internet.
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