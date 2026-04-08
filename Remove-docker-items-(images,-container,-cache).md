### Remove Docker image

Remove a Docker image
```
docker rmi <image id>
```

Remove all the Docker images
```
docker rmi -f $(docker images -aq)
```

Remove Docker image's tag without removing the the image
```
docker rmi <image:tag>
```

### Remove Docker contianers

Stop all the containers
```
docker stop $(docker ps -a -q)
```

Remove all the containers
```
docker rm $(docker ps -a -q)
```

### Clean-up

Remove build cache
```
docker builder prune --all
```

Remove all unused images not just dangling ones
```
docker builder prune -a
```