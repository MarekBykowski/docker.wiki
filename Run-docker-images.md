Detach `-d` (no prompt offered) with terminal `-t` and keep alive `-i`, `-p` to `ssh` using `6666`
```
docker run --rm -it -d -p 6666:22 --privileged <image>:<tag>
```

Same but do not detach (no prompt terminal is offered)
```
docker run --rm -it -p 6666:22 --privileged <image>:<tag>
```

This `docker` `image` runs a `supervise` command running `ssh` (port `6666`), `vnc` (port `6667`), `novnc` (port `6080`).  
`ctrl+c` to exit the image
```
docker run --rm -p 6660:22 -p 6661:5900 -p 6662:6080 --privileged <image>:<tag>
```

