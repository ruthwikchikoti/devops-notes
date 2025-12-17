# Kubernetes Advanced Features and CI/CD Practices

---

## Horizontal Pod Autoscaler (HPA) in Kubernetes

### Introduction to HPA

This comprehensive guide walks through implementing Horizontal Pod Autoscaling in Kubernetes clusters. You'll learn the complete HPA workflow using CPU-based autoscaling, including practical commands, the reasoning behind each configuration step, and key observations during operation.

### HPA Explained

The Horizontal Pod Autoscaler dynamically adjusts the replica count of a deployment based on observed resource utilization (such as CPU or memory usage) or application-specific custom metrics.

**Tutorial Configuration:**
- **Monitored Metric:** CPU utilization percentage
- **Scaling Dimension:** Horizontal (adjusting pod count)
- **Scaling Threshold:** CPU utilization exceeding 50%

### HPA Architecture Flow

```
Incoming Traffic/Load
   ↓
Kubernetes Service
   ↓
Pod Replicas (Managed by Deployment)
   ↓
Metrics Server → HPA Controller (evaluation loop)
   ↓
Automatic Replica Scaling (up or down)
```

---

### Step 1: Deploy Metrics Server (Mandatory)

#### Why Metrics Server?

HPA depends on live resource metrics (CPU/memory). Without Metrics Server:
- HPA shows 0% CPU
- Scaling does NOT happen

#### Install Metrics Server

```bash
kubectl apply -f https://github.com/vilasvarghese/docker-k8s/blob/master/yaml/metricServer/metric-server.yaml
```

#### Verify installation:

```bash
kubectl get pods -n kube-system | grep metrics-server
kubectl top nodes
```

- If metrics are visible, Metrics Server is working.

---

### Step 2: Create a Deployment

#### Purpose

This deployment runs a CPU-intensive sample application used for HPA testing.

#### deployment.yml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hpa-demo-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      run: hpa-demo-deployment
  template:
    metadata:
      labels:
        run: hpa-demo-deployment
    spec:
      containers:
      - name: hpa-demo-deployment
        image: k8s.gcr.io/hpa-example
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 200m
          limits:
            cpu: 500m
```

#### Apply deployment:

```bash
kubectl apply -f deployment.yml
kubectl get deploy
```

#### Why CPU Requests Are Important

HPA calculates utilization as:

```
CPU Usage / CPU Request
```

 If `requests.cpu` is missing → HPA will NOT work.

---

### Step 3: Create a Service

#### Why a Service?

The Service exposes the pods internally and provides a stable endpoint for load generation.

#### service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: hpa-demo-deployment
  labels:
    run: hpa-demo-deployment
spec:
  ports:
  - port: 80
  selector:
    run: hpa-demo-deployment
```

#### Apply service:

```bash
kubectl apply -f service.yaml
kubectl get svc
```

---

### Step 4: Create the Horizontal Pod Autoscaler

#### What HPA Does Here

- Monitors CPU usage
- Scales pods between 1 and 10
- Targets 50% CPU utilization

#### hpa.yaml

```yaml
apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
metadata:
  name: hpa-demo-deployment
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: hpa-demo-deployment
  minReplicas: 1
  maxReplicas: 10
  targetCPUUtilizationPercentage: 50
```

#### Apply HPA:

```bash
kubectl apply -f hpa.yaml
watch -n 1 kubectl get hpa
```

#### Expected Output (Initially)

```
TARGETS: 0%/50%
```

 CPU shows 0% until Metrics Server starts reporting data.

---

### Step 5: Generate Load

#### Purpose

Simulate user traffic to increase CPU utilization.

#### Load Generator Command

```bash
kubectl run -i --tty load-generator --rm \
--image=busybox --restart=Never -- \
/bin/sh -c "while sleep 0.01; do wget -q -O- http://hpa-demo-deployment; done"
```

#### Observe Scaling

```bash
kubectl get hpa
kubectl get hpa -w
watch -n 1 kubectl get deployment hpa-demo-deployment
```

#### What Happens Internally

1. CPU usage crosses 50%
2. Metrics Server reports usage
3. HPA controller increases replicas
4. New pods are created

---

### Step 6: Monitor Metrics and Events

#### View Pod CPU Usage

```bash
kubectl top pods --all-namespaces
```

#### Describe Deployment

```bash
kubectl describe deploy hpa-demo-deployment
```

**Look for:**
- Replica count changes
- Scaling events

---

### Step 7: Decrease the Load

Stop the load generator (Ctrl+C).

#### Observe Scale Down

```bash
kubectl get hpa
kubectl get deployment hpa-demo-deployment
kubectl get events
```

#### Scale Down Behavior

- HPA waits before scaling down (cooldown period)
- Gradual reduction of replicas

---

### Common Issues & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| CPU shows 0% | Metrics Server missing | Install metrics-server |
| No scaling | CPU request missing | Add requests.cpu |
| HPA not working | Wrong selector | Match labels |

---

### Key Takeaways

- Metrics Server is mandatory for HPA
- CPU requests are required
- HPA reacts to average pod CPU usage
- Scaling is automatic and gradual

---

### Interview-Ready Explanation

---

### Next Steps (Advanced Topics)

- Memory-based HPA
- Custom metrics HPA
- HPA with Prometheus Adapter
- VPA vs HPA
- HPA with KEDA

---



## Kubernetes Networking Architecture

### In-Depth Kubernetes Networking Guide

A comprehensive resource for understanding Kubernetes networking concepts - useful for learning, technical interviews, and system design.

---

### 1. Kubernetes Foundational Concepts

#### 1.1 The API Server

- Primary control plane component orchestrating all cluster operations
- Provides RESTful API endpoints for cluster interaction
- Data persistence handled by etcd (the cluster's state store)
- All Kubernetes operations translate to API server requests

#### 1.2 Controller Pattern

Controllers implement the reconciliation loop: observe desired state via API → compare against actual state → take corrective action.

**Controller Examples:**
- The Scheduler assigns Pods to appropriate nodes
- The Kubelet on each node manages container runtime operations and networking setup

#### 1.3 Pod Fundamentals

- Represents the smallest schedulable unit in Kubernetes
- Contains one or more containers (co-located)
- **Shared Resources:**
  - Network namespace (common IP address, localhost communication)
  - Mounted volumes

#### 1.4 Node Fundamentals

- Physical or virtual machines forming the cluster's compute capacity
- **Node Components:**
  - kubelet (node agent)
  - kube-proxy (network proxy)
  - Container runtime (containerd, CRI-O)

---

### 2. The Kubernetes Networking Model (Design Principles)

Kubernetes imposes **3 hard rules:**

1. All Pods can talk to all other Pods **WITHOUT NAT**
2. All Nodes can talk to all Pods **WITHOUT NAT**
3. A Pod's IP is the same inside and outside the Pod

**Because of this, Kubernetes must solve:**

1. Container-to-Container
2. Pod-to-Pod
3. Pod-to-Service
4. Internet-to-Service

---

### 3. Container-to-Container Networking (Inside a Pod)

Linux provides network namespaces, giving each container an isolated network stack.

**Inside a Pod:**
- Containers share the same network namespace
- **They share:**
  - IP
  - Ports
  - loopback
- Containers communicate using `localhost`

---

### 4. Pod-to-Pod Networking

Pods get their own network namespaces, so Kubernetes must interconnect them.

#### How Pods are connected inside a node

Each Pod's namespace uses a veth pair:

```
Pod eth0 ←→ vethXXX ←→ root namespace
```

Inside the node:
- All veth interfaces connect to a Linux bridge (like `cbr0`)

#### Traffic (same node)

1. Pod sends traffic → its eth0
2. Goes to veth → bridge
3. Bridge uses ARP to find destination Pod → forwards to its veth peer

#### Traffic (different nodes)

**Key idea:**

Each node gets a Pod CIDR range, e.g.,
- Node1: `10.0.1.0/24`
- Node2: `10.0.2.0/24`

**Flow:**

1. Pod → veth → bridge
2. Bridge cannot ARP → routes to node's default interface (eth0)
3. Node sends packet over the network to the destination node
4. Destination node receives → routes to Pod via its veth → namespace

#### How does the network know which node owns which Pod IP range?

This is **CNI-specific**.

**Example: AWS VPC CNI**
- Assigns real VPC IPs to each Pod (via ENIs)
- No overlays
- Pods behave as first-class VPC citizens

**Other CNIs:**
- Calico
- Flannel
- Weave
- … use overlays or BGP

---

### 5. Pod-to-Service Networking (ClusterIP)

Pods come & go → IPs change frequently.

**Service fixes this by providing:**
- A stable virtual IP (ClusterIP)
- A load balancer inside the cluster

#### How Service traffic is routed?

Two implementations:

#### A. iptables (classic)

kube-proxy writes iptables rules:
- Watch for packets to ServiceIP
- Randomly pick a backend Pod
- DNAT (Destination NAT) to selected Pod
- Return traffic is SNAT'ed back to Service IP (via conntrack)

#### B. IPVS (Kubernetes modern default)

- Uses kernel-level load balancing
- More scalable
- Creates a dummy interface and binds the Service IP
- Faster + better for large clusters

#### DNS (CoreDNS)

Kubernetes automatically creates DNS records for every Service:

```
myservice.mynamespace.svc.cluster.local
```

CoreDNS runs as a Pod + Service inside cluster.

---

### 6. Internet-to-Service Networking

Two directions:

#### A. Egress (Pod → Internet)

**Problem:**
- Internet Gateway knows only Node IPs, not Pod IPs

**Solution:**
- iptables SNAT every Pod→Internet packet:
  ```
  Pod IP → Node IP
  ```
- Then AWS internet gateway NATs Node private IP → public IP

#### B. Ingress (Internet → Pods)

Two methods:

##### 1. Service Type = LoadBalancer (Layer 4)

Cloud provider creates:
- AWS ELB
- GCP LB
- Azure LB

```
LB forwards traffic → NodePort → Pods
```

Good for simple TCP/UDP.

##### 2. Kubernetes Ingress Controller (Layer 7)

**Examples:**
- NGINX
- AWS ALB Ingress
- Traefik
- Istio Gateway

**Provides:**
- Host-based routing
- Path-based routing
- SSL termination

```
Ingress → points to Services → Pods
```

---

### Summary: Kubernetes Networking Explained in One Page

| Layer | What's happening? |
|-------|------------------|
| Container-to-Container | Share same network namespace → localhost |
| Pod-to-Pod (same node) | veth pair → bridge → veth |
| Pod-to-Pod (cross node) | Routed through network based on Pod CIDR |
| Pod-to-Service | iptables/IPVS DNAT |
| DNS | CoreDNS resolves service names |
| Egress | SNAT Pod → Node → Internet |
| Ingress | LoadBalancer or Ingress Controller |

---



## Kubernetes Services

### Comprehensive Guide to Kubernetes Services

Pods within a Kubernetes cluster are **ephemeral** by nature, which means:
- IP addresses change upon pod restart
- Pods may be terminated and recreated by controllers like ReplicaSets
- Pod counts fluctuate with scaling operations

**Direct pod-to-pod communication using IP addresses is unreliable.**

**Services** address this challenge by providing a stable virtual IP (ClusterIP) and automatic load balancing across healthy pod replicas.

---

### 1. Kubernetes Service Definition

A Service represents an abstraction layer offering:

- A persistent virtual IP address (ClusterIP)
- A consistent DNS hostname
- Automatic load-balancing across backend pod endpoints
- Traffic routing implemented via kube-proxy (using iptables or IPVS)
- Configurable access patterns for internal and external clients

---

### 2. Service Implementation Details

**Phase 1:** Define a Service with a label selector targeting specific pods:

```yaml
selector:
  app: myapp
```

**Phase 2:** kube-proxy establishes load-balancing rules via:
- iptables (traditional implementation, widely deployed)
- IPVS (modern implementation, improved performance)

**Phase 3:** The Service receives an assigned ClusterIP address

**Phase 4:** Traffic directed to the ClusterIP gets intercepted by kube-proxy, which load-balances requests to pods matching the selector

---

### 3. Types of Kubernetes Services

There are **3 main service types:**

| Service Type | Purpose | Accessible From |
|--------------|---------|-----------------|
| **ClusterIP** (default) | Internal communication | Inside the cluster |
| **NodePort** | Expose service on each node's IP | External (nodeIP:nodePort) |
| **LoadBalancer** | Expose service via cloud LB | Internet or VPC (AWS/ELB/ALB, GCP, Azure) |

---

### ClusterIP Service (Default)

This is the most common service type, used for **internal service-to-service communication**.

#### Use cases:

- Microservices calling each other
- Internal databases
- Backends not exposed to internet
- Communication between frontend → backend

#### Example:

```
frontend → backend
backend → database
```

#### ClusterIP YAML Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-svc
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
  - port: 80        
    targetPort: 8080
```

#### Breakdown:

- **port:** Port exposed by the service
- **targetPort:** Pod's container port
- **ClusterIP:** Assigned automatically

#### How to access:

Inside cluster:

```bash
curl http://backend-svc
```

Or using namespace:

```bash
curl http://backend-svc.default.svc.cluster.local
```

---

### NodePort Service

This exposes a Service on every node's IP at a static port (NodePort).

**The port range for NodePort is:** `30000–32767`

#### Traffic flow:

```
External Client → NodeIP:NodePort → Service → Pods
```

#### Use cases:

- Non-cloud environments (bare-metal)
- Local clusters (kubeadm, kind, minikube)
- Debugging external access

#### NodePort YAML Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-nodeport
spec:
  type: NodePort
  selector:
    app: backend
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 32080
```

#### Access externally:

```
http://<NodeIP>:32080
```

You can hit any worker node IP — Kubernetes forwards it to the right pods.

#### NodePort Limitations:

- Exposes service on all nodes → not ideal for security
- Fixed high port range
- No smart routing (no CDN, health checks)
- Not production-grade for public internet

---

### LoadBalancer Service (Cloud Only)

Used to expose service publicly with a cloud load balancer.

**Supported in:**
- AWS (ELB, NLB, ALB)
- GCP
- Azure
- DigitalOcean

#### Traffic flow:

```
Internet → Cloud Load Balancer → NodePort → Service → Pods
```

💡 Yes — internally LoadBalancer still uses NodePort.

#### LoadBalancer YAML Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-lb
spec:
  type: LoadBalancer
  selector:
    app: backend
  ports:
  - port: 80
    targetPort: 8080
```

#### After creation:

```bash
kubectl get svc backend-lb
```

You will see:
- **EXTERNAL-IP:** Public IP assigned by cloud provider

#### Access:

```
http://<EXTERNAL-IP>
```

---

### Additional Concepts

#### Selectorless Services (Headless Services)

Set:

```yaml
clusterIP: None
```

**Used for:**
- StatefulSets
- Databases
- DNS-based discovery

#### Multi-Port Services

A single service can expose multiple ports:

```yaml
ports:
- name: http
  port: 80
  targetPort: 8080
- name: https
  port: 443
  targetPort: 8443
```

#### Service DNS Resolution

Every service gets DNS:

```
<servicename>.<namespace>.svc.cluster.local
```

**Example:**

```
redis.master.svc.cluster.local
```

#### Service Without Selector

**Used when:**
- Manually managing endpoints
- ExternalName services

**Example:**

```yaml
kind: Service
spec:
  type: ExternalName
  externalName: database.company.com
```

---

### Which Service Type to Use?

| Need | Service Type |
|------|--------------|
| Internal-only microservices | ClusterIP |
| Expose to local network without cloud LB | NodePort |
| Production external access | LoadBalancer |
| StatefulSets / DBs | Headless |
| Access external DB | ExternalName |

---



## GitHub Actions for CI/CD

### Getting Started with GitHub Actions

#### Understanding GitHub Actions

GitHub Actions provides a powerful automation platform that executes tasks in response to repository events.

**Common Use Cases:**
- Code push events trigger application builds
- Pull request creation initiates test suites

Automation logic is defined through **workflows** specified in YAML configuration files.

---

### Sample Project Layout (Java Application)

This example uses a minimal Java project structure.

```
java-github-actions-demo/
├── src/
│   └── Main.java
├── pom.xml
└── .github/
    └── workflows/
        └── build.yml
```

---

### Create a Simple Java Application

#### src/Main.java

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello from GitHub Actions!");
    }
}
```

---

### Add Maven Configuration

#### pom.xml

This tells Maven how to build your Java project.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>github-actions-demo</artifactId>
    <version>1.0-SNAPSHOT</version>
    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
    </properties>
</project>
```

---

### GitHub Actions Terminology

Before creating workflows, familiarize yourself with these core concepts:

| Concept | Description |
|---------|-------------|
| **Workflow** | The complete automation definition (YAML configuration file) |
| **Job** | A collection of steps that execute together |
| **Step** | An individual action or command within a job |
| **Runner** | The compute environment executing the job (Linux, Windows, macOS) |
| **Action** | Pre-built, reusable workflow components (e.g., Java setup action) |

---

### Setting Up Your First Workflow

Create the workflow configuration file:

```
.github/workflows/build.yml
```

---

### Java Build Workflow Walkthrough

#### build.yml - Detailed Breakdown

```yaml
name: Java Build Workflow
```

This name appears in the GitHub Actions dashboard.

```yaml
on:
  push:
    branches:
      - main
```

This trigger configuration executes the workflow on pushes to the `main` branch.

```yaml
jobs:
  build:
```

Defines a job with the identifier `build`.

```yaml
    runs-on: ubuntu-latest
```

Specifies that this job executes on an Ubuntu Linux runner.

```yaml
    steps:
```

Begins the list of sequential steps within this job.

#### Step 1: Checkout the Code

```yaml
    - name: Checkout code
      uses: actions/checkout@v4
```

💡 Downloads your repository code into the runner

#### Step 2: Setup Java

```yaml
    - name: Set up JDK 17
      uses: actions/setup-java@v4
      with:
        java-version: '17'
        distribution: 'temurin'
```

💡 Installs Java 17 on the runner

#### Step 3: Build Using Maven

```yaml
    - name: Build with Maven
      run: mvn clean package
```

💡 Runs Maven build  
💡 Compiles Java code and creates a JAR file

---

### Full Workflow File (Final)

```yaml
name: Java Build Workflow

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
      
      - name: Build with Maven
        run: mvn clean package
```

---

### What Happens When You Push Code?

1. GitHub detects a push to `main`
2. A Linux VM is created
3. Code is checked out
4. Java is installed
5. Maven builds the project
6. If build succeeds → green check ✓
7. If build fails → red cross with logs

---

### Where to See the Output

1. Go to **GitHub Repo → Actions tab**
2. Click on the workflow run
3. Open **Build with Maven** step to see logs

---

### Common Beginner Mistakes

| Mistake | Fix |
|---------|-----|
| Wrong Java version | Match Java in `pom.xml` |
| Missing `.github/workflows` | Folder name must be exact |
| YAML indentation error | Use 2 spaces, not tabs |
| Maven not found | Use `setup-java` action |

---