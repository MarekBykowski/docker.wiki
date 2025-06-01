Find Docker image/s 
```
docker images
```

Find Docker images' digests eg. to compare with what is on the Docker hub
```
docker images --digests
```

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
