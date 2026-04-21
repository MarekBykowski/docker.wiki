Where are the images?
```
docker info -f '{{ .DockerRootDir}}'
```

Validate config file
```
dockerd --validate --config-file=/etc/docker/daemon.json
```


Copy files from a container to the host
```
docker cp <containerId>:/file/path/within/container /host/path/target
```

Compare large dirs across two containers
```
cat << 'EOF' > comp-dir-container.sh
#!/bin/bash

if [[ -z "$1" || -z "$2" ]]; then
        echo "Usage: $0 <container1> <container2>"
        echo -e "       eg. $0 tonyhunx-b2b-2025-3 mbykowsx-b2b-2025-3"
        exit 1
fi

c1="$1"
c2="$2"

cmd="cd /opt/avery/2025-3 && find . -type f -print0 | sort -z"
cmd="find /opt/avery/2025-3 -type f -print0 | sort -z"

docker exec "$c1" sh -c "$cmd" | tr '\0' '\n' > s1.txt
docker exec "$c2" sh -c "$cmd" | tr '\0' '\n' > s2.txt

diff -u s1.txt s2.txt
EOF
chmod +x ./comp-dir-container.sh
```
