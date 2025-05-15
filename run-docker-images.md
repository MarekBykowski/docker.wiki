Detach `-d` (no prompt offered) with terminal `-t` and keep alive `-i`, `-p` to `ssh` using `6666`
```
docker run --rm -it -d -p 6666:22 --privileged marekbykowski/yocto-qemu-simics:nanbield-rc0.0
```

Same but do not detach (no prompt terminal is offered)
```
docker run --rm -it -p 6666:22 --privileged marekbykowski/yocto-qemu-simics:nanbield-rc0.0
```

This `docker` runs a `supervise` command, `ctrl+c` to exit the image
```
docker run --rm -p 6666:22 -p 6667:5900 --privileged marekbykowski/ubuntu-vnc:22.04
```

