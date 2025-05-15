Detach `-d` (no prompt offered) with terminal `-t` and keep alive `-i`, `-p` to `ssh` using `6666`
```
docker run --rm -it -d -p 6666:22 --privileged marekbykowski/<image>:<tag>
```

Same but do not detach (no prompt terminal is offered)
```
docker run --rm -it -p 6666:22 --privileged marekbykowski/<image>:<tag>
```

This `docker` runs a `supervise` command running `ssh`, `vnc`, `novnc`. `ssh` with port `6666`, `vnc` with `6667` and `novnc` with `6080`.  
`ctrl+c` to exit the image
```
docker run --rm -p 6666:22 -p 6667:5900 -p 6080:6080 --privileged marekbykowski/<image>:<tag>
```

