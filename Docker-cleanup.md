```
sudo systemctl stop docker
sudo ls /var/lib/docker/containers/
sudo rm -rf /var/lib/docker/containers/*
sudo systemctl start docker
```