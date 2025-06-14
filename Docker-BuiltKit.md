[BuildKit](https://github.com/moby/buildkit) is an improved backend to replace the legacy builder. 
BuildKit is the default builder for users on Docker Desktop, and Docker Engine as of version 23.0.

```
$ docker -v    
Docker version 28.1.1, build 4eba377
```

```
$ docker buildx ls 
NAME/NODE     DRIVER/ENDPOINT   STATUS    BUILDKIT   PLATFORMS
default*      docker                                 
 \_ default    \_ default       running   v0.21.0    linux/amd64 (+4), linux/386
```