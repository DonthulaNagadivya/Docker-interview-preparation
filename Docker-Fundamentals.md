# Docker Fundamentals and Container Management

> Practical Docker learning notes for DevOps engineers.\
> Examples use a sample `payment-app` service. Replace names, ports, and
> values with those used in your own environment.

## Table of Contents

-   [Phase 1: Docker Fundamentals](#phase-1-docker-fundamentals)
    -   [1. What Is Docker?](#1-what-is-docker)
    -   [2. Docker Architecture](#2-docker-architecture)
    -   [3. Images and Containers](#3-images-and-containers)
    -   [4. Containers vs Virtual
        Machines](#4-containers-vs-virtual-machines)
    -   [5. Docker Engine and Runtime
        Components](#5-docker-engine-and-runtime-components)
    -   [6. Docker Registries](#6-docker-registries)
    -   [7. Container Lifecycle](#7-container-lifecycle)
-   [Phase 2: Dockerfile and Image
    Management](#phase-2-dockerfile-and-image-management)
    -   [8. Dockerfile Basics](#8-dockerfile-basics)
    -   [9. Common Dockerfile
        Instructions](#9-common-dockerfile-instructions)
    -   [10. CMD vs ENTRYPOINT](#10-cmd-vs-entrypoint)
    -   [11. EXPOSE vs Port Publishing](#11-expose-vs-port-publishing)
    -   [12. ARG vs ENV](#12-arg-vs-env)
    -   [13. Building Images](#13-building-images)
    -   [14. Image Tagging and
        Versioning](#14-image-tagging-and-versioning)
    -   [15. Image Layers and Build
        Cache](#15-image-layers-and-build-cache)
    -   [16. Multi-stage Builds](#16-multi-stage-builds)
    -   [17. Image Optimization](#17-image-optimization)
-   [Phase 3: Container Management](#phase-3-container-management)
    -   [18. Run, Create, Start, and
        Stop](#18-run-create-start-and-stop)
    -   [19. Exec vs Attach](#19-exec-vs-attach)
    -   [20. Container Logs](#20-container-logs)
    -   [21. Docker Inspect](#21-docker-inspect)
    -   [22. Docker Stats](#22-docker-stats)
    -   [23. Health Checks](#23-health-checks)
    -   [24. Restart Policies](#24-restart-policies)
    -   [25. CPU and Memory Limits](#25-cpu-and-memory-limits)
    -   [26. Cleanup and Prune](#26-cleanup-and-prune)

------------------------------------------------------------------------

# Phase 1: Docker Fundamentals

## 1. What Is Docker?

Docker is a containerization platform used to package an application and
its required dependencies into a portable image. That image can be used
to create containers that run consistently across supported
environments.

### Why use Docker?

-   Consistent application environments across development, testing, and
    production.
-   Package application dependencies together.
-   Faster and lighter deployment units than full virtual machines in
    many workloads.
-   Easier application distribution through image registries.
-   Supports repeatable CI/CD workflows and deployment platforms such as
    Kubernetes.

### Example

A Java application may require a particular Java runtime, libraries, and
configuration. A Docker image packages the application and runtime
dependencies so that the application can be started consistently on
different Docker hosts.

## 2. Docker Architecture

Docker commonly uses a client-server architecture.

``` text
Docker CLI
   |
   | Docker Engine API
   v
Docker daemon (dockerd)
   |
   +---- Images
   +---- Containers
   +---- Networks
   +---- Volumes
   |
   v
containerd -> OCI runtime (for example, runc)
```

### Main components

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  Docker Client                       Accepts commands such as
                                      `docker build` and `docker run`

  Docker daemon (`dockerd`)           Manages Docker objects and
                                      coordinates operations

  Docker Engine API                   Interface used by clients and other
                                      tools to communicate with the
                                      daemon

  containerd                          Manages container lifecycle
                                      operations

  OCI runtime (for example, `runc`)   Creates and runs containers using
                                      operating-system features

  Image registry                      Stores and distributes container
                                      images
  -----------------------------------------------------------------------

The Docker CLI sends requests to the Docker daemon through the Docker
Engine API. On a typical Linux installation, the local daemon socket is
`/var/run/docker.sock`.

**Security note:** Access to the Docker daemon is highly privileged.
Membership in the `docker` group on a typical rootful Linux installation
can provide root-equivalent control over the host. Restrict access to
trusted users and automation.

## 3. Images and Containers

### Docker image

An image is a read-only template used to create containers. It contains
the application, runtime, dependencies, and image configuration.

### Docker container

A container is an isolated running or stopped instance created from an
image. A container has a writable layer above the image's read-only
layers.

  -----------------------------------------------------------------------
  Image                               Container
  ----------------------------------- -----------------------------------
  Read-only template                  Instance created from an image

  Used to create containers           Runs or has run the application
                                      process

  Can be tagged and pushed to a       Has runtime state and configuration
  registry                            

  Shared image layers can be reused   Has its own writable layer
  -----------------------------------------------------------------------

Data written only to a container's writable layer is lost when that
container is removed. Use volumes or bind mounts for data that must
persist beyond the container lifecycle.

A stopped container still exists and retains its writable layer until
the container is removed.

## 4. Containers vs Virtual Machines

  -----------------------------------------------------------------------
  Containers                          Virtual machines
  ----------------------------------- -----------------------------------
  Share the host operating-system     Run a guest operating system and
  kernel                              kernel

  Use namespaces and cgroups for      Use a hypervisor to virtualize
  isolation and resource control      hardware

  Usually have lower overhead         Usually have more overhead

  Start quickly in many cases         Often take longer to boot

  Package application and             Include a complete guest OS
  dependencies                        environment
  -----------------------------------------------------------------------

Linux containers use kernel features such as:

-   **Namespaces:** isolate process IDs, networking, mounts, users, and
    other resources.
-   **cgroups:** account for and control resource usage such as CPU and
    memory.

Containers and VMs solve related but different problems. Containers are
not automatically a replacement for VMs, and their isolation properties
depend on configuration and the host environment.

Docker Desktop on Windows and macOS generally runs Linux containers
inside a lightweight Linux VM because the host operating systems do not
use the Linux kernel.

## 5. Docker Engine and Runtime Components

-   **Docker Engine:** the platform that builds and runs containers.
-   **`dockerd`:** the Docker daemon.
-   **Docker CLI:** command-line client used to interact with the
    daemon.
-   **Docker Engine API:** API used for communication.
-   **containerd:** manages container lifecycle operations.
-   **`runc`:** an example OCI runtime that creates containers using
    Linux kernel features.

Useful commands:

``` bash
docker version
docker info
docker ps
```

## 6. Docker Registries

A registry stores and distributes Docker images.

Examples include:

-   Docker Hub
-   Azure Container Registry (ACR)
-   Amazon Elastic Container Registry (ECR)
-   Google Artifact Registry

An image reference commonly follows this structure:

``` text
<registry>/<repository>:<tag>
```

Example:

``` text
myregistry.azurecr.io/payment-app:v1.0
```

  Part         Example                   Meaning
  ------------ ------------------------- ---------------------
  Registry     `myregistry.azurecr.io`   Registry hostname
  Repository   `payment-app`             Image repository
  Tag          `v1.0`                    Image version label

### ACR workflow example

``` bash
# Authenticate to Azure
az login

# Authenticate Docker to ACR
az acr login --name myregistry

# Tag a local image for ACR
docker tag payment-app:v1.0 myregistry.azurecr.io/payment-app:v1.0

# Push the image
docker push myregistry.azurecr.io/payment-app:v1.0
```

For automation, use an appropriate Microsoft Entra ID identity, service
principal, managed identity, or supported workload identity integration
with least-privilege permissions. Avoid using the ACR admin account
where possible.

### Image tags

Tags are mutable labels. A tag such as `latest` does not guarantee that
the image is the newest build. For reliable deployments, use unique
release/build tags and, where appropriate, pin deployments to image
digests.

Example unique CI tag:

``` text
myregistry.azurecr.io/payment-app:<build-id>
```

A digest identifies exact image content:

``` text
myregistry.azurecr.io/payment-app@sha256:<digest>
```

## 7. Container Lifecycle

Common container states include created, running, paused, restarting,
exited, and dead.

  Command            Purpose
  ------------------ ---------------------------------------------------
  `docker create`    Create a container without starting it
  `docker run`       Create and start a new container
  `docker start`     Start an existing stopped container
  `docker stop`      Gracefully stop a running container
  `docker restart`   Restart a container
  `docker pause`     Suspend container processes
  `docker unpause`   Resume paused processes
  `docker kill`      Send a signal, SIGKILL by default
  `docker rm`        Remove a container
  `docker rm -f`     Force-remove a container, including a running one

Examples:

``` bash
docker create --name payment-container payment-app:v1
docker start payment-container
docker stop payment-container
docker restart payment-container
docker ps
docker ps -a
```

`docker stop` normally sends SIGTERM and then SIGKILL after the
configured grace period if the process has not exited. On Linux, the
default grace period is generally 10 seconds unless changed.

A container's main process determines its running lifecycle. For
example, `docker run ubuntu` may exit immediately because the default
command completes. Running a container does not necessarily mean its
application is healthy.

------------------------------------------------------------------------

# Phase 2: Dockerfile and Image Management

## 8. Dockerfile Basics

A Dockerfile is a text file containing instructions used to build a
Docker image. The conventional filename is `Dockerfile`, with no
extension.

Example:

``` dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["python", "app.py"]
```

This example assumes that the build context contains `requirements.txt`
and `app.py`, and that the application listens on port 8000.

Build the image:

``` bash
docker build -t myapp:v1 .
```

The final `.` is the build context: the directory whose files are made
available to the builder.

### `.dockerignore`

Use `.dockerignore` to exclude files that should not be sent as part of
the build context.

Example:

``` text
.git
.env
node_modules
__pycache__
*.log
```

Do not copy secrets into images. Supply secrets at runtime using an
appropriate secrets-management solution.

## 9. Common Dockerfile Instructions

  -----------------------------------------------------------------------
  Instruction                         Purpose
  ----------------------------------- -----------------------------------
  `FROM`                              Selects the base image

  `WORKDIR`                           Sets the working directory for
                                      subsequent instructions

  `COPY`                              Copies files from the build context
                                      into the image

  `ADD`                               Copies files and has additional
                                      features such as local tar
                                      extraction

  `RUN`                               Executes a command during image
                                      build

  `CMD`                               Defines the default command or
                                      arguments

  `ENTRYPOINT`                        Defines the main executable

  `EXPOSE`                            Documents the port the application
                                      is expected to use

  `ENV`                               Sets environment variables in the
                                      image

  `ARG`                               Defines a build-time argument

  `USER`                              Sets the user for subsequent
                                      build/runtime operations

  `VOLUME`                            Declares a mount point

  `HEALTHCHECK`                       Defines a container health-check
                                      command
  -----------------------------------------------------------------------

Prefer `COPY` for ordinary file copying because its behavior is more
explicit. `ADD` supports additional behavior, including extraction of
supported local tar archives and remote URL handling.

## 10. CMD vs ENTRYPOINT

Both instructions influence the command that runs when a container
starts, but they have different purposes.

-   `CMD` provides a default command or default arguments. A command
    supplied to `docker run` normally replaces the image's `CMD`.
-   `ENTRYPOINT` defines the executable that should run. Runtime
    arguments are generally appended to it.
-   When both are used in exec form, `ENTRYPOINT` defines the executable
    and `CMD` provides its default arguments.

Example:

``` dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY payment-service.jar .
ENTRYPOINT ["java", "-jar", "payment-service.jar"]
CMD ["--spring.profiles.active=dev"]
```

Build and run:

``` bash
docker build -t payment-app:v1 .
docker run payment-app:v1
docker run payment-app:v1 --spring.profiles.active=prod
```

The second run overrides the default CMD arguments while retaining the
ENTRYPOINT.

To override the entrypoint:

``` bash
docker run --entrypoint /bin/sh payment-app:v1
```

Prefer exec form (`["executable", "arg1"]`) for application processes.
Shell form can introduce an intermediate shell and may affect signal
handling and PID 1 behavior.

## 11. EXPOSE vs Port Publishing

`EXPOSE` documents the container port an application is expected to
listen on. It does not publish that port to the host.

Use `-p` to publish a container port:

``` bash
docker run -d \
  --name payment-container \
  -p 9090:8080 \
  payment-app:v1
```

This maps host port `9090` to container port `8080`.

  Option           Meaning
  ---------------- ------------------------------------------------------------
  `EXPOSE 8080`    Documents the application port in the image
  `-p 9090:8080`   Publishes host port 9090 to container port 8080
  `-P`             Publishes exposed ports to dynamically assigned host ports

The application should listen on the appropriate container port and
generally bind to `0.0.0.0` inside the container, rather than only to
its loopback interface.

Useful checks:

``` bash
docker ps
docker port payment-container
docker logs payment-container
```

## 12. ARG vs ENV

  -----------------------------------------------------------------------
  `ARG`                               `ENV`
  ----------------------------------- -----------------------------------
  Build-time argument                 Environment variable stored in
                                      image configuration

  Supplied using `--build-arg`        Can be overridden at runtime

  Not automatically available as a    Available to processes in the
  runtime variable                    container
  -----------------------------------------------------------------------

Example:

``` dockerfile
ARG APP_VERSION=1.0
ENV APP_VERSION=${APP_VERSION}
```

Build:

``` bash
docker build --build-arg APP_VERSION=2.0 -t payment-app:v2 .
```

Override at runtime:

``` bash
docker run -e APP_ENV=production payment-app:v2
```

**Security:** Do not store secrets in `ARG` or `ENV`. Build arguments
and image environment configuration can be exposed through image
metadata or build records. Use BuildKit secret mounts for build-time
secrets and a secrets manager or secure runtime injection for
application secrets.

## 13. Building Images

Basic command:

``` bash
docker build -t payment-app:v1 .
```

Useful options:

``` bash
# Use a different Dockerfile
docker build -f Dockerfile.prod -t payment-app:prod .

# Disable build cache
docker build --no-cache -t payment-app:v1 .

# Attempt to pull a newer base image
docker build --pull -t payment-app:v1 .

# Pass a build argument
docker build --build-arg APP_VERSION=2.0 -t payment-app:v2 .

# Show detailed build output
docker build --progress=plain -t payment-app:v1 .
```

Modern Docker builds commonly use BuildKit. The builder processes the
build context and Dockerfile instructions, resolves base images,
executes build steps, and produces an image.

If a `COPY` instruction fails with a file-not-found error, check the
build context, file path, filename case, and `.dockerignore`.

## 14. Image Tagging and Versioning

Build an image with a tag:

``` bash
docker build -t payment-app:v1 .
```

Add another tag to the same local image:

``` bash
docker tag payment-app:v1 payment-app:production
```

Push to ACR:

``` bash
az acr login --name myregistry
docker tag payment-app:v1 myregistry.azurecr.io/payment-app:v1
docker push myregistry.azurecr.io/payment-app:v1
```

Good practices:

-   Use unique tags such as a build ID or release version.
-   Do not rely on `latest` as a deployment version.
-   Use digests when exact content identity is required.
-   Retain known-good image versions for rollback.
-   Remember that rolling back an image does not automatically roll back
    external state, such as database schema changes.

## 15. Image Layers and Build Cache

Docker images are built from layers. Layers can be reused between images
and builds when the relevant instructions and inputs have not changed.

The build cache can speed up repeated builds. A change to an earlier
instruction or its inputs may invalidate that step and subsequent
dependent steps.

A useful Dockerfile ordering pattern is to copy dependency manifests and
install dependencies before copying frequently changing source code.

Example:

``` dockerfile
FROM python:3.12-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
CMD ["python", "app.py"]
```

Other useful practices:

-   Combine related package installation and cleanup commands into the
    same `RUN` instruction.
-   Exclude unnecessary files using `.dockerignore`.
-   Use `docker history payment-app:v1` to inspect image layers and
    build history.
-   Use `docker system df` to inspect Docker disk usage.
-   `--no-cache` disables build-step cache reuse.
-   `--pull` checks for a newer version of the base image.

## 16. Multi-stage Builds

Multi-stage builds use multiple `FROM` instructions. A build stage can
contain compilers and build tools, while the final stage contains only
the runtime requirements and application artifact.

Example for a Maven-built Java application:

``` dockerfile
# Build stage
FROM maven:3.9-eclipse-temurin-21 AS builder
WORKDIR /src
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

# Runtime stage
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=builder /src/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Build:

``` bash
docker build -t payment-app:v1 .
```

Only the selected final stage's filesystem is included in the final
image, except for files explicitly copied from earlier stages.

To build a specific stage:

``` bash
docker build --target builder -t payment-app:builder .
```

Benefits:

-   Smaller runtime images.
-   Fewer build tools in production.
-   Reduced attack surface.
-   Cleaner separation between build-time and runtime dependencies.

## 17. Image Optimization

Useful image optimization practices:

1.  Choose a small, compatible base image.
2.  Use multi-stage builds.
3.  Copy only required files into the final image.
4.  Use `.dockerignore`.
5.  Order Dockerfile instructions to maximize cache reuse.
6.  Combine related package installation and cleanup steps.
7.  Run the application as a non-root user where possible.
8.  Avoid unnecessary packages and tools in runtime images.
9.  Pin and regularly update base images.
10. Scan images for vulnerabilities using tools such as Trivy.

Example non-root runtime configuration:

``` dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app

COPY --chown=10001:10001 app.jar .

USER 10001:10001

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

------------------------------------------------------------------------

# Phase 3: Container Management

## 18. Run, Create, Start, and Stop

### `docker run`

Creates and starts a new container. If the image is not available
locally, Docker may attempt to pull it from the configured registry.

``` bash
docker run -d \
  --name payment-container \
  -p 9090:8080 \
  payment-app:v1
```

### `docker create`

Creates a container without starting it:

``` bash
docker create --name payment-container payment-app:v1
```

### `docker start`

Starts an existing stopped container:

``` bash
docker start payment-container
```

### `docker stop`

Requests a graceful shutdown:

``` bash
docker stop payment-container
```

Other lifecycle commands:

``` bash
docker restart payment-container
docker pause payment-container
docker unpause payment-container
docker kill payment-container
docker rm payment-container
docker rm -f payment-container
```

Useful listing commands:

``` bash
docker ps       # Running containers
docker ps -a    # All containers, including stopped ones
```

If a stopped container still exists with a particular name, creating
another container with that same name will fail. Start the existing
container or remove it before creating a replacement.

## 19. Exec vs Attach

### `docker exec`

Runs a new process inside an already-running container. It is commonly
used for troubleshooting.

``` bash
# Open a shell
docker exec -it payment-container /bin/bash

# Use sh if bash is unavailable
docker exec -it payment-container /bin/sh

# Run a command without opening an interactive shell
docker exec payment-container printenv
docker exec payment-container ps aux
docker exec payment-container ls -l /app
```

Options:

-   `-i`: keep standard input open.
-   `-t`: allocate a terminal.

The process started by `docker exec` is separate from the container's
main process. Exiting the shell does not normally stop the main
application.

Some minimal or distroless images do not contain a shell or diagnostic
utilities. In those cases, use logs, application diagnostics, or an
approved debugging approach.

### `docker attach`

Connects the terminal to the existing main process's standard
input/output/error streams. It does not start a new shell or process.

``` bash
docker attach payment-container
```

Use it when you specifically need to interact with the main process. For
general troubleshooting, `docker exec` is usually more appropriate.

The default detach key sequence is `Ctrl+P`, then `Ctrl+Q`. Pressing
`Ctrl+C` may send an interrupt signal to the main process, depending on
the process and signal-proxy behavior.

``` bash
docker attach --sig-proxy=false payment-container
```

This disables forwarding signals from the client to the attached
process. It does not replace the detach key sequence.

  -----------------------------------------------------------------------
  `docker exec`                       `docker attach`
  ----------------------------------- -----------------------------------
  Starts a new process                Connects to the existing main
                                      process

  Can start a shell if one exists     Does not create a shell

  Commonly used for diagnostics       Used to interact with the main
                                      process

  Exiting the exec shell does not     Signals sent while attached can
  normally stop the main process      affect the main process
  -----------------------------------------------------------------------

## 20. Container Logs

`docker logs` retrieves output captured from a container's main process,
normally its stdout and stderr streams.

``` bash
# View available logs
docker logs payment-container

# Follow logs in real time
docker logs -f payment-container

# Display the last 100 lines
docker logs --tail 100 payment-container

# Include timestamps
docker logs -t payment-container

# Combine options
docker logs -f --tail 100 -t payment-container

# Show logs from the last 30 minutes
docker logs --since 30m payment-container
```

Pressing `Ctrl+C` while following logs stops the log-following command,
not the container.

### Important logging behavior

Docker does not automatically collect every log file written inside a
container. If an application writes only to a file such as
`/app/logs/application.log`, that file may not appear in `docker logs`.

For container-native logging, configure applications to write logs to
stdout and stderr, or use an appropriate log collection mechanism.

### Logging drivers

Common Docker logging drivers include:

-   `json-file`
-   `local`
-   `journald`
-   `syslog`
-   `fluentd`
-   `none`

Check the default logging driver:

``` bash
docker info --format '{{.LoggingDriver}}'
```

Check a container's logging driver:

``` bash
docker inspect --format '{{.HostConfig.LogConfig.Type}}' payment-container
```

The availability and behavior of `docker logs` depend on the configured
logging driver.

### Log rotation example

For the `json-file` logging driver:

``` bash
docker run -d \
  --name payment-container \
  --log-driver json-file \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  payment-app:v1
```

This configures rotation at approximately 10 MB per file and retains up
to three files.

## 21. Docker Inspect

`docker inspect` returns low-level information about Docker objects in
JSON format.

``` bash
docker inspect payment-container
```

It can show:

-   Container ID and name.
-   Image configuration.
-   Runtime state and exit code.
-   Environment configuration.
-   Port configuration.
-   Network settings and IP addresses.
-   Mounts and volumes.
-   Restart policy and host configuration.
-   Health-check state, if configured.

Use `--format` to retrieve a specific field:

``` bash
# Container status
docker inspect --format '{{.State.Status}}' payment-container

# Container IP address
docker inspect --format '{{.NetworkSettings.IPAddress}}' payment-container

# Image used
docker inspect --format '{{.Config.Image}}' payment-container

# Environment variables
docker inspect --format '{{json .Config.Env}}' payment-container

# Port configuration
docker inspect --format '{{json .NetworkSettings.Ports}}' payment-container

# Mounts
docker inspect --format '{{json .Mounts}}' payment-container

# Restart policy
docker inspect --format '{{json .HostConfig.RestartPolicy}}' payment-container
```

Be careful when displaying or sharing inspect output because environment
variables can contain secrets.

Inspect other Docker objects:

``` bash
docker image inspect payment-app:v1
docker network inspect bridge
docker volume inspect payment-data
```

### `docker inspect` vs `docker logs`

  -----------------------------------------------------------------------
  `docker inspect`                    `docker logs`
  ----------------------------------- -----------------------------------
  Shows configuration and runtime     Shows captured application output
  metadata                            

  Helps investigate ports, networks,  Helps investigate application
  mounts, and state                   errors and startup failures
  -----------------------------------------------------------------------

## 22. Docker Stats

`docker stats` displays live resource usage for running containers.

``` bash
# Monitor all running containers
docker stats

# Monitor a specific container
docker stats payment-container

# Get a one-time snapshot
docker stats --no-stream

# Display selected columns
docker stats --no-stream \
  --format "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

Important metrics:

  -----------------------------------------------------------------------
  Metric                              Meaning
  ----------------------------------- -----------------------------------
  CPU %                               CPU usage relative to a CPU core;
                                      can exceed 100% when multiple cores
                                      are used

  MEM USAGE / LIMIT                   Current memory usage and configured
                                      limit, where applicable

  MEM %                               Memory usage as a percentage of the
                                      displayed limit

  NET I/O                             Network data received and
                                      transmitted

  BLOCK I/O                           Block-device data read and written

  PIDs                                Number of tasks counted for the
                                      container
  -----------------------------------------------------------------------

`docker stats` is useful for quick troubleshooting. For longer-term
monitoring and alerting, use a monitoring system such as
Prometheus/Grafana or Azure Monitor, depending on the environment.

## 23. Health Checks

A running container does not necessarily mean the application is
functioning correctly. A Docker health check periodically executes a
command to assess application health.

Docker health statuses:

-   `starting`
-   `healthy`
-   `unhealthy`

Example Dockerfile:

``` dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY payment-service.jar .

EXPOSE 8080

HEALTHCHECK --interval=30s \
  --timeout=5s \
  --start-period=60s \
  --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1

ENTRYPOINT ["java", "-jar", "payment-service.jar"]
```

This example assumes:

-   The application exposes `/health` on port 8080.
-   `curl` is installed in the image.
-   The endpoint returns a successful HTTP response when the application
    is healthy.

Build and run:

``` bash
docker build -t payment-app:v1 .
docker run -d --name payment-container -p 8080:8080 payment-app:v1
```

Check health:

``` bash
docker ps
docker inspect --format '{{json .State.Health}}' payment-container
```

The health-check command returns exit code `0` for success and non-zero
for failure. Docker records the result and marks the container unhealthy
after the configured consecutive failures.

**Important:** A Docker health check reports health status. It does not
automatically restart a running but unhealthy container under the normal
restart-policy mechanism.

### Docker Health Check vs Kubernetes Probes

  -----------------------------------------------------------------------
  Kubernetes probe                    Purpose
  ----------------------------------- -----------------------------------
  Startup probe                       Allows a slow-starting application
                                      time to initialize

  Liveness probe                      Determines whether the container
                                      should be restarted

  Readiness probe                     Determines whether the Pod should
                                      receive Service traffic
  -----------------------------------------------------------------------

Configure Kubernetes probes explicitly in AKS. Docker `HEALTHCHECK` is
not a replacement for Kubernetes startup, liveness, or readiness probes.

## 24. Restart Policies

Restart policies define how Docker handles a container when its main
process exits.

  -----------------------------------------------------------------------
  Policy                              Behavior
  ----------------------------------- -----------------------------------
  `no`                                Do not automatically restart;
                                      default

  `always`                            Always attempt to restart after the
                                      container stops

  `unless-stopped`                    Restart unless the container was
                                      explicitly stopped

  `on-failure`                        Restart when the container exits
                                      with a non-zero exit code
  -----------------------------------------------------------------------

Examples:

``` bash
# No automatic restart
docker run -d --name payment-container --restart=no payment-app:v1

# Always restart
docker run -d --name payment-container --restart=always payment-app:v1

# Restart unless explicitly stopped
docker run -d --name payment-container --restart=unless-stopped payment-app:v1

# Restart after failures, up to five attempts
docker run -d --name payment-container --restart=on-failure:5 payment-app:v1
```

Update an existing container:

``` bash
docker update --restart=always payment-container
docker update --restart=unless-stopped payment-container
docker update --restart=no payment-container
```

Check the configured policy:

``` bash
docker inspect --format '{{.HostConfig.RestartPolicy.Name}}' payment-container
```

A restart policy responds to container exit conditions. It does not
automatically restart a container merely because its health status
becomes `unhealthy`.

For AKS, Kubernetes workload controllers and Pod restart behavior handle
recovery and replica management.

## 25. CPU and Memory Limits

Resource controls help prevent a container from consuming excessive host
resources.

### CPU limit

``` bash
docker run -d \
  --name payment-container \
  --cpus="1.5" \
  payment-app:v1
```

This sets a maximum equivalent to 1.5 CPU cores.

### CPU shares

``` bash
docker run -d \
  --name payment-container \
  --cpu-shares=1024 \
  payment-app:v1
```

CPU shares are a relative weight used when containers compete for CPU.
They are not a hard CPU limit.

### CPU quota and period

``` bash
docker run -d \
  --name payment-container \
  --cpu-period=100000 \
  --cpu-quota=150000 \
  payment-app:v1
```

Approximate CPU limit:

``` text
CPU limit = CPU quota / CPU period
          = 150000 / 100000
          = 1.5 cores
```

For most use cases, `--cpus` is simpler.

### Memory limit

``` bash
docker run -d \
  --name payment-container \
  --memory="1g" \
  payment-app:v1
```

This sets a memory limit of 1 GB. If the container exceeds its limit and
memory cannot be reclaimed, the kernel may invoke the OOM killer.

### Memory reservation

``` bash
docker run -d \
  --name payment-container \
  --memory="1g" \
  --memory-reservation="700m" \
  payment-app:v1
```

The memory reservation is a softer memory-pressure threshold. It is not
a guaranteed allocation of RAM and is not the hard maximum.

### Process limit

``` bash
docker run -d \
  --name payment-container \
  --pids-limit=100 \
  payment-app:v1
```

This limits the number of tasks in the container's PID namespace.

### Combined resource limits

``` bash
docker run -d \
  --name payment-container \
  --cpus="1.5" \
  --memory="1g" \
  --memory-reservation="700m" \
  --pids-limit=100 \
  -p 9090:8080 \
  payment-app:v1
```

Monitor resource usage:

``` bash
docker stats payment-container
```

Check whether Docker recorded an OOM kill:

``` bash
docker inspect --format '{{.State.OOMKilled}}' payment-container
```

### Docker vs Kubernetes resource configuration

Example Kubernetes Pod container resources:

``` yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "1"
    memory: "1Gi"
```

Requests and limits have Kubernetes-specific scheduling and enforcement
behavior. They are related to, but not simply interchangeable with,
Docker command-line options.

## 26. Cleanup and Prune

Docker hosts can accumulate stopped containers, unused images, networks,
volumes, and build cache. These resources can consume disk space.

Start by checking disk usage:

``` bash
df -h
docker system df
```

### Remove stopped containers

``` bash
docker ps -a
docker rm payment-container

# Remove all stopped containers
docker container prune
```

### Remove images

``` bash
docker images
docker rmi payment-app:v1

# Remove dangling images
docker image prune

# Remove images not referenced by any existing container
docker image prune -a
```

### Remove unused volumes

``` bash
docker volume ls
docker volume inspect payment-data
docker volume rm payment-data

# Remove unused anonymous volumes
docker volume prune

# Also include unused named volumes
docker volume prune -a
```

**Warning:** Volumes can contain persistent application or database
data. Verify ownership, backups, and retention requirements before
removing them.

### Remove unused networks

``` bash
docker network ls
docker network rm payment-network
docker network prune
```

### Remove build cache

``` bash
docker builder prune

# Remove all unused build cache
docker builder prune -a
```

Cleaning the build cache can make future builds slower because layers
may need to be rebuilt.

### General system cleanup

``` bash
# Remove stopped containers, unused networks, dangling images,
# and unused build cache
docker system prune

# Also remove all images not referenced by containers
docker system prune -a

# Also include unused volumes
docker system prune -a --volumes
```

Use aggressive cleanup carefully, especially on production hosts. The
`--volumes` option can remove volumes that are not currently attached to
containers, including volumes that may contain data you still need.

### `docker rm` vs `docker rmi`

  Command        Removes
  -------------- ------------
  `docker rm`    Containers
  `docker rmi`   Images

### Example: Troubleshoot a full Docker host

If a self-hosted CI/CD agent reports `no space left on device`:

``` bash
# Check host disk space
df -h

# Check Docker disk consumption
docker system df

# Inspect containers and images
docker ps -a
docker images

# Perform only approved cleanup
docker container prune -f
docker image prune -a -f
docker builder prune -a -f

# Verify available space
df -h
docker system df
```

Before automating cleanup, ensure that required images, build cache,
active workloads, and persistent data are protected by appropriate
retention policies.

------------------------------------------------------------------------

## Quick Reference: Frequently Used Docker Commands

``` bash
# Docker information
docker version
docker info

# Images
docker images
docker pull nginx
docker build -t myapp:v1 .
docker tag myapp:v1 myregistry.azurecr.io/myapp:v1
docker push myregistry.azurecr.io/myapp:v1
docker rmi myapp:v1

# Containers
docker run -d --name mycontainer -p 8080:80 nginx
docker ps
docker ps -a
docker stop mycontainer
docker start mycontainer
docker restart mycontainer
docker rm mycontainer

# Troubleshooting
docker exec -it mycontainer /bin/sh
docker logs -f --tail 100 mycontainer
docker inspect mycontainer
docker stats mycontainer

# Cleanup
docker system df
docker container prune
docker image prune
docker network prune
docker volume prune
docker builder prune
docker system prune
```

## Production Troubleshooting Checklist

When a containerized application is not working:

1.  **Check container state**

    ``` bash
    docker ps -a
    ```

2.  **Review application logs**

    ``` bash
    docker logs --tail 100 -t <container>
    ```

3.  **Inspect configuration and state**

    ``` bash
    docker inspect <container>
    ```

4.  **Check resource consumption**

    ``` bash
    docker stats
    ```

5.  **Check health status**

    ``` bash
    docker inspect --format '{{json .State.Health}}' <container>
    ```

6.  **Check port publishing**

    ``` bash
    docker port <container>
    ```

7.  **Enter the container if appropriate**

    ``` bash
    docker exec -it <container> /bin/sh
    ```

8.  **Check host disk capacity**

    ``` bash
    df -h
    docker system df
    ```

9.  **Investigate the root cause before restarting or recreating the
    container.**

------------------------------------------------------------------------

## Learning Progress

-   [x] Phase 1 -- Docker Fundamentals
-   [x] Phase 2 -- Dockerfile and Image Management
-   [x] Phase 3 -- Container Management
-   [ ] Phase 4 -- Docker Networking
-   [ ] Phase 5 -- Docker Volumes and Storage
-   [ ] Phase 6 -- Docker Compose
-   [ ] Phase 7 -- Docker Security
-   [ ] Phase 8 -- Docker CI/CD and Production Workflows
-   [ ] Phase 9 -- Real-world Troubleshooting Scenarios

*These notes cover the concepts completed so far. Continue adding each
new phase as it is studied.*
