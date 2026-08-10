```
docker ps
docker commit 8fd2fefe4e2b  marekbykowski/ubuntu-vnc:22.04-marek
docker login -u marekbykowski
docker push marekbykowski/ubuntu-vnc:22.04-marek
```