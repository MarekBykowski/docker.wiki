Detach `-d` (no prompt offered) with terminal `-t` and keep alive `-i`, `-p` to `ssh` using `6666`
```
docker run --rm -it -d -p 6666:22 --privileged <image>:<tag>
```

Same, but do not detach (no prompt terminal is offered)
```
docker run --rm -it -p 6666:22 --privileged <image>:<tag>
```

This `image` runs a `supervise` command running `ssh` (port `6666`), `vnc` (port `6667`), `novnc` (port `6080`).  
`ctrl+c` to exit the image
```
docker run --rm -p 6660:22 -p 6661:5900 -p 6662:6080 --privileged <image>:<tag>
```

If you happen to be running the `image` above on a remote server, you may forward the port to access `ssh`, `vnc`, and `novnc`.  
`putty` to the server forwarding the 3x ports

![image](https://github.com/user-attachments/assets/757715e7-c269-4677-8157-59cf652a66bc)

Then can you then eg. access `novnc` from local OS (Windows typically if `putty`) with `http://localhost:6662/vnc.html`



