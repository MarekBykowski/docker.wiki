# 1. Stop Docker completely
sudo systemctl stop docker

# 2. Double-check that nothing is running
ps aux | grep dockerd

# 3. Remove all container data safely
sudo rm -rf /var/lib/docker/containers/*

# 4. (optional) Clear build cache or other dirs if you really want a full reset:
sudo rm -rf /var/lib/docker/tmp/*
sudo rm -rf /var/lib/docker/buildkit/*
# (You can also check overlay2 and volumes if huge)

# 5. Restart Docker
sudo systemctl start docker
