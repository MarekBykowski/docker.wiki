```
docker info -f '{{ .DockerRootDir}}'
```

Validate config file
```
dockerd --validate --config-file=/etc/docker/daemon.json
```