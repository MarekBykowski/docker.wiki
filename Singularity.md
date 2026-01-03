### The aim is to convert docker to singularity on systems where root is not available

Dockerfile → Docker image → Singularity .sif → run with singularity exec/shell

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