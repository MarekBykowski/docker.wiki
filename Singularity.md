### Export the Docker image
```
docker save myimage:local -o myimage.tar
```
This creates a portable archive of your local image.

### Convert to Singularity
```
singularity build myimage.sif docker-archive://myimage.tar
```

Singularity will:
  - Preserve filesystem
  - Preserve CMD / ENTRYPOINT

### Run

You decide whether to:
```
singularity run myimage.sif     # runs supervisord
# Error: Can't drop privilege as nonroot user
# For help, use /usr/bin/supervisord -h
```

or:
```
singularity shell myimage.sif   # interactive, no services
```