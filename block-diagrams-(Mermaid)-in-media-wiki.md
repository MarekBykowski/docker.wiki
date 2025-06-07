```mermaid
graph TD;
    A[marekbykowski/ubuntu-vnc:22.04-armds]-->B[web-network];
    C[db-app-1]-->B;
    D[docker-host]-->B;
    E[web-app-2]-->B;
    F[docker-image]-->A;
```


In this example:  
A and C are containers (web-app-1 and db-app-1).  
B is a network (web-network).  
D is the Docker host.  
E is another container (web-app-2).  
F is a Docker image.  
The arrows represent the relationships between the containers, network, and Docker host.  