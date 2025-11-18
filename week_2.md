# Comprehensive Docker Learning Guide

---

## Docker Fundamentals and Container Images

### Complete Docker Tutorial for Beginners and Beyond

#### 1. Understanding Docker

**What Docker Does:**

Docker provides an open-source platform for developing, packaging, distributing, and executing applications within isolated environments called containers.

A **container** represents a lightweight, self-sufficient, executable unit that bundles everything required to run a piece of software:

- Application source code
- Runtime environment
- Required libraries and dependencies
- System utilities
- Configuration settings

This bundling guarantees consistent application behavior across different environments - whether running on a developer's workstation, a QA server, or production cloud infrastructure.

---

#### 2. The Case for Containerization

**Traditional Deployment Challenges:**

- Applications and their dependencies were installed directly on the host operating system
- Dependency conflicts arose when different applications required different versions of the same library
- Replicating an environment on a new machine meant repeating the entire manual setup process

**How Docker Solves These Problems:**

- Applications run in isolated containers, preventing interference between workloads
- Each container packages its complete dependency stack, ensuring environment consistency
- Containers can be instantiated, stopped, cloned, and destroyed with simple commands

---

#### 3. Key Concepts and Components

| Concept | Description |
|---------|-------------|
| **Image** | A read-only blueprint that defines what a container is. Built from a Dockerfile. |
| **Container** | A running instance of an image. You can create, start, stop, or delete containers. |
| **Dockerfile** | A text file with instructions to build an image (e.g., which OS, dependencies, commands). |
| **Docker Engine** | The runtime that builds and runs containers. |
| **Docker Hub** | Public repository of images (like GitHub for code). |
| **Docker Compose** | Tool for defining and running multi-container applications (via docker-compose.yml). |

---

#### 4. Docker Architecture

```
+----------------------------------------+
|             Docker CLI (Client)        |
+----------------------------------------+
                ↓  talks to
+----------------------------------------+
|          Docker Daemon (Server)        |
|  - Builds, runs, and manages containers |
+----------------------------------------+
                ↓
+----------------------------------------+
|        Container Runtime Layer         |
|  - Images                              |
|  - Containers                          |
+----------------------------------------+
                ↓
+----------------------------------------+
|            Host Operating System       |
+----------------------------------------+
```

**Reference:** [medium.com](https://medium.com)

**Client-Server Model:**

- `docker` command (CLI) talks to the Docker Daemon (background service)
- The daemon does the heavy lifting (build, pull, run images)

---

#### 5. Installing Docker

**Refer:**

1. Docker documentation: [https://docs.docker.com/engine/install/ubuntu/#install-using-the-convenience-script](https://docs.docker.com/engine/install/ubuntu/#install-using-the-convenience-script)
2. Search for convenience script

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

**After installation:**

```bash
docker --version
docker run hello-world
```

**Linux Installation:**

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl enable docker
sudo systemctl start docker
docker --version
```

---

#### 6. Basic Docker Commands

| Task | Command | Description |
|------|---------|-------------|
| Check version | `docker --version` | Verify Docker installation |
| Run a container | `docker run hello-world` | Test setup |
| List containers | `docker ps` | Active containers |
| List all (incl. stopped) | `docker ps -a` | All containers |
| List images | `docker images` | Installed images |
| Pull image | `docker pull nginx` | Download from Docker Hub |
| Run interactive | `docker run -it ubuntu bash` | Open terminal inside Ubuntu |
| Stop container | `docker stop <container_id>` | Graceful stop |
| Remove container | `docker rm <container_id>` | Delete container |
| Remove image | `docker rmi <image_id>` | Delete image |

---

### Docker Images Explained

A Docker image serves as a **read-only, multi-layered blueprint** for instantiating Docker containers.

Images encapsulate all components necessary to execute an application - the source code, runtime environment, system libraries, environment variables, and configuration data.

---

### Understanding the Layered Filesystem Architecture

Docker images utilize a **layered architecture**, with each layer stacked upon the previous using union filesystem technology (implementations include OverlayFS, AUFS, or Btrfs).

Individual layers capture specific filesystem modifications (file additions, changes, or deletions).

**Illustration:**

```dockerfile
FROM ubuntu:22.04           → Establishes the base layer
RUN apt-get install nginx -y → Creates an additional layer
COPY . /var/www/html        → Generates another layer
CMD ["nginx", "-g", "daemon off;"] → Adds metadata layer
```

Dockerfile instructions like `RUN`, `COPY`, and `ADD` each generate a distinct layer in the resulting image.

---

### Visual: Docker Image Layer Architecture

```
           +------------------------------------+
           | CMD / ENTRYPOINT (metadata layer)  |
           +------------------------------------+
           | COPY app files / configs           |
           +------------------------------------+
           | RUN apt-get install nginx          |
           +------------------------------------+
           | FROM ubuntu:22.04 (Base OS Layer)  |
           +------------------------------------+
                    ↑
              Read-only Layers
```

When you start a container, Docker adds a **read-write layer** on top of these read-only layers:

**Container View:**

```
           +------------------------------------+
           | Writable Container Layer (diffs)   | ← changes while running
           +------------------------------------+
           | Read-only Image Layers (base img)  |
           +------------------------------------+
```

---

### How Union File System Works

- UnionFS merges all these layers into a single unified view
- If a file exists in multiple layers, Docker uses the topmost copy (copy-on-write mechanism)
- If a file is modified or deleted in a container:
  - It's first copied from the read-only layer into the writable layer
  - Modifications happen only in the writable layer

---

### Where Are Docker Images Stored?

Depends on the storage driver and operating system.

#### On Linux (default: overlay2)

Images and layers are stored under:

```
/var/lib/docker/overlay2/
```

**Structure:**

```
/var/lib/docker/
├── overlay2/
│   ├── <layer_id>/
│   │   ├── diff/       ← actual filesystem changes
│   │   ├── lower/      ← references to parent layers
│   │   └── work/       ← temp area used by OverlayFS
├── image/
│   └── overlay2/
│       ├── imagedb/
│       │   └── content/sha256/   ← image metadata
│       └── layerdb/              ← layer relationships
```

---

### Inspecting Layers

You can view layers and their digests using:

```bash
docker image inspect <image_name> --format='{{json .RootFS.Layers}}' | jq
```

Or list all layers:

```bash
docker history <image_name>
```

**Example output:**

```
IMAGE          CREATED BY                          SIZE
<missing>      /bin/sh -c #(nop)  CMD ...          0B
<missing>      /bin/sh -c apt-get install nginx... 25MB
<missing>      /bin/sh -c apt-get update           1.2MB
<missing>      /bin/sh -c #(nop)  FROM ubuntu:22.04
```

Each line = one layer.

---

### Layer Reuse and Caching

- Docker uses **content-addressable storage** — layers are identified by SHA256 hashes
- If two images use the same base layers, Docker does not duplicate them
- This makes builds faster and space-efficient

---

---

## Creating Docker Images

### Part 1: Introduction — What Is a Docker Image?

A Docker image is (more than) a blueprint for a container. It includes the actual state executed more than the blueprint. It's a **read-only, layered filesystem** built using a Dockerfile.

When you run an image with `docker run`, Docker creates a **container** — a running instance with a writable layer on top of the image.

---

### Part 2: Dockerfile Fundamentals

A Dockerfile is a **recipe** that defines how your image is built.

**Here's a minimal example:**

```dockerfile
# Simple Dockerfile Example
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["python", "app.py"]
```

Let's break down each instruction.

---

#### 1. FROM — Base Image

**Syntax:**

```dockerfile
FROM <image>[:<tag>]
```

- It specifies the base image (starting point)
- Every image must start with a `FROM` (except for scratch images)
- `ARG` is the only command that can be before `FROM`. But that is rarely used.

**Examples:**

```dockerfile
FROM ubuntu:22.04
FROM python:3.12-slim
FROM node:20-alpine
```

**Best Practices:**

- Use lightweight images (`-alpine`, `-slim`) to reduce image size
- Always pin versions (e.g., `python:3.12-slim`) for reproducibility
- Use `scratch` for building minimal images (for Go, Rust, etc.)

---

#### 2. RUN — Execute Commands During Build

**Syntax:**

```dockerfile
RUN <command>
RUN ["executable", "param1", "param2"]
```

- Used to install software, set up environment, or configure files
- It creates a new image layer

**Example:**

```dockerfile
RUN apt-get update && apt-get install -y curl
RUN pip install flask
```

**Best Practices:**

- Combine related commands to reduce image layers:

```dockerfile
RUN apt-get update && apt-get install -y curl python3-pip && rm -rf /var/lib/apt/lists/*
```

- Always clean up caches and temporary files
- Use multi-stage builds for smaller final images

---

#### 3. CMD — Default Command to Run in Container

**Syntax:**

```dockerfile
CMD ["executable", "param1", "param2"]  # exec form (recommended)
CMD command param1 param2               # shell form
```

- Defines the default command that runs when the container starts
- You can override it using `docker run <image> <your_command>`

**Example:**

```dockerfile
CMD ["python", "app.py"]
```

**Best Practices:**

- Always use JSON (exec) form — avoids spawning an extra shell
- Only one `CMD` per Dockerfile — the last one overrides others

---

#### 4. ENTRYPOINT — Fixed Main Command

**Syntax:**

```dockerfile
ENTRYPOINT ["executable", "param1", "param2"]
```

- Used to define the main application that should always run
- `CMD` is often used to provide default arguments to `ENTRYPOINT`

**Example:**

```dockerfile
ENTRYPOINT ["python", "app.py"]
```

Now even if you run:

```bash
docker run myapp arg1
```

it executes:

```
python app.py arg1
```

**Best Practice:** Use `ENTRYPOINT` for your main app and `CMD` for its arguments.

---

#### 5. Combining ENTRYPOINT and CMD

You can use both together for flexibility.

**Example:**

```dockerfile
FROM ubuntu:22.04
ENTRYPOINT ["echo"]
CMD ["Hello, World!"]
```

If you run:

```bash
docker run myimage
```

**Output →** `Hello, World!`

If you override CMD:

```bash
docker run myimage Goodbye
```

**Output →** `Goodbye`

**Concept:**

- `ENTRYPOINT` = Fixed executable
- `CMD` = Default argument

---

#### 6. ADD and COPY — Copying Files into the Image

Both copy files from host → image, but they differ slightly.

##### COPY

Simplest and most common — just copies files/directories.

```dockerfile
COPY requirements.txt /app/
COPY . /app
```

**Best Practice:** Use `COPY` whenever possible — it's predictable.

##### ADD

Adds files and supports:

- Remote URLs
- Automatic tar extraction

```dockerfile
ADD https://example.com/file.tar.gz /tmp/
ADD myapp.tar.gz /app/
```

**Best Practice:** Use only when you need those extra features. Don't use `ADD` for normal local file copies — it's less transparent.

---

#### 7. ENV — Set Environment Variables

**Syntax:**

```dockerfile
ENV <key>=<value>
```

**Example:**

```dockerfile
ENV APP_ENV=production
ENV PORT=8080
```

Used to configure runtime environment for your app.

**Best Practices:**

- Use `ENV` for config that shouldn't change often
- Use `docker run -e KEY=value` for dynamic values

---

### Part 3: Building a Real-World Docker Image Example

Let's build a Flask web app image — production ready.

**Directory structure:**

```
flask-app/
├── app.py
├── requirements.txt
└── Dockerfile
```

**app.py:**

```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    return "Hello from Docker!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
```

**requirements.txt:**

```
flask==3.0.2
```

**Dockerfile:**

```dockerfile
# Stage 1: Base
FROM python:3.12-slim

# Set working directory
WORKDIR /app

# Copy dependency file first for caching
COPY requirements.txt .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the source code
COPY . .

# Set environment variables
ENV PORT=8080

# Expose port
EXPOSE 8080

# Use entrypoint and cmd
ENTRYPOINT ["python"]
CMD ["app.py"]
```

**Build and Run:**

```bash
docker build -t flask-app:latest .
docker run -p 8080:8080 flask-app
```

Access at → http://localhost:8080

---

### Part 4: Docker Image Best Practices

| Category | Best Practice | Why |
|----------|---------------|-----|
| Base Image | Use minimal images (`-alpine`, `-slim`) | Reduces size and attack surface |
| Layers | Combine related RUNs | Fewer layers = smaller image |
| Caching | Copy dependency files early | Avoids reinstalling packages unnecessarily |
| Cleanup | Remove caches (`rm -rf /var/lib/apt/lists/*`) | Prevents bloat |
| Security | Use non-root user (`USER appuser`) | Prevents privilege escalation |
| Scanning | Use `docker scan` or Trivy | Detects vulnerabilities |
| Secrets | Don't hardcode passwords or tokens | Use environment variables or Docker secrets |
| Versioning | Pin base images and dependencies | Ensures reproducibility |
| Multi-stage Builds | Use multiple stages to reduce size | Only final stage goes to production |
| Healthcheck | Add HEALTHCHECK instruction | Detect and auto-restart unhealthy containers |

**Example — Secure Image Setup:**

```dockerfile
FROM python:3.12-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt && \
    useradd -m appuser

COPY . .
USER appuser
EXPOSE 8080
ENTRYPOINT ["python"]
CMD ["app.py"]
```

✅ Runs as non-root  
✅ Minimal image  
✅ Cached dependency installation

---

### Part 5: Bonus — Inspecting and Analyzing Your Image

**List image layers:**

```bash
docker history flask-app
```

**Inspect metadata:**

```bash
docker inspect flask-app
```

**Scan for vulnerabilities:**

```bash
docker scan flask-app
```

or use Trivy:

```bash
trivy image flask-app
```

**Detailed reference:**

1. Refer to my repository: [https://github.com/vilasvarghese/docker-k8s/tree/master/dockerfiles](https://github.com/vilasvarghese/docker-k8s/tree/master/dockerfiles)
2. Command to use:

```bash
docker build -t <image name in lower case> -f <file name> .
```

---

---

## Deep Dive into Docker Containers

### Understanding Container Internals

**Topics Covered:**

- Container architecture and internals explained in depth

---

### 1. The Ephemeral Nature of Containers

At its core, a container consists of:

> **a standard Linux process combined with an isolated, temporary filesystem**

The filesystem components (read-only image layers plus the writable container layer) persist only during the container's runtime.

**Critical Concept:**

When the primary container process terminates → the container halts → the writable layer is discarded → the container ceases to exist.

This behavior makes containers inherently **stateless** and **ephemeral** - a fundamental design principle.

---

### 2. Containers as Host Processes

Executing:

```bash
docker run nginx
```

Docker does NOT spin up a virtual machine.

Instead, it spawns a **regular Linux process** on the host system, but with **kernel namespace isolation** applied.

**Diagram:**

```
Host OS
│
├── systemd (PID 1)
├── sshd
├── containerd
│    └── containerd-shim
│         └── nginx   <-- THIS IS THE CONTAINER!
```

The "container" is simply the nginx process running under isolation.

---

### 3. Why Container Isolation = Pseudo-Isolation

**Namespaces** hide parts of the world  
**Cgroups** limit resource usage

**BUT:**

- All containers share the same host kernel
- All container processes appear in the host's `ps -ef`
- A root user inside the container is not a real root (User Namespace)
- A process inside a container can't break out normally, but under kernel vulnerabilities it can escape, because it's not a VM

**Thus:**

> ❌ Containers ≠ Virtual Machines  
> ✅ Containers = Regular Processes with illusions

That's why we call it **process-level isolation**, not OS-level isolation.

---

### 4. Understanding containerd, shim, runc

Modern container architecture:

```
docker --> containerd --> shim --> runc --> your process
```

**containerd:**

- Long-running daemon
- Manages containers
- Handles images, snapshots, networking

**containerd-shim:**

- One shim per running container
- Acts as parent for container process
- Allows containerd to restart without killing containers

**runc:**

- The actual runtime
- Uses Linux kernel syscalls (`clone`, `unshare`, `pivot_root`)
- Sets up namespaces & cgroups
- Starts the main process inside the new isolated environment

**Diagram:**

```
                 +--------------------------+
 docker client   |    Docker Engine (API)  |
                 +-----------+--------------+
                             |
                             v
                 +--------------------------+
                 |       containerd         |
                 +-----------+--------------+
                             |
            (one per container)
           +-----------------------+
           | containerd-shim       |
           +-----------+-----------+
                       |
                       v
                 +-----------+
                 |   runc    |
                 +-----+-----+
                       |
                       v
             +---------------------+
             | Your container app  |
             |   (e.g., nginx)     |
             +---------------------+
```

---

### 5. Process Tree Explains Container Behavior

Containers behave like this:

1. A container is started by **containerd-shim**
2. Shim launches **runc**
3. runc sets up namespaces
4. runc starts the container's main process, e.g., `/usr/sbin/nginx`

**Process Tree Example:**

```bash
$ pstree -pl
containerd(233)
  └── containerd-shim(9421)
        └── nginx(9422)
             ├── nginx worker(9423)
             └── nginx worker(9424)
```

**IMPORTANT:**

- The main process inside the container becomes **PID 1** in the container's PID namespace
- But on the host, it is just another process (like 9422)

---

### 6. Why killing the main process stops the container

Because:

> **The container lifecycle = lifecycle of its PID 1**

If PID 1 exits in the container namespace:

1. containerd-shim detects process exit
2. shim notifies containerd
3. containerd marks container as stopped
4. writable layer is discarded
5. networking is removed
6. cgroups cleaned
7. container disappears

**Example:**

```bash
docker kill <container>
```

This sends `SIGKILL` to PID 1.  
Container stops instantly.

---

### 7. Why containers are ephemeral (with diagrams)

Each container has:

- a read-only image
- a temporary writable layer

**Diagram:**

```
Image Layers (read-only)
  layer 1
  layer 2
  layer 3
-------------------------
Container Writable Layer (deleted on stop)
  /var/log/app.log
  /tmp/files
-------------------------
Running Process
```

When container stops → writable layer is deleted → all state lost.

**Thus:**

> ⚠️ Container data disappears unless stored in:
> - Volumes
> - Bind mounts
> - External storage (DB, S3, etc.)

---

### 8. Why containers appear like isolated machines

Namespaces create illusions:

**PID Namespace:**
- Container process sees itself as PID 1

**Network Namespace:**
- Container sees its own:
  - eth0
  - IP address
  - routing table

**Mount Namespace:**
- Container sees its own root filesystem

**UTS Namespace:**
- Container sees its own hostname

**IPC Namespace:**
- Own shared memory

**User Namespace:**
- Root inside container ≠ root on host

---

### 9. Why containers start so fast

Because:

- ❌ No kernel boot
- ❌ No virtual hardware
- ❌ No BIOS
- ❌ No init system unless you add one

Containers start a single process:

> **runc → clone syscall → process runs**

**Start time:** ~50ms  
**VMs take:** tens of seconds

---

### 10. Why containers are light

Containers share:

- The host kernel
- The host OS
- Libraries (optional)
- CPU scheduler
- Memory management

Only the **filesystem + process isolation** is unique.

---

### 11. Why containers fail if the main process exits

Because **a container = one main process**.

**Examples:**

- nginx dies → container dies
- `python app.py` exits → container exits
- `sleep 5` completes → container exits immediately

This confuses beginners.

Containers need:

- process managers (supervisord)
- or multi-process apps designed properly

---

### 12. Summary in 10 bullet points

1. A container is just a **process + isolation**
2. It runs on the **host OS**, not in a VM
3. Isolation is via **namespaces**
4. Resource limits via **cgroups**
5. Process started by **runc**, managed by **containerd-shim**
6. The container's root process is **PID 1** in its namespace
7. If PID 1 dies → container stops
8. Writable layer is temporary → **ephemeral**
9. Isolation is not strong like a VM → **"pseudo-isolation"**
10. All container processes visible in host `ps -ef`

---

### CONTAINER INTERNALS — A COMPLETE TECHNICAL BREAKDOWN

#### 1. Demystifying Containers

What a container is **NOT:**

- Not a virtual machine
- Not a lightweight operating system
- Not some form of magic

What a container actually **IS:**

> **An ordinary Linux process running with kernel-level isolation mechanisms applied.**

That's the fundamental truth.

**Why does a container appear to be an independent system?**

Because it possesses:

- An isolated user namespace
- Separate inter-process communication (IPC) space
- Its own filesystem view
- Dedicated network stack and interface
- Independent hostname configuration
- Isolated process tree (PID namespace)
- Enforced resource constraints

Importantly, none of these capabilities require a separate operating system.

Everything is achieved through Linux kernel features:

- ✔ Namespaces (for isolation)
- ✔ Control Groups/cgroups (for resource limits)
- ✔ Chroot and filesystem overlays (for filesystem isolation)
- ✔ Linux Capabilities (for privilege management)
- ✔ Seccomp profiles (for syscall filtering - optional)

---

#### 2. Why a container is just a process

Normally, when you run a process:

```bash
$ python app.py
```

the process shares:

- host network interfaces (eth0)
- host filesystem
- host PID number space
- host users
- host resources

In a container:

```bash
docker run python:3.11
```

Docker creates a new process:

- an instance of `containerd-shim-runc-v2`
- `python` (inside container) → but still a Linux process on host

But before launching it, Docker enables isolation:

- ✔ PID namespace
- ✔ NET namespace
- ✔ UTS namespace
- ✔ MOUNT namespace
- ✔ USER namespace
- ✔ IPC namespace

Because of these namespaces, the process sees a **fake world**.

---

#### 3. The Magic Behind Containers: Linux Namespaces

Think of namespaces like **AR (Augmented Reality) goggles**.

Each namespace puts a filter on what the process can see.

Let's break down the namespaces.

---

##### 3.1 PID Namespace (Process ID Isolation)

**Without namespace:**

```
Host Processes:
1 systemd
22 sshd
300 nginx
4212 python
```

**Inside a container:**

```bash
/ # ps
PID   Command
1     python
7     bash
12    app
```

The container sees its own process as **PID 1**.

> ✅ This makes the container feel like its own operating system.

**Drawing:**

```
+------------------ Host PID namespace -------------------+
| 1 systemd   22 sshd   300 nginx   4212 python(container) |
+----------------------------------------------------------+
                    |
                    | <--- PID namespace isolation
                    v
+--------------- Container PID namespace ---------------+
| PID 1 = python   PID 7 = bash   PID 12 = app         |
+-------------------------------------------------------+
```

---

##### 3.2 Network Namespace

Each container gets its own:

- network stack
- IP address
- routing table
- firewall rules

But the host only sees a **veth pair**.

**Drawing:**

```
+---------------- Host ----------------+
| veth0 <======> docker0 bridge        |
+--------------------------------------+

Inside Container:
+---------------- Container -----------+
| eth0 -> 172.17.0.2                   |
+--------------------------------------+
```

This is why containers have their own IPs.

---

##### 3.3 Mount Namespace (Filesystem Isolation)

Each container sees its own root filesystem (`/`).

But under the hood, Docker is doing:

- OverlayFS layers
- Chroot jail
- Bind mounts for volumes

**Host filesystem:**

```
/
├── bin
├── usr
└── home
```

**Container filesystem:**

```
/ (overlay)
├── bin
├── usr
└── app
    └── your files
```

Different root = feels like a different machine.

---

##### 3.4 UTS Namespace (Hostname Isolation)

Lets a container have its own:

- hostname
- domain name

So inside container:

```
hostname = web-app
```

But host's hostname is:

```
hostname = ip-10-0-0-12
```

---

##### 3.5 IPC Namespace (Shared Memory Isolation)

Containers get their own:

- semaphores
- shared memory segments

---

##### 3.6 USER Namespace

Allows containers to run as:

- **root inside the container**
- but mapped to a **non-root UID** on the host

---

#### 4. CGroups – Controlling Resources

**Namespaces** = isolation  
**Cgroups** = resource limits

Cgroups limit:

- CPU
- Memory
- Disk I/O
- PIDs

**Example:**

- Limit container to 256MB RAM
- Limit container to 0.5 CPU

If you run too many processes:

> cgroups prevents container from using more than allowed

**Drawing:**

```
+----------------- Host Resources -----------------+
| CPU: 8 cores   RAM: 32GB   I/O: 1GB/s            |
+--------------------------------------------------+
       |               |               |
       v               v               v
+----------+  +-----------+  +------------------+
| cgroup A |  | cgroup B  |  | cgroup C         |
| CPU 1    |  | CPU 0.5   |  | CPU 0.2          |
| RAM 2GB  |  | RAM 256MB |  | RAM 128MB        |
+----------+  +-----------+  +------------------+
```

---

#### 5. So How Does Docker Create a Container?

**Step-by-step:**

1. Pull an image
2. Unpack filesystem layers (OverlayFS)
3. Create cgroups for limits
4. Create namespaces
5. chroot into the new root filesystem
6. Start the process (e.g., python)

So `docker run`:

```bash
docker run nginx
```

is actually:

```
create-net-namespace
create-mount-namespace
create-pid-namespace
apply-cgroups
chroot to overlayfs
launch /usr/sbin/nginx
```

---

#### 6. Why your normal programs DO NOT feel like containers

Your normal programs:

- share host network
- share host filesystem
- share host hostname
- share host PID tree
- share all CPU/RAM

Containers **hide** all of that.

---

#### 7. VM vs Container (Deep Difference)

**VM Architecture:**

```
Hardware
   │
Hypervisor
   │
Guest OS (Linux/Windows)
   │
Your App
```

**Container Architecture:**

```
Hardware
   │
Linux Kernel
   │
Your App (isolated using namespaces + cgroups)
```

> Docker does NOT run a separate kernel → only processes.

---

---

## Docker Volumes and Persistent Storage

### Mastering Docker Volumes - In-Depth Tutorial

#### Understanding the Data Persistence Challenge

Container characteristics that affect data storage:

- Containers are inherently ephemeral
- They utilize a Union filesystem architecture
- They consist of read-only image layers topped with a writable layer

When you stop and remove a container, its writable layer gets deleted, meaning any data written to paths like:

- `/var/lib/mysql`
- `/usr/share/nginx/html`
- `/app/logs`

will be **permanently lost**.

> ✅ To preserve data beyond the container's lifespan → implement **volumes** or **bind mounts**

**Important Note:** Data persists while a container is merely stopped (not removed).

---

### Docker Storage Options

Docker provides **four** distinct storage mechanisms:

1. **Anonymous volumes** - Docker-managed, auto-generated names
2. **Named volumes** - Docker-managed with user-specified names
3. **Bind mounts** - Direct host filesystem mapping
4. **tmpfs mounts** - In-memory storage (RAM-based)

Let's examine each storage type in detail.

---

### Anonymous Volume

✅ Created automatically when a container needs storage  
✅ Docker assigns a random name like: `d3c9248bc5a8f9301a6e...`

**Use Case:**

- Short-lived containers
- When you don't care about the volume name
- Automatically cleaned when container is removed (only with `--rm`)

**Example:**

```bash
docker run -d \
  -v /data \
  --name app1 \
  nginx
```

Here `/data` is mounted as an anonymous volume.

**View volumes:**

```bash
docker volume ls
```

You'll see something like:

```
local     d3c9248bc5a8f9301a6e
```

---

### Named Volume

✅ Explicitly created by the user  
✅ Managed by Docker  
✅ Exists even if container is removed  
✅ Better for production storage

**Example – Create a named volume:**

```bash
docker volume create mydata
```

**Use it in a container:**

```bash
docker run -d \
  -v mydata:/var/lib/mysql \
  --name mysql \
  mysql:8
```

**Data persists even after destroying container:**

```bash
docker rm -f mysql
docker run -d -v mydata:/var/lib/mysql mysql:8
```

The DB still has old data.

**Useful for:**

- Databases
- Uploads folder
- Application persistent storage

---

### Bind Mount

✅ Host directory is directly mounted inside container

**Format:**

```
-v /host/path:/container/path
```

**Example:**

```bash
docker run -d \
  -v $(pwd)/website:/usr/share/nginx/html \
  -p 8080:80 \
  nginx
```

Changes on your host immediately reflect in container → useful for development.

**Use Cases:**

- Local development (auto-reload)
- Logging (map `/var/log`)
- Config files
- Mapping secrets/certs

**Characteristics:**

- Host controls the directory
- Faster access for dev environments
- Not recommended for production unless needed
- Requires absolute paths

---

### tmpfs Mount

✅ Mounts a directory into RAM – not stored in disk  
✅ Very fast  
✅ Data is temporary and disappears when container stops

**Used for:**

- Highly sensitive data
- Caches
- Temporary files

**Example:**

```bash
docker run -d \
  --mount type=tmpfs,target=/cache \
  nginx
```

Or using `-v` syntax:

```bash
docker run -d \
  --tmpfs /cache \
  nginx
```

**tmpfs Characteristics:**

- Extremely fast (RAM)
- Not persistent
- Useful for security

---

### Comparison Table

| Type | Persistent? | Stored Where? | Use-case | Example |
|------|-------------|---------------|----------|---------|
| **Anonymous Volume** | Yes | `/var/lib/docker/volumes/...` | Temporary storage | `-v /data` |
| **Named Volume** | Yes | `/var/lib/docker/volumes/mydata/` | DB & persistent storage | `-v mydata:/var/lib/mysql` |
| **Bind Mount** | Host directory | Host filesystem | Development, logs | `-v $(pwd):/app` |
| **tmpfs** | No (RAM only) | RAM | Cache, security, speed | `--tmpfs /cache` |

---

### Where Docker Stores Volume Data? (Important for Interviews)

**Default directory:**

```
/var/lib/docker/volumes/
```

**Inside:**

```
mydata/_data/
```

Docker manages the folder, permissions, metadata.

**Bind mounts** are NOT stored here (they point to a host path).

---

### Real-World Use Cases

**✔ Named volume:**

- MySQL, MongoDB, PostgreSQL, Redis
- Media storage
- File uploads

**✔ Bind mount:**

- Live development syncing code
- Configuration injection
- Host logs collection

**✔ tmpfs:**

- Fast temporary storage
- Sensitive security info
- Build caches

**✔ Anonymous volume:**

- Temporary test containers
- Scratch containers
- Disposable services

---

### Examples Using Each Type

#### 1. Anonymous Volume Example

```bash
docker run -d \
  -v /var/log/app \
  myapp
```

**Check volume:**

```bash
docker volume ls
```

**Inspect:**

```bash
docker volume inspect <id>
```

---

#### 2. Named Volume Example

```bash
docker volume create mydb
```

```bash
docker run -d \
  -v mydb:/var/lib/mysql \
  mysql:8
```

---

#### 3. Bind Mount Example

**Host directory required:**

```bash
mkdir website
echo "Hello" > website/index.html
```

**Run:**

```bash
docker run -d \
  -v $(pwd)/website:/usr/share/nginx/html \
  -p 8080:80 \
  nginx
```

**Visit:** http://localhost:8080

Change file → hot reload.

---

#### 4. tmpfs Example

```bash
docker run -d \
  --tmpfs /secret \
  busybox sh -c "echo hi > /secret/msg && sleep 1000"
```

**Check inside:**

```bash
docker exec -it <id> cat /secret/msg
```

Stop container → data gone.

---

### Final Summary

| Feature | Anonymous | Named | Bind Mount | tmpfs |
|---------|-----------|-------|------------|-------|
| Data persists | ✔ | ✔ | On host | No |
| Managed by Docker | ✔ | ✔ | No | ✔ |
| Best for DB | No | ✔ | No | No |
| Best for Development | No | No | ✔ | No |
| Best for temporary secure data | No | No | No | ✔ |

---

---

## Docker Networking Concepts

### Complete Docker Networking Tutorial

#### 1. IP Addressing Basics

**Definition: A unique, routable identifier assigned to network devices operating under the IP protocol standard**

---

#### 2. Network Interface Cards (NICs)

**Overview:**

A Network Interface Card (also called an Ethernet card) represents the physical hardware component enabling network connectivity for a computer.

**NIC Responsibilities:**

- Transforms digital data into electrical signals for transmission (OSI Layers 1 & 2)
- Appends MAC addresses to outgoing frames
- Implements CSMA/CD (Carrier Sense Multiple Access with Collision Detection) protocol
- Manages both transmission and reception of network frames

**NIC Categories:**

- Wired adapters (featuring RJ45 ethernet ports)
- Wireless adapters (Wi-Fi capable)

**NIC Significance:**

All network traffic from your system - whether from containers, virtual machines, pods, or applications - ultimately passes through the NIC to communicate with external networks.

---

#### 3. Ethernet Cable

**What is it?**

A physical cable used to connect computers, switches, routers.

**Common types:**

- **Cat5e** – 1 Gbps
- **Cat6** – 10 Gbps up to 55 meters
- **Cat6a** – 10 Gbps up to 100 meters
- **Cat7/8** – Higher speeds (datacenters)

**What it carries?**

Ethernet cables carry electrical signals representing bits.

---

#### 4. Network Switch

**What is a switch?**

A Layer-2 device that connects multiple devices within the same LAN.

**What it does?**

- Forwards Ethernet frames based on MAC addresses
- Maintains a MAC Address Table
  - Example: IP 10.0.0.5 has MAC aa:bb:cc:dd:ee:ff and lives on port 3
- Reduces collisions
- High-speed packet switching (hardware-based)

**How a switch works?**

1. Device A sends a frame to B
2. Switch reads the destination MAC
3. Looks up in MAC table
4. Forwards frame only to that port (not to all)

This is why switches are much faster than hubs.

---

#### 5. ARP Protocol (Address Resolution Protocol)

**What is ARP?**

ARP maps **IP address → MAC address** in a local network.

**Why is ARP used?**

NICs only understand MAC addresses, but applications use IP addresses.

So we need a translation mechanism.

**Process:**

If machine A wants to talk to machine B:

1. A broadcasts: `"Who has 192.168.1.20? Tell 192.168.1.10"`
2. B replies: `"192.168.1.20 is at aa:bb:cc:dd:ee:11"`
3. A stores this in ARP cache & sends packet

**ARP Table Example:**

| IP Address | MAC Address |
|------------|-------------|
| 192.168.1.5 | aa:bb:cc:dd:ee:ff |
| 192.168.1.20 | 11:22:33:44:55:66 |

---

#### 6. Gateway

**What is a gateway?**

A gateway is the router through which your system sends traffic destined outside its subnet.

**Why do we need it?**

Your system can only directly communicate with devices inside the same subnet.

If traffic is going outside the subnet, it is sent to the **default gateway**.

**Example:**

- Your laptop IP: `192.168.1.10/24`
- Destination IP: `8.8.8.8`

Since `8.8.8.8` is outside your `/24` network, your system forwards the packet to the gateway (say `192.168.1.1`).

---

#### 7. DNAT & SNAT (NATing)

**NAT = Network Address Translation**

Used to modify IPs/ports at the network boundary.

##### a) SNAT / MASQUERADE

**Source NAT** changes the source IP of outgoing packets.

**Use Case:** Private IP → Internet communication

**Example:**

- Packet from `192.168.1.10` (private IP) goes out to the internet
- Router changes source IP → public IP (e.g., `14.139.22.1`)

**Why?**

Private IPs are not routable on internet.

##### b) DNAT

**Destination NAT** changes the destination IP of incoming traffic.

**Use Case:** Port forwarding / load balancing

**Example:**

- Packet coming to public IP `14.139.22.1:80`
- Router rewrites destination IP → `192.168.1.50:80` (web server)

---

#### 8. Subnetting

**What is subnetting?**

The process of dividing a large network into smaller networks.

**Why subnet?**

- Improve security
- Reduce broadcast domains
- Efficient IP allocation
- Better network control

**Subnetting Example:**

Network: `192.168.1.0/24`

Dividing it into 4 subnets (`/26`):

| Subnet | Range | Host Count |
|--------|-------|------------|
| Subnet 1 | 192.168.1.0–63 | 62 hosts |
| Subnet 2 | 192.168.1.64–127 | 62 hosts |
| Subnet 3 | 192.168.1.128–191 | 62 hosts |
| Subnet 4 | 192.168.1.192–255 | 62 hosts |

**CIDR notation:**

- `/24` → 255.255.255.0 (256 IPs)
- `/25` → 255.255.255.128 (128 IPs)
- `/26` → 255.255.255.192 (64 IPs)

---

Docker networking allows containers to communicate with each other, with the host, and with external networks. Understanding how Docker networking works is crucial for microservices, distributed systems, and DevOps workflows.

Docker uses Linux networking primitives like:

- Network namespaces
- Virtual Ethernet pairs (veth)
- Linux bridges
- iptables / NAT
- Overlay networks

Let's break everything down step-by-step.

---

### 1. What is a Network Namespace?

Every Docker container runs inside a **network namespace**, which provides:

- Its own network interface
- Its own routing table
- Its own firewall rules
- Isolation from other containers

**Diagram: Container + Namespace**

```
+-------------------------+
| Docker Container        |
|-------------------------|
| Network Namespace       |
|   - eth0 (private veth) |
|   - routing table       |
+-------------------------+
```

Namespaces ensure containers believe they have their own network stack.

---

### 2. veth Pairs (virtual ethernet cables)

Docker connects containers to networks using **veth pairs**.

A **veth pair** is like a virtual cable with two ends.

- One end goes inside the container (`eth0`)
- The other end goes to Docker's bridge (`vethXYZ`)

**Diagram: veth pair**

```
[Container eth0] <----> [veth0-br] ---- (bridge)
```

---

### 3. Docker Bridge Network (bridge)

When you install Docker, it creates a default network:

```
docker0  (a Linux bridge)
```

This is like a **virtual switch**.

**Diagram: Bridge Network**

```
                docker0 bridge
        +--------------------------------+
        |        172.17.0.1/16           |
        |   +-----------+  +------------+|
        |   | veth-c1   |  | veth-c2    ||
        +---+-----------+--+------------+
             |eth0            |eth0
          +--+--+           +--+--+
          | C1  |           | C2  |
          +-----+           +-----+
```

**Features:**

- Containers can talk to each other
- Containers get internal IPs
- NAT (iptables) allows containers to reach the outside internet

---

### 4. Types of Docker Networks

Docker has **5 main network types:**

| Network Type | Key Use Case |
|--------------|--------------|
| **bridge** | default; containers communicate internally |
| **host** | container shares host's network stack |
| **none** | no networking; full isolation |
| **overlay** | multi-host communication (Swarm, Kubernetes) |
| **macvlan** | containers get their own MAC + real LAN presence |

Let's explain each.

---

### 5. Bridge Network (default)

Used for most local development/docker-compose setups.

**Create your own bridge network:**

```bash
docker network create mynet
```

**Run containers inside it:**

```bash
docker run -d --name app1 --network mynet nginx
docker run -d --name app2 --network mynet busybox
```

Containers can reach each other by name:

```bash
ping app1
```

---

### 6. Host Network

Container shares host network directly.

```bash
docker run --network host nginx
```

- No isolation
- Best performance (zero NAT)
- Used for performance-driven services (Prometheus, CNI plugins)

---

### 7. None Network

A container with no network:

```bash
docker run --network none alpine
```

Totally isolated.

**Used for:**

- Secure batch jobs
- Specialized use-cases

---

### 8. Overlay Network (multi-host networking)

Used when containers on different hosts must communicate.

```bash
docker network create -d overlay myoverlay
```

**Works with:**

- Docker Swarm
- Kubernetes (CNI handles it differently)

**Diagram:**

```
Host1                          Host2
+-----------+                 +-----------+
| Container | <-- Overlay --> | Container |
+-----------+                 +-----------+
```

Overlay networks use:

- VXLAN encapsulation
- Distributed key-value store for state

---

### 9. Macvlan Network

Gives each container a unique MAC address. Appears as real machines on LAN.

```bash
docker network create -d macvlan ...
```

**Used when:**

- You want containers visible to network like real servers
- Need DHCP or broadcast

---

### 10. How Does a Container Access the Internet? (NAT)

Docker configures iptables:

```bash
iptables -t nat -A POSTROUTING -s 172.17.0.0/16 ! -o docker0 -j MASQUERADE
```

**Meaning:**

- Container outbound traffic goes to `docker0`
- Docker NATs it to host IP
- Internet responds to host, traffic routed back into container

**Diagram:**

```
[Container] -> docker0 -> host eth0 -> Internet
                        NAT
```

---

### 11. Port Mapping (-p)

```bash
docker run -p 8080:80 nginx
```

**Meaning:**

- Host port 8080 → Container port 80

**Diagram:**

```
Internet --> host:8080 --> container:80
```

Docker uses:

- iptables DNAT rules
- virtual bridge forwarding

---

### 12. Inspecting Docker Networks

**Check networks:**

```bash
docker network ls
```

**Inspect:**

```bash
docker network inspect bridge
```

**See container network details:**

```bash
docker inspect container_name
```

---

### 13. Custom Bridge Network vs Default Bridge

**Default bridge limitations:**

- ❌ No DNS-based service discovery
- ❌ You must link containers or use IPs

**Custom bridge advantages:**

- ✅ Built-in DNS service discovery
- ✅ Better isolation
- ✅ Cleaner configuration

---

### 14. Practical Example: App + DB Network

**Step 1: Create network**

```bash
docker network create backend
```

**Step 2: Run DB**

```bash
docker run -d --name db --network backend mysql
```

**Step 3: App connects using service name:**

```
db:3306
```

**Diagram:**

```
        backend network
+-------------------------------+
|  +------+        +----------+ |
|  | app  | <----> |   db     | |
|  +------+        +----------+ |
+-------------------------------+
```

---

### 15. Complete Architecture Diagram

Here is a full conceptual diagram combining all aspects:

```
                       +-----------------+
                       |     Internet    |
                       +--------+--------+
                                |
                          Host eth0 (public)
                                |
                        +-------+-------+
                        |   NAT / Iptables  
                        +-------+-------+
                                |
                         docker0 bridge (172.17.0.1)
                 +--------------+--------------+
                 |              |              |
          +------+----+   +-----+-----+   +----+------+
          | veth-c1   |   | veth-c2  |   | veth-c3    |
          +------+----+   +-----+-----+   +----+------+
                 |              |              |
             +---+---+      +---+---+      +---+---+
             | C1    |      |  C2   |      |  C3   |
             +-------+      +-------+      +-------+
             (Nginx)        (API App)      (MySQL)
```

---

**End of Docker Notes**