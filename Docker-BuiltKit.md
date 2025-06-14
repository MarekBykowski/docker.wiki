[BuildKit](https://github.com/moby/buildkit) is an improved backend to replace the legacy builder. 
BuildKit is the default builder for users on Docker Desktop, and Docker Engine as of version 23.0.

```
$ docker -v    
Docker version 28.1.1, build 4eba377
```

```
$ docker buildx ls 
NAME/NODE     DRIVER/ENDPOINT   STATUS    BUILDKIT   PLATFORMS
default*      docker                                 
 \_ default    \_ default       running   v0.21.0    linux/amd64 (+4), linux/386
```

`docker buildx inspect <builder name>`

Create a builder

```
docker buildx create --name secure-builder --buildkitd-flags '--allow-insecure-entitlement security.insecure'
```


https://www.google.com/search?q=ai+granting+entitlement+security.insecure+is+not+allowed+by+build+daemon+configuration&sca_esv=e08d367326db4c96&rlz=1C1GCCA_en&sxsrf=AE3TifNg7uyQmRIBCyU20Vgw8Ch_yKo5fQ%3A1749910311904&ei=J4NNaPr-Nu6zhbIPm8qBgQE&ved=0ahUKEwi6rp70i_GNAxXuWUEAHRtlIBAQ4dUDCBA&uact=5&oq=ai+granting+entitlement+security.insecure+is+not+allowed+by+build+daemon+configuration&gs_lp=Egxnd3Mtd2l6LXNlcnAiVmFpIGdyYW50aW5nIGVudGl0bGVtZW50IHNlY3VyaXR5Lmluc2VjdXJlIGlzIG5vdCBhbGxvd2VkIGJ5IGJ1aWxkIGRhZW1vbiBjb25maWd1cmF0aW9uSOQRUKANWLwPcAF4AZABAJgB3QGgAbgEqgEFMC4yLjG4AQPIAQD4AQGYAgGgAg_CAgcQIxiwAxgnwgIKEAAYsAMY1gQYR5gDAIgGAZAGCZIHATGgB6wTsgcAuAcAwgcDMy0xyAcM&sclient=gws-wiz-serp

```
The error "granting entitlement security.insecure is not allowed by build daemon configuration" means that the BuildKit daemon, which Docker uses for building images, is not configured to allow the "security.insecure" entitlement. This entitlement is often needed for certain build operations, like using an insecure registry. To resolve this, you need to configure the BuildKit daemon to explicitly allow this entitlement. 
Here's a breakdown of the issue and how to fix it:
Understanding the Problem:
Entitlements:
BuildKit uses entitlements to control what a build process is allowed to do, enhancing security by limiting access to potentially dangerous operations. 
security.insecure:
This specific entitlement is often needed when working with insecure registries (registries without valid TLS certificates) or when building images that require network access, which can be risky. 
Build Daemon Configuration:
The BuildKit daemon, which is the backend for Docker builds, needs to be explicitly configured to allow specific entitlements. 
Solution:
Configure the BuildKit Daemon:
Using buildx create: When creating a builder instance with docker buildx create, you can use the --buildkitd-flags option to pass arguments to the BuildKit daemon.
Example: To allow the security.insecure entitlement, you would use: 
Code

     docker buildx create --name insecure-builder --buildkitd-flags '--allow-insecure-entitlement security.insecure' --use
This command creates a builder named insecure-builder and configures it to allow the security.insecure entitlement. 
Important: If you are using other flags with buildx create, make sure to include the default flags (--allow-insecure-entitlement security.insecure --allow-insecure-entitlement network.host) to retain the default behavior.
Granting Entitlements During Builds:
docker buildx build: When building with docker buildx, you need to explicitly grant the required entitlements using the --allow flag. 
Example:
Code

     docker buildx build --allow security.insecure .
This command builds the current directory, granting the security.insecure entitlement for the build process. 
docker build: If you're using the standard docker build command, it's a wrapper around buildx. You might need to use the same --allow flag or adjust your Dockerfile to avoid the need for these insecure entitlements.
Bake Files (Advanced):
Entitlements in docker-compose.yml or bake.hcl: If you are using Docker Compose or Docker Bake, you can define the required entitlements in your docker-compose.yml or bake.hcl file. However, you still need to grant those entitlements during the build using --allow. 
Example Workflow:
Create a builder with security.insecure allowed: 
Code

   docker buildx create --name insecure-builder --buildkitd-flags '--allow-insecure-entitlement security.insecure' --use
Build with the builder and grant the entitlement: 
Code

   docker buildx build --builder insecure-builder --allow security.insecure .
By following these steps, you can configure your BuildKit daemon to allow the security.insecure entitlement and resolve the error you are encountering. Remember that enabling insecure entitlements should be done with caution and only when necessary. 

$docker buildx inspect default
Name:   default
Driver: docker

Nodes:
Name:             default
Endpoint:         default
Status:           running
BuildKit version: v0.21.0
Platforms:        linux/amd64, linux/amd64/v2, linux/amd64/v3, linux/amd64/v4, linux/386
Labels:
 org.mobyproject.buildkit.worker.moby.host-gateway-ip: 172.17.0.1


Create a builder with secure entitlement.

docker buildx create --name secure-builder --buildkitd-flags '--allow-insecure-entitlement security.insecure'
```

