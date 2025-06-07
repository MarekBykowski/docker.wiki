[[Docker network for ARM]]


### Generic

Detach `-d` (no prompt offered) with terminal `-t` and keep alive `-i`, `-p` to `ssh` using `6666`
```
docker run --rm -it -d -p 6666:22 --privileged <image>:<tag>
```

Same but `do not` detach (prompt terminal is offered)
```
docker run --rm -it -p 6666:22 --privileged <image>:<tag>
```

### Specific with GUI

#### Docker image with `ssh`, `vnc` and `novnc`

I have images, [Docker hub](https://hub.docker.com/repository/docker/marekbykowski/ubuntu-vnc), with `ssh`, `vnc` and `novnc`. They run [supervise](https://supervisord.org/). They run respectively `ssh` port `6660`, `vnc` port `6661`, `novnc` port `6662`. `ctrl+c` to exit from the image. 
```
docker run --rm -p 6660:22 -p 6661:5900 -p 6662:6080 --privileged <image>:<tag>
```

#### Screen resolution over `vnc` (or `novnc`)

Docker env variable `XRES` is a screen resolution (default is 1280x800x24). For better fit I typically run it with 1920x966x24
```
docker run --rm -name <container_name> -p <ssh_host_port>:<ssh_image_port> -p <vnc_host_port>:<vnc_image_port> -p <novnc_host_port>:<novnc_image_port> -e XRES=1920x966x24 --privileged <image>:<tag>
```

Run image `marekbykowski/ubuntu-vnc:22.04-marek` in container `marek`
```
docker run --rm --name marek -p 6660:22 -p 6661:5900 -p 6662:6080 --privileged -e XRES=1920x966x24 marekbykowski/ubuntu-vnc:22.04-marek
```

Create network `network1` and connect container `marek` to it
```
docker network create --driver=bridge network1
docker run --rm --name marek -p 6660:22 -p 6661:5900 -p 6662:6080 --network network1 --hostname marek --privileged -e XRES=1920x966x24 marekbykowski/ubuntu-vnc:22.04-marek
```

Run multiple images (note `&` at the end for sending the process to background)
```
docker run --rm --name imx-yocto -p 7660:22 -p 7661:5900 -p 7662:6080 -e XRES=1920x966x24 --privileged marekbykowski/ubuntu-vnc:22.04-imx-yocto-artifacts & 
docker run --rm --name armds -p 8660:22 -p 8661:5900 -p 8662:6080 -e XRES=1920x966x24 --privileged marekbykowski/ubuntu-vnc:22.04-armds &
docker run --rm --name a55 -p 9660:22 -p 9661:5900 -p 9662:6080 -e XRES=1920x966x24 --privileged marekbykowski/ubuntu-vnc:22.04-aem-a55 &
```

`XRES` is defined with `width`, `height`, and `depth`. I typically go with `1920x966x24`
```
Screen 0: minimum 1 x 1, current 1920 x 966, maximum 8192 x 8192
   1920x966      60.00*+
   2560x1600     59.99  
   2560x1440     59.95  
   1920x1440     60.00  
   1856x1392     60.00  
   1792x1344     60.00  
   1920x1200     59.88  
   1920x1080     59.96  
   1600x1200     60.00  
   1680x1050     59.95  
   1400x1050     59.98  
   1280x1024     60.02  
   1440x900      59.89  
   1280x960      60.00  
   1360x768      60.02  
   1280x800      59.81  
   1152x864      75.00  
   1280x768      59.87  
   1280x720      59.86  
   1024x768      60.00  
   800x600       60.32  
   640x480       59.94  
```

Color Depth: [says X.Org](https://www.x.org/archive/current/doc/man/man1/Xvfb.1.xhtml).
```
  8-bit: The default depth, offering 256 colors. 
  16-bit: Provides 65,536 colors, suitable for many applications. 
  24-bit: Offers 16,777,216 colors, providing a more realistic color representation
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
docker compose up
```

Tear it all up
```
docker compose down
```

#### Connect to `vnc` on a remote server

If you happen to be running the `image` on a remote server, you may want to forward the ports to access `ssh`, `vnc`, and `novnc`.  

![image](https://github.com/user-attachments/assets/757715e7-c269-4677-8157-59cf652a66bc)

You can then access `novnc` from local OS (Windows typically for `putty`) with `http://localhost:6662/vnc.html`



