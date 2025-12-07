# Kubernetes Architecture and DevOps Concepts

---

## 1. KUBERNETES PLATFORM OVERVIEW

### Introduction to Kubernetes
- **Industry-standard container orchestration solution** (open-source)
- Functions as a "data center operating system"
- Provides automated deployment, scaling, self-healing, and container management capabilities
- Implements **declarative configuration** with built-in self-healing mechanisms

### Master-Worker Architecture Model

```
Control Plane (The Brain) → Handles decision-making and cluster management
Data Plane (The Workers) → Executes actual workloads
```

---

## 2. CONTROL PLANE COMPONENT BREAKDOWN

### kube-apiserver (Central Gateway)
- Serves as Kubernetes' central hub - every request flows through it
- Performs request validation, authentication (AuthN), and authorization (AuthZ)
- Provides RESTful API endpoints
- Designed stateless - supports horizontal scaling with multiple replicas
- Persists all data to etcd

### etcd (Cluster State Database)
- **Distributed key-value storage system**
- Contains: cluster configurations, desired state definitions, metadata, secrets, and pod specifications
- **Loss of etcd means loss of the cluster** (backup strategies are essential)
- Data organized under `/registry/` path hierarchy

### kube-scheduler (Workload Placement Engine)
- Determines optimal node placement for each pod
- Considers: resource availability (CPU/memory), taints/tolerations, affinity rules, topology constraints, priorities, node conditions
- Assigns pods to nodes by populating `spec.nodeName`

### kube-controller-manager (State Reconciliation Engine)
- Executes continuous reconciliation loops
- Core function: **comparing desired state against current state**
- Key controller components:
  - Node controller → monitors and responds to node failures
  - Deployment controller → orchestrates ReplicaSet operations
  - ReplicaSet controller → ensures correct pod replica counts
  - Additional controllers: Job, ServiceAccount, Volume

### cloud-controller-manager (Cloud Provider Interface)
- Provides integration with cloud platforms (AWS, Azure, GCP)
- Handles: load balancer provisioning, cloud storage volumes, network routing, node lifecycle events

---

## 3. DATA PLANE COMPONENTS (Worker Node Architecture)

### kubelet (Node-Level Agent)
- Deployed on each worker node in the cluster
- Communicates directly with the API server
- Guarantees containers maintain running state
- Responsibilities include: health monitoring, container restarts, volume mounting, image pulling

### kube-proxy (Network Services)
- Configures network rules using iptables or IPVS
- Distributes traffic across pod endpoints
- Manages Service-to-Pod endpoint mappings
- Facilitates internal (east-west) cluster traffic

### Container Runtime
- Communicates through CRI (Container Runtime Interface)
- Supported runtimes: **containerd** (predominant choice), CRI-O, Docker (legacy/deprecated)
- Core functions: image retrieval, container instantiation, namespace/cgroup management

### Supplementary Services
- **CNI Plugin** (Container Network Interface): Allocates IP addresses, provisions virtual network interfaces
  - Common implementations: Calico, Weave, Cilium, Flannel
- **CSI Plugin** (Container Storage Interface): Manages persistent volume operations
  - Supported backends: AWS EBS, Azure Disk, GCP Persistent Disk, NFS, Ceph

---

## 4. PODS - KUBERNETES FUNDAMENTAL BUILDING BLOCK

### Understanding Pods
- **The atomic deployable unit** within Kubernetes
- Encapsulates one or more containers (single container is typical)
- Containers within a pod share: network namespace, IPC namespace, mounted volumes
- Assigned a single IP address per pod
- **Inherently ephemeral** - pod termination means data loss (pods alone don't self-heal)

### Pod Representation in etcd
Storage location: `/registry/pods/<namespace>/<podName>`

**Essential fields:**
- `metadata`: unique identifier (uid), resourceVersion, creationTimestamp
- `spec`: container definitions, volume configurations, nodeName assignment, tolerations, affinity rules
- `status`: current phase, condition states, individual containerStatuses

---

## 5. POD CREATION FLOW (Detailed)

### Step-by-Step Process:

**1. Client submits Pod**
```bash
kubectl apply -f pod.yaml
```
→ HTTP POST to API server

**2. API Server: AuthN/AuthZ**
- Authenticates client (cert/token)
- RBAC checks permissions
- Returns 401/403 if unauthorized

**3. Admission Controllers**
- **Mutating** → inject defaults, sidecars, secrets
- **Validating** → can reject the request

**4. API Server writes to etcd**
- Persists Pod object at `/registry/pods/`
- Gets `resourceVersion` from etcd
- Strongly consistent write

**5. Scheduler watches & assigns node**
- Filters nodes (predicates): resources, taints, affinity
- Scores remaining nodes
- Writes binding (sets `spec.nodeName`)

**6. Kubelet sees assignment**
- Watches Pods with `spec.nodeName == myNode`
- Enqueues Pod to sync loop

**7. Kubelet creates Pod**
- Prepares volumes (CSI)
- Sets up networking (CNI) → allocates Pod IP
- Calls CRI: `RunPodSandbox` (creates pause container)
- Pulls images, creates & starts containers
- Runs init containers sequentially
- Updates `PodStatus` back to API server

**8. Readiness & Liveness Probes**
- **Readiness**: marks pod ready → added to Service endpoints
- **Liveness**: restarts container on failure

---

## 6. REPLICASET - ENSURES POD COUNT

### What is ReplicaSet?
- Ensures **specified number of pod replicas** always running
- Continuously compares: `desired replicas` vs `current replicas`
- If mismatch → creates or deletes Pods

### How it Works:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    # Pod template here
```

### ReplicaSet Flow:

1. **kubectl apply** → API Server
2. API Server stores RS in etcd at `/registry/replicasets/`
3. **RS Controller** (in controller-manager) watches for RS
4. Controller compares: current pods (0) vs desired (3)
5. Creates 3 Pod objects → sent to API server
6. Pods stored in etcd with `ownerReferences` pointing to RS
7. **Scheduler assigns nodes** to Pods
8. **Kubelet** on each node creates containers

### Continuous Reconciliation Loop:
```
→ List Pods matching selector
→ Compare desired vs current
→ If equal → do nothing
→ If mismatch → create/delete Pods
```

### Failure Scenarios:

**Pod crashes:**
- kubelet updates status to `Failed`
- RS sees: desired=3, running=2
- → Creates new Pod

**Node dies:**
- After ~5 mins: pods marked `Unknown`
- RS deletes old pods, creates replacements

**Manual deletion:**
- RS detects count mismatch
- → Creates replacement Pod

---

## 7. DEPLOYMENTS - THE PRIMARY WORKLOAD CONTROLLER

### The Need for Deployments
**Limitations of standalone ReplicaSets:**
- Cannot perform rolling updates natively
- Lack built-in rollback functionality
- No support for sophisticated rollout strategies

**Deployment capabilities:**
- Creates and manages ReplicaSets as child resources
- Enables rolling updates for zero-downtime upgrades
- Supports instant rollback to previous revisions
- Allows pausing and resuming of rollouts
- Inherits self-healing from underlying ReplicaSets
- Provides fully declarative update semantics

### Deployment YAML:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: app
        image: nginx:1.27
```

### Deployment Workflow:

**Step 1:** Request hits API Server
- Validates apiVersion, schema, RBAC
- Admission controllers run
- Stored in etcd at `/registry/deployments/`

**Step 2:** Deployment Controller wakes up
- Checks if RS exists for this template
- Compares Pod template hash
- Creates new RS or updates existing

**Step 3:** ReplicaSet ensures Pods exist
- Creates Pods until desired count reached

**Step 4:** Scheduler assigns Pods to nodes

**Step 5:** Kubelet pulls images & runs containers

### Rollout Strategies:

**1. RollingUpdate (Default)**
- Gradually replaces old pods
- `maxUnavailable: 25%` → max pods down during update
- `maxSurge: 25%` → max extra pods during update

**2. Recreate**
- Deletes all old pods first
- Then creates new pods
- Used for: stateful apps, apps that can't run 2 versions simultaneously

### etcd Storage Structure:

```
/registry/deployments/default/webapp
  - spec, strategy, replicas, template
  - revision number
  
/registry/replicasets/default/webapp-7f5d8498d4
  - desired replicas
  - template hash
  - ownerReference → Deployment
  
/registry/pods/default/webapp-7f5d8498d4-l29bx
  - spec, nodeName, status
```

### Deployment Commands:

**Update image:**
```bash
kubectl set image deployment/webapp app=nginx:1.28
```

**Check rollout:**
```bash
kubectl rollout status deployment/webapp
kubectl rollout history deployment/webapp
```

**Rollback:**
```bash
kubectl rollout undo deployment/webapp
```

**Pause/Resume:**
```bash
kubectl rollout pause deployment/webapp
# make changes
kubectl rollout resume deployment/webapp
```

**Scale:**
```bash
kubectl scale deployment webapp --replicas=10
```

### How Updates Work:
1. New Pod template hash generated
2. **New ReplicaSet created**
3. Old ReplicaSet scaled down gradually
4. New Pods created in new RS
5. All changes stored in etcd

**Rollback** → points Deployment to older RS revision

---

## 8. NETWORKING FUNDAMENTALS FOR DOCKER

### Core Networking Principles:

**IP Address:** A unique, routable identifier assigned to network-connected devices

**NIC (Network Interface Card):**
- Hardware component enabling network connectivity
- Translates digital data into electrical signals for transmission
- Manages MAC address operations and CSMA/CD protocol
- Varieties: Wired interfaces (RJ45 ports), Wireless interfaces (Wi-Fi)

**Network Switch (OSI Layer 2 Device):**
- Directs Ethernet frames based on MAC address lookup
- Maintains a MAC Address Table for efficient forwarding
- Minimizes network collisions through segmentation
- Performs high-speed hardware-level packet switching

**ARP (Address Resolution Protocol):**
- Resolves IP addresses to corresponding MAC addresses
- Resolution workflow:
  1. Broadcasts query: "Which device has 192.168.1.20?"
  2. Target responds: "192.168.1.20 maps to aa:bb:cc:dd:ee:11"
  3. Requesting device caches the mapping in ARP table

**Gateway/Router:**
- Handles traffic destined for networks outside the local subnet
- Default gateway serves as the exit point for external traffic

### NAT (Network Address Translation)

**SNAT/MASQUERADE (Source NAT):**
- Changes source IP of outgoing packets
- Private IP → Public IP
- Enables private networks to access internet

**DNAT (Destination NAT):**
- Changes destination IP of incoming traffic
- Used for: port forwarding, load balancing

### Subnetting
- Divides large network into smaller networks
- Benefits: security, reduced broadcast, efficient IPs
- CIDR notation:
  - /24 → 256 IPs (255.255.255.0)
  - /26 → 64 IPs (255.255.255.192)

---

## 9. DOCKER NETWORKING ARCHITECTURE

### Network Namespace
- Each container runs in isolated network namespace
- Has own: network interface, routing table, firewall rules

### veth Pairs (Virtual Ethernet)
- Virtual cable with 2 ends
- One end: inside container (`eth0`)
- Other end: connected to Docker bridge (`vethXYZ`)

### Docker Bridge Network
Default network: `docker0` (like virtual switch)

```
        docker0 bridge (172.17.0.1/16)
        +---------------------------+
        | veth-c1    | veth-c2      |
        +---------------------------+
           |eth0        |eth0
        +--+--+      +--+--+
        | C1  |      | C2  |
        +-----+      +-----+
```

**Features:**
- Containers communicate internally
- Get internal IPs (172.17.x.x)
- NAT (iptables) for internet access

### Docker Network Types:

| Network Type | Use Case |
|-------------|----------|
| **bridge** | Default; containers communicate internally |
| **host** | Container shares host's network stack |
| **none** | No networking; full isolation |
| **overlay** | Multi-host communication (Swarm) |
| **macvlan** | Containers get real MAC + LAN presence |

### Bridge Network (Default):
```bash
docker network create mynet
docker run --network mynet nginx
# Containers reach each other by name
ping container_name
```

### Host Network:
```bash
docker run --network host nginx
```
- No isolation
- Best performance (no NAT)
- Used for: Prometheus, CNI plugins

### Overlay Network (Multi-host):
```bash
docker network create -d overlay myoverlay
```
- Used with Docker Swarm
- VXLAN encapsulation
- Distributed key-value store

### Container Internet Access (NAT):
Docker configures iptables:
```
Container → docker0 → host eth0 → Internet
                   (NAT)
```

### Port Mapping:
```bash
docker run -p 8080:80 nginx
```
- Host port 8080 → Container port 80
- Uses iptables DNAT rules

```
Internet → host:8080 → container:80
```

### Custom Bridge vs Default Bridge:

**Default bridge limitations:**
- ❌ No DNS service discovery
- ❌ Must use IPs or links

**Custom bridge advantages:**
- Built-in DNS
- Better isolation
- Cleaner config

### Practical Example:
```bash
# Create network
docker network create backend

# Run database
docker run -d --name db --network backend mysql

# App connects using service name
# Connection string: db:3306
docker run -d --name app --network backend myapp
```

---

## 10. COMPLETE FLOW: kubectl apply TO RUNNING POD

```
1. kubectl apply -f pod.yaml
   ↓
2. API Server (AuthN/AuthZ/Admission)
   ↓
3. Write to etcd (/registry/pods/)
   ↓
4. Scheduler watches → filters & scores nodes
   ↓
5. Scheduler writes binding (sets nodeName)
   ↓
6. Kubelet watches → sees Pod assigned
   ↓
7. Kubelet:
   - Setup volumes (CSI)
   - Setup networking (CNI) → Pod IP
   - Create sandbox (pause container)
   - Pull images
   - Create & start containers
   ↓
8. Kubelet updates status → etcd
   ↓
9. Readiness probe passes
   ↓
10. Pod marked Ready → added to Service endpoints
```

---

## 11. DEBUGGING COMMANDS

### Pod Debugging:
```bash
kubectl get pods -A
kubectl describe pod <pod> -n <ns>
kubectl get pod <pod> -o yaml
kubectl logs <pod> -c <container>
kubectl get events -n <ns> --sort-by='.lastTimestamp'
kubectl get pods --field-selector=status.phase=Pending
```

### Common Failures:

**Pending Pod:**
- Check: `kubectl describe pod` → scheduling failures
- Reasons: Insufficient CPU/memory, nodeSelector mismatch, taints

**ImagePullBackOff:**
- Check: image name, pull secrets, registry credentials

**CrashLoopBackOff:**
- Check: container logs, liveness probe config

**ContainerCreating (stuck):**
- CNI failure → check CNI plugin logs
- Volume mount issue → check CSI logs

### Network Debugging:
```bash
docker network ls
docker network inspect bridge
docker inspect container_name
```

---

## 12. KEY ARCHITECTURAL PRINCIPLES

### Reconciliation Loop
```
loop {
  desired_state = read from etcd
  actual_state = read from cluster
  if (desired != actual) {
    fix_it()
  }
}
```

### Declarative Management
- Describe **what** you want (desired state)
- Kubernetes figures out **how** to achieve it
- Self-healing automatically

### Optimistic Concurrency
- Uses `resourceVersion` for updates
- Prevents lost updates & race conditions
- Rejected with HTTP 409 if stale

### Control Plane vs Data Plane
- **Control Plane:** Makes decisions (brain)
- **Data Plane:** Executes decisions (muscles)
- Communication via API server only

---

## 13. BEST PRACTICES

### Pod Management:
Use Deployments/StatefulSets (not raw Pods)
Define resource requests & limits
Use readiness probes (avoid traffic to unready pods)
Use liveness probes (recover from unhealthy containers)
Use affinity/anti-affinity for topology spread
Use PodDisruptionBudget for availability

### etcd:
Regular backups (critical!)
Monitor etcd health
Secure etcd communication

### Networking:
Use custom bridge networks (not default)
Enable DNS service discovery
Proper network isolation
Use Network Policies for security

---

## Summary Diagram

```
┌─────────────────────────────────────────────────┐
│              CONTROL PLANE                      │
│  ┌────────────┐  ┌──────┐  ┌──────────────┐   │
│  │ API Server │←→│ etcd │←→│ Controllers  │   │
│  └────────────┘  └──────┘  └──────────────┘   │
│        ↑                                        │
└────────┼────────────────────────────────────────┘
         │ (REST API)
         ↓
┌────────────────────────────────────────────────┐
│              WORKER NODES                       │
│  ┌──────────┐  ┌───────────┐  ┌──────────┐   │
│  │ kubelet  │  │kube-proxy │  │ Runtime  │   │
│  └──────────┘  └───────────┘  └──────────┘   │
│  ┌──────────────────────────────────────┐    │
│  │           PODs                        │    │
│  │  [Container] [Container] [Container]  │    │
│  └──────────────────────────────────────┘    │
└────────────────────────────────────────────────┘
```

---