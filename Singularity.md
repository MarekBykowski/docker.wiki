#### Export the Docker image
```
docker save myimage:tag -o myimage.tar
```
This creates a portable archive of your local image.

#### Convert to Singularity
```
singularity build myimage.sif docker-archive://myimage.tar
```