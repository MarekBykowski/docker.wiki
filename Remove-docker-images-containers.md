Remove a Docker image
```
docker rmi <image id>
```

Remove all the Docker images
```
docker rmi -f $(docker images -aq)
```

Stop all the containers
```
docker stop $(docker ps -a -q)
```

Remove all the containers
```
docker rm $(docker ps -a -q)
```

Remove Docker image's tag without removing the the image
```
docker rmi <image:tag>
```
