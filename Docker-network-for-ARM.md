```mermaid
graph TD;
    A[web-app-1]-->B[web-network];
    C[db-app-1]-->B;
    D[docker-host]-->B;
    E[web-app-2]-->B;
    F[docker-image]-->A;
```


Run multiple images (note `&` at the end for sending the process to background)
```
docker run --rm --name imx-yocto -p 7660:22 -p 7661:5900 -p 7662:6080 -e XRES=1920x966x24 --privileged marekbykowski/ubuntu-vnc:22.04-imx-yocto-artifacts & 
docker run --rm --name armds -p 8660:22 -p 8661:5900 -p 8662:6080 -e XRES=1920x966x24 --privileged marekbykowski/ubuntu-vnc:22.04-armds &
docker run --rm --name a55 -p 9660:22 -p 9661:5900 -p 9662:6080 -e XRES=1920x966x24 --privileged marekbykowski/ubuntu-vnc:22.04-aem-a55 &
```
