### The aim is to convert docker to singularity

Purpose:  
 - rootless systems
 - where `Singularity` is preferred

#### Conversion process

```
Dockerfile → Docker image → Singularity .sif → run with singularity exec/shell
```
#### Executive summary

After conversion to Singularity, host ↔ container permissions are governed entirely by the host UID/GID.
Dockerfile users, USER, chown, and root ownership do not grant privileges at runtime.

#### What happens to file ownership during conversion?

Inside the Docker image (before conversion)

In Docker:
  - Files may be owned by:
    - root:root
    - user:group created in Dockerfile
  - Docker runtime:
    - Often runs as root
    - Can switch users (USER foo)
    - Can chown freely

During conversion to Singularity (docker-archive://)
  - Singularity:
    - Preserves metadata inside the image: 
      - UID GID mode bits
      - BUT the resulting .sif is: read-only mounted with nosuid,nodev

So metadata is kept, but cannot be used to escalate privileges.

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
$ singularity run myimage.sif     # runs supervisord
Error: Can't drop privilege as nonroot user
For help, use /usr/bin/supervisord -h
```

or:
```
$ singularity shell myimage.sif   # interactive, no services
Singularity> ls
apt.conf  config  Dockerfile  etc  gh_2.69.0_linux_amd64.deb  myimage.sif  myimage.tar  run.sh
Singularity> id
uid=1010(mbykowsx) gid=1010(mbykowsx) groups=1010(mbykowsx),10(uucp),36(kvm),978(docker)
Singularity> sudo apt-get update
sudo: effective uid is not 0, is /usr/bin/sudo on a file system with the 'nosuid' option set or an NFS file system without root privileges?
Singularity> 
```

`Singularity` does not give you root. `sudo` cannot elevate privileges. This is intentional. What you should do next (practical advice) if you need more packages:
  - Add them to your Dockerfile
  - docker build
  - docker `save ...` 

Do not try to fix `sudo`.

### Persist data across runs

`Singularity` images (.sif) are `immutable`. By default, `Singularity` bind-mounts your real `$HOME`. However Singularity is not "polluting" `$HOME` — it is writing into the directory you launched it from, because that directory is already part of your home and is visible to the container. Any changes written there persist across runs and reboots. 

### Hard defaults

#### Where is the temp?

```
strace -f -e trace=mkdir,mkdirat,openat   singularity build test.sif docker://alpine 2>&1 | grep build-tem
```

#### What Singularity uses the temp for?

During a build Singularity must:
  - Unpack Docker layers or base image
  - Merge them into a single flat root filesystem
  - Apply ownership, permissions, metadata
  - Create the final SIF file

This cannot be done in place.

So Singularity creates:
```
TMPDIR/
└── build-temp-XXXX/
    └── rootfs/
        ├── bin/
        ├── usr/
        ├── lib/
        └── home/...
```

### Why your PATH disappeared in the container set in Host

When Singularity starts an interactive shell (shell) it sanitizes PATH unless explicitly told otherwise. To fix:

```
singularity shell \
  --no-home \
  --bind $PWD/container_home:$PWD \
  --env PATH="$PATH" \
  mbykowsx-b2b_ubuntu.sif
```