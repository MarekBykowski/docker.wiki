Detch (-d) with terminal (-t), keep alive (-i), then ssh
```
docker run --rm -it -d -p 6666:22 --privileged marekbykowski/yocto-qemu-simics:nanbield-rc0.0
```

Same but do not detach, will prompt to terminal
```
docker run --rm -it -p 6666:22 --privileged marekbykowski/yocto-qemu-simics:nanbield-rc0.0
```

With vnc there is a supervised command, ctrl+c to exit the image
```
docker run --rm -p 6666:22 -p 6667:5900 --privileged marekbykowski/ubuntu-vnc:22.04
```

