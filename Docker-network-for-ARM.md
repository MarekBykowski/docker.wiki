```mermaid
graph TD;
    A[web-app-1]-->B[web-network];
    C[db-app-1]-->B;
    D[docker-host]-->B;
    E[web-app-2]-->B;
    F[docker-image]-->A;
```

