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

`docker buildx inspect <builder name>`

```
$docker buildx inspect default
Name:   default
Driver: docker

Nodes:
Name:             default
Endpoint:         default
Status:           running
BuildKit version: v0.21.0
Platforms:        linux/amd64, linux/amd64/v2, linux/amd64/v3, linux/amd64/v4, linux/386
Labels:
 org.mobyproject.buildkit.worker.moby.host-gateway-ip: 172.17.0.1
```

Create a builder with secure entitlement.
```
docker buildx create --name secure-builder --buildkitd-flags '--allow-insecure-entitlement security.insecure'
```

