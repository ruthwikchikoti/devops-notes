# Comprehensive DevOps Learning Guide

---

## AWS Infrastructure Fundamentals

### Understanding AWS Regions

AWS Regions represent geographically distinct locations where Amazon operates its data centers. These regions function independently from one another, which provides several advantages including compliance with local data regulations, improved fault tolerance, and reduced network latency for users in that geographic area.

Every region maintains its own isolated pool of compute resources such as EC2 instances, database services like RDS, and storage solutions including S3 buckets.

### Availability Zones Explained

Within each AWS Region, you'll find multiple Availability Zones (typically between 2 and 6). Think of an AZ as one or more discrete data centers that are physically separated but interconnected through high-speed, low-latency networking infrastructure.

---

## Virtual Private Cloud (VPC) Fundamentals

When working within an AWS Region, the VPC serves as your private, isolated network environment. It's essentially your own virtual data center in the cloud where you can deploy and manage AWS resources. Multiple VPCs can coexist within a single region.

Within a VPC, you have control over:

- Network address space through CIDR block allocation
- Subnet configuration and segmentation
- Traffic routing via route tables
- External connectivity through Internet Gateways
- Network security using Security Groups and NACLs

---

## Working with AWS Subnets

### Subnet Basics

Subnets allow you to partition your VPC into smaller, manageable network segments.

Key characteristics of subnets:
- A subnet exists entirely within a single Availability Zone
- They enable logical separation of resources (commonly public-facing vs internal)
- Routing rules determine how traffic flows in and out

### Recommended Subnet Strategies

When designing production architectures, consider these proven approaches:

1. Distribute resources across multiple AZs for high availability
2. Implement a tiered architecture (public tier, private tier, data tier)
3. Deploy NAT Gateways to enable outbound internet access from private subnets
4. Plan CIDR allocations with future growth in mind
5. Apply consistent tagging conventions (Environment=Production, Tier=Web)
6. Leverage Route Tables combined with Security Groups for traffic isolation

---

### EC2 Instance Launch Configuration Parameters

When spinning up an EC2 instance, you'll encounter several configuration options. Here's a breakdown of each:

#### 1. Instance Naming and Tagging

**Name Field:** This creates a tag with the key "Name" and your specified value. While technically optional, naming your instances makes management significantly easier.

**Custom Tags:** Beyond the name, you can define additional key-value pairs (like Environment=Production or Role=WebServer). These tags are invaluable for resource organization, billing attribution, and automation workflows.

#### 2. Machine Image Selection (AMI)

**AMI Selection:** The Amazon Machine Image defines your instance's base configuration - the operating system (Amazon Linux, Ubuntu, Windows Server, etc.) and any pre-installed software or configurations.

**Free Tier Considerations:** New AWS accounts should look for AMIs labeled as "Free Tier eligible" to avoid unexpected charges.

**Image Sources:** AMIs come from three main sources: Quick Start (curated OS images), AWS Marketplace (third-party solutions), and Community AMIs (publicly shared images).

#### 3. Instance Type Selection

**Hardware Specifications:** The instance type determines your virtual hardware - CPU core count, memory allocation, network bandwidth, and more. Common examples include t3.micro for lightweight workloads and m5.large for general-purpose computing.

Instance selection depends on your application's needs - whether it's compute-intensive, memory-hungry, or balanced. Note that Free Tier eligibility typically limits you to smaller types like t2.micro or t3.micro.

#### 4. Key Pair (Login)

**Key pair name:** You can choose an existing key pair or create a new one. This is especially for SSH login (Linux) or RDP (Windows). If you proceed without a key pair (not recommended for production), you may have no way to connect securely.

#### 5. Network Settings

This section covers how your instance fits into your network (VPC, subnet, security group, public IP, etc).

- **VPC / Subnet:** Choose which VPC (virtual private cloud) and subnet the instance will be launched into
- **Auto-assign Public IP:** Whether the instance gets a public IPv4 address at launch (makes it reachable from the internet)
- **Security Group(s):** Virtual firewall rules for inbound/outbound traffic to/from the instance
- **Network interfaces / secondary interfaces:** You may optionally attach additional network interfaces (advanced)
- Subnet type (public/private) will determine accessibility and routing

#### 6. Configure Storage

**Root volume + additional volumes:** The AMI defines a base/root volume; you can add more (EBS volumes) or use instance store volumes depending on instance type.

**Volume Type:** For EBS you might choose types like gp3, gp2, io1, io2, st1, etc. These differ in performance, cost, IOPS.

**Size (GiB):** You specify the size of each volume.

**IOPS / Throughput:** For certain volume types (io1, io2, gp3) you may need to specify IOPS (for high performance) and throughput.

**Delete on termination:** Whether the volume (especially root) is deleted when the instance is terminated. Helps avoid orphan volumes/cost.

**Encryption:** Whether the volume is encrypted; if yes, which KMS key to use.

**Device name:** Which device the volume will appear as inside the OS (e.g., /dev/xvda, /dev/sdb).

#### 7. Advanced Details

These are optional fields but often very important—especially for production deployments. Some of the key fields include:

- **IAM instance profile:** The IAM role that will be associated with the instance. Grants permissions to the instance (for example, to read/write to S3, access other AWS services) via the role
- **Shutdown behavior:** Choose whether when you shut down the instance (from within the OS) the instance will stop or terminate
- **Enable termination protection:** Prevents accidental termination of the instance by users via console/CLI; you must disable it before termination
- **Monitoring (detailed CloudWatch monitoring):** By default, EC2 sends metrics to CloudWatch every 5 minutes; you can enable detailed monitoring for 1-minute intervals (incurs cost)
- **Placement group:** If you want your instance in a specific placement group (clustered/hpc/partition) for network performance or fault isolation
- **Tenancy:** Default shared hardware or dedicated host/dedicated instance. You might choose "Dedicated" if you need hardware isolation
- **User data:** A script or cloud-init content that runs at launch to configure the instance (install packages, bootstrap, etc)
- **Elastic GPU / GPU & FPGA options:** If supported, you may choose GPU/accelerated hardware
- **Network performance optimization:** Options such as enhanced networking (ENA), SR-IOV support, etc
- **Boot mode:** UEFI vs legacy BIOS etc (for some OS/hardware combinations)
- **Metadata options / IAM instance metadata service version & restrictions:** You can configure the version and use of Instance Metadata Service (IMDS) to improve security
- **License options:** For certain OS or software you may specify license types
- **Tag specifications at launch:** Tags for the instance, volumes, network interfaces, etc

---

## Linux Operating System Essentials

This comprehensive section covers the fundamental aspects of Linux command-line operations:

- **Section A:** Essential Navigation Commands – mkdir, cd, touch, and more
- **Section B:** File Operations – ls, find, cp, mv, etc.
- **Section C:** Process Control – ps, top, kill, and related commands

For each topic, you'll find:

- Detailed command explanations
- Proper syntax usage
- Practical examples
- Hands-on exercises
- Expected results

### Introduction to Linux

Linux represents a family of open-source operating systems built on the Linux kernel. Its widespread adoption spans enterprise servers, cloud infrastructure, container platforms, DevOps toolchains, and automation systems worldwide.

### Core Linux Architecture Components

#### The Linux Kernel Explained

The kernel serves as the core component of the operating system:
- Handles hardware resource management (CPU scheduling, memory allocation, device I/O)
- Exposes system calls that allow applications to safely interact with hardware resources
- Manages process execution, network stack operations, and security enforcement
- Functions as the foundational layer upon which all other software operates

#### Understanding the Shell

The shell provides the command-line interface between users and the kernel - it interprets your commands and translates them into actions.

**Popular shell environments:**

- Bash (Bourne Again Shell) - the default on most Linux distributions
- Zsh, sh (Bourne Shell), fish, and others

#### Benefits of Command-Line Proficiency

- Enables powerful automation capabilities
- Essential foundation for scripting and DevOps practices
- Provides efficient troubleshooting and system administration tools

---

### 1. Basic Linux Commands

These are the foundational commands that help users create, navigate, and manage files/directories.

**Commands Covered:** pwd, cd, mkdir, rmdir, touch, cat, echo, clear, history

#### Command: pwd

**Purpose:** Displays the current working directory.

**Syntax:**

```bash
pwd
```

**Example:**

```bash
[user@linux ~]$ pwd
/home/user
```

#### Command: cd

**Purpose:** Change the current directory.

**Syntax:**

```bash
cd [directory_path]
```

**Examples:**

```bash
cd /home/user/Documents       # Move to Documents folder
# or
cd /tmp/
cd ..                         # Move to parent directory
cd ~                          # Move to home directory
```

#### Command: mkdir

**Purpose:** Create new directories.

**Syntax:**

```bash
mkdir [directory_name]
```

**Examples:**

```bash
mkdir projects
mkdir -p /home/user/code/python  # Create nested directories
```

#### Command: rmdir

**Purpose:** Remove empty directories.

**Example:**

```bash
rmdir old_folder
```

#### Command: touch

**Purpose:** Create empty files or update timestamps.

**Example:**

```bash
touch file1.txt
```

#### Command: cat

**Purpose:** Display or concatenate file content.

**Examples:**

```bash
cat file1.txt                 # View file contents
cat file1.txt file2.txt       # View both files
```

#### Command: echo

**Purpose:** Print text or write text into files.

**Examples:**

```bash
echo "Hello, Linux!"          # Print text
echo "Linux Lab" > lab.txt    # Write to file
```

#### Command: history

**Purpose:** Show list of previously executed commands.

**Example:**

```bash
history
```

#### Lab Exercise 1 – Basic Commands

a. Create a directory named `starting_point`
b. Navigate inside it
c. Create a file called `secret_lair.txt`
d. Display the absolute path of your current location
e. View the history of commands executed

**Expected Outcome:** Students can create, navigate, and manipulate files/directories.

---

### 2. File Management Commands

These commands let you list, find, copy, move, or remove files efficiently.

**Commands Covered:** ls, cp, mv, rm, find, locate, du, df

#### Command: ls

**Purpose:** List directory contents.

**Examples:**

```bash
ls                           # Basic list
ls -l                        # Long list (permissions, owners, etc.)
ls -a                        # Include hidden files
ls -lh                       # Human-readable format
```

#### Command: cp

**Purpose:** Copy files or directories.

**Examples:**

```bash
cp file1.txt /backup/
cp -r folder1/ /backup/      # Copy directory recursively
```

#### Command: mv

**Purpose:** Move or rename files.

**Examples:**

```bash
mv file1.txt /tmp/
mv oldname.txt newname.txt
```

#### Command: rm

**Purpose:** Remove files or directories.

**Examples:**

```bash
rm file1.txt
rm -r temp_folder
```

**Use with caution — no recycle bin!**

#### Command: find

**Purpose:** Search for files and directories.

**Examples:**

```bash
find /home/user -name "*.log"       # Find all .log files
find . -type f -size +50M           # Find files > 50MB
```

#### Command: du and df

**Purpose:** Display disk usage and free space.

**Examples:**

```bash
du -sh /var/log/      # Total size of directory
df -h                 # Disk space usage overview
```

#### Lab Exercise 2 – File Management

a. Check if `delete_directory` exists and remove it
b. Delete `delete.txt`
c. Use `find` to locate all `.txt` files under `/home/user`
d. Display disk usage of `/var/log/`

**Expected Outcome:** Students understand file management operations, safe deletion, and disk space checking.

---

### 3. Process Management Commands

Processes represent running programs. Understanding how to list, monitor, and control them is vital for DevOps and system admins.

**Commands Covered:** ps, top, htop, kill, nice, renice, jobs, bg, fg

#### Command: ps

**Purpose:** Display currently running processes.

**Examples:**

```bash
ps                          # Current user's processes
ps -ef                      # All processes in system
ps aux | grep nginx         # Find specific process
```

#### Command: top

**Purpose:** Real-time system and process monitoring.

**Usage:**

```bash
top
```

Press `q` to quit, `k` to kill, `r` to renice.

#### Command: htop (if installed)

**Purpose:** Enhanced version of top with color and interactivity.

**Usage:**

```bash
htop
```

**Install:**

```bash
apt install htop -y
```

#### Command: kill

**Purpose:** Terminate a process using its PID.

**Examples:**

```bash
sleep 100 &
kill 1234                # Send SIGTERM
kill -9 1234             # Forcefully terminate (SIGKILL)
```

#### Command: jobs, bg, fg

**Purpose:** Manage background/foreground jobs.

**Examples:**

```bash
sleep 100 &
jobs                      # List background jobs
fg %1                     # Bring job 1 to foreground
```

#### Lab Exercise 3 – Process Management

a. List all running processes
b. Identify the process ID of sshd
c. Start a background job using `sleep 60`
d. Bring it to foreground using `fg`
e. Kill a specific process using its PID

**Expected Outcome:** Students understand process listing, management, and termination safely.

---

### Extended Concept Practice: Permissions and Ownership

**Key Commands:** chmod, chown, chgrp

**Examples:**

```bash
chmod 755 file.sh
chown user:group file.sh
```

#### Lab Exercise 4 – Advanced Challenge

Work with the hidden directory `secret_lair`:

- Count subdirectories ("rooms")
- Identify which one is permission-restricted
- Find command to change ownership to user
- Write all answers to `/home/user/answer.txt`

---

## Understanding DevOps

### Defining DevOps

DevOps represents a transformative approach to software delivery that bridges the traditional gap between development teams (Dev) and operations teams (Ops). It encompasses cultural philosophies, collaborative practices, and tooling that enable organizations to deliver software faster while maintaining quality and reliability.

**Core Principles:**

- Eliminate organizational silos that slow down delivery
- Leverage automation to handle repetitive workflows
- Establish reliable pipelines for continuous software delivery

**Defining Characteristics:**

- Cross-functional collaboration between engineering and operations
- Integration of testing, building, and deployment into continuous workflows
- Emphasis on automation, observability, and rapid feedback cycles

**Contrasting Approaches:**

- **Traditional Model:** Development completes code → hands off to operations → deployment issues arise → extended debugging cycles
- **DevOps Model:** Code commits trigger automated pipelines → testing and deployment happen automatically → faster, more predictable releases

### The Business Case for DevOps

Organizations embrace DevOps methodologies to achieve:

#### 1. Faster Time-to-Market

Compress release timelines from quarterly or monthly cycles down to weekly or even daily deployments.

**Real-world impact:** Shipping new features and fixes to users in days rather than months.

#### 2. Enhanced Team Collaboration

Development and operations teams share ownership of the entire software lifecycle.

**Real-world impact:** Infrastructure defined as code, maintained collaboratively by both teams.

#### 3. Improved System Reliability

Automated testing and continuous monitoring catch issues early and prevent production incidents.

**Real-world impact:** Bugs identified and fixed during CI pipeline execution, before reaching production.

#### 4. Operational Efficiency Through Automation

Build processes, deployment workflows, and environment provisioning happen automatically.

**Real-world impact:** Tools like Jenkins, GitHub Actions, or GitLab CI handle deployments without manual intervention.

#### 5. Dynamic Scalability

Cloud-native architectures and container orchestration enable applications to scale on demand.

**Real-world impact:** Kubernetes automatically adjusts pod counts based on traffic patterns.

#### 6. Continuous Improvement Culture

Observability and monitoring data drive ongoing optimizations in performance, security, and user experience.

---

### DevOps Lifecycle

The DevOps lifecycle represents the continuous process from development to production.

---

### DevOps Principles

DevOps is guided by several principles:

---

### DevOps Practices

DevOps is implemented using a set of best practices:


### Conclusion

- **DevOps** bridges development and operations for faster, reliable software delivery
- **Why DevOps:** Faster delivery, collaboration, automation, monitoring, continuous improvement
- **Lifecycle:** Plan → Code → Build → Test → Release → Deploy → Operate → Monitor (iterative)
- **Principles:** Collaboration, automation, CI/CD, measurement, sharing, IaC, monitoring
- **Practices:** CI/CD, automated testing, IaC, monitoring, configuration management
- **Tools:** Git, Jenkins, Docker, Kubernetes, Terraform, Prometheus, Grafana, Ansible

**DevOps is a mindset, methodology, and tool ecosystem — mastering it improves software quality, delivery speed, and team collaboration.**

---

## Microservices Architecture Overview

### What is Microservices Architecture?

Microservices architecture represents a design pattern where a complex application is decomposed into smaller, loosely coupled services. Unlike monolithic applications where everything runs as a single unit, microservices operate independently and communicate through well-defined APIs. Each microservice typically handles a specific business function - user authentication, payment processing, inventory management, or order fulfillment.

### Domain Name System (DNS) Fundamentals

#### The Role of DNS

DNS functions as the internet's address book, translating human-friendly domain names (example.com) into machine-readable IP addresses (192.168.1.100).

#### DNS Resolution Process

1. User's browser requests example.com
2. The DNS resolver initiates a hierarchical lookup:
   - Contacts Root DNS Server → Routes to TLD Server (.com) → Queries Authoritative Name Server
3. The authoritative server returns the corresponding IP address (e.g., 54.12.32.18)
4. Browser establishes connection to the resolved IP

#### Cloud-Based DNS Services

Modern cloud platforms offer managed DNS services with advanced features: AWS Route 53, Azure DNS, and Cloudflare provide capabilities like geographic load balancing, automatic failover, and latency-optimized routing.

---

### Load Balancers

#### Purpose

A load balancer (LB) evenly distributes incoming requests among multiple backend servers to ensure:

- High availability
- Fault tolerance
- Scalability

#### Types of Load Balancers

| Type | Operates On | Example | Use Case |
|------|-------------|---------|----------|
| **L4 (Transport)** | TCP/UDP | AWS NLB, HAProxy | Fast, for network-level routing |
| **L7 (Application)** | HTTP/HTTPS | AWS ALB, Nginx, Traefik | Smarter, inspects URLs, headers, cookies |

#### Features

- Health checks
- Sticky sessions
- SSL termination
- Auto-scaling integration

---

### Synchronous vs Asynchronous Communication

| Aspect | Synchronous | Asynchronous |
|--------|-------------|--------------|
| **Definition** | Caller waits for response | Caller sends message and continues |
| **Example** | REST API call | Message queue (Kafka, RabbitMQ) |
| **Protocol** | HTTP/HTTPS | AMQP, MQTT, Kafka |
| **Use Case** | Real-time responses (e.g., login) | Decoupled processing (e.g., notifications, billing) |
| **Drawback** | Tight coupling, latency-sensitive | Complex to debug, eventual consistency |

**Visual:**

```
SYNC:  Client → Service A → waits → Response
ASYNC: Client → Service A → sends to Queue → Service B processes later
```

---

### SQL vs NoSQL Databases

| Feature | SQL (Relational) | NoSQL (Non-relational) |
|---------|------------------|------------------------|
| **Structure** | Tables, rows, columns | Key-value, Document, Graph, Wide-column |
| **Schema** | Fixed | Dynamic |
| **Scaling** | Vertical (add more CPU/RAM) | Horizontal (add more nodes) |
| **Examples** | MySQL, PostgreSQL | MongoDB, DynamoDB, Cassandra |
| **Use Cases** | Transactions, structured data | High scalability, flexible schema |
| **Query Language** | SQL | Custom (JSON-like) |

Microservices often use both, depending on the service's need (polyglot persistence).

---

### API Gateway

#### Role

An API Gateway sits between the client and backend services.

#### Popular Gateways

- AWS API Gateway
- Kong
- Nginx
- Istio (in service mesh)
- Apigee (Google Cloud)

---

### Externalizing Logs

#### Why Externalize?

Each microservice runs in containers/pods — their local logs vanish when the container restarts. So logs are centralized in an external system.

#### Common Setup

| Tool | Role |
|------|------|
| **Fluentd / Fluent Bit / Logstash** | Collect logs |
| **Elasticsearch / Loki** | Store & index logs |
| **Kibana / Grafana** | Visualize & search logs |
| **Cloud-native** | CloudWatch (AWS), Stackdriver (GCP), Dynatrace |

#### Benefits

- Unified view of system behavior
- Easier debugging & auditing
- Log-based alerting (via Prometheus + Alertmanager)

---

### 12-Factor Apps


These principles ensure portability, scalability, and resilience — ideal for microservices, containers and Kubernetes.

---

## Shell Scripting

### 1. Hello World Shell Script

```bash
#!/bin/bash
# This is a simple shell script that prints "Hello, World!" to the terminal
echo "Hello, World!"
```

#### Hello World Shell Script Explained

```bash
#!/bin/bash
# #!, called the shebang (pronounced "sha-bang").
# Use the Bash shell (located at /bin/bash) to interpret and execute all commands in this script.

# This is a simple shell script that prints "Hello, World!" to the terminal
echo "Hello, World!"
```

#### Other Common Shebang Options

| Shebang | Interpreter | Use Case |
|---------|-------------|----------|
| `#!/bin/bash` | Bash shell | Most common; full-featured scripting shell. |
| `#!/bin/sh` | Basic shell (often linked to dash on Ubuntu) | Faster, POSIX-compliant, but lacks some Bash features. |
| `#!/usr/bin/env bash` | Finds Bash from the user's $PATH | More portable across systems where Bash may not be in /bin/. |
| `#!/bin/zsh` | Z shell | Used if you prefer Zsh scripting features. |
| `#!/usr/bin/python3` | Python interpreter | Used for Python scripts. |
| `#!/usr/bin/perl` | Perl interpreter | Used for Perl scripts. |

---

### 2. Basic Shell Script Examples

#### Display Current Date and Time

**File:** current_time.sh

```bash
#!/bin/bash
echo "Current date and time: $(date)"
```

#### Check Disk Usage

**File:** disk_usage.sh

```bash
#!/bin/bash
echo "Disk usage report:"
df -h
```

#### List Files in a Directory

**File:** list_files.sh

```bash
#!/bin/bash
echo "Files in current directory:"
ls -l
```

#### Check if a File Exists

**File:** file_check.sh

```bash
#!/bin/bash
read -p "Enter filename: " file
if [ -f "$file" ]; then
  echo "File '$file' exists."
else
  echo "File '$file' does not exist."
fi
```

#### Add Two Numbers

**File:** add_numbers.sh

```bash
#!/bin/bash
read -p "Enter first number: " a
read -p "Enter second number: " b
sum=$((a + b))
echo "Sum: $sum"
```

#### Print System Uptime

**File:** system_uptime.sh

```bash
#!/bin/bash
echo "System has been up for:"
uptime -p
```

#### Check User Login

**File:** check_user.sh

```bash
#!/bin/bash
read -p "Enter username to check: " user
if id "$user" &>/dev/null; then
  echo "User '$user' exists."
else
  echo "User '$user' not found."
fi
```

#### Backup a Directory

**File:** backup_dir.sh

```bash
#!/bin/bash
read -p "Enter source directory: " src
read -p "Enter backup directory: " dest
tar -czf "$dest/backup_$(date +%F).tar.gz" "$src"
echo "Backup completed successfully!"
```

#### Check Internet Connectivity

**File:** check_internet.sh

```bash
#!/bin/bash
if ping -c 1 8.8.8.8 &>/dev/null; then
  echo "Internet is working."
else
  echo "No internet connection."
fi
```

#### Find the Length of a String

**File:** string_length.sh

```bash
#!/bin/bash
read -p "Enter a string: " str
echo "Length of string: ${#str}"
```

---

### Parameter Expansion in Bash

#### ${str} — Parameter Expansion

In Bash, variables are referenced using `${variable_name}`.

`${str}` retrieves the value stored in the variable str.

**Example:**

```bash
str="hello"
echo ${str}
# Output: hello
```

So, `${str^^}` is a modified version of `${str}` — not the raw value.

#### ${str^^} — Case Conversion (Uppercase)

This is a special Bash 4+ syntax that changes the case of letters inside a variable.

**Note:** Below code will not work with `sh <filename>` as `sh <filename>` executes it on shell and not bash. So change the permission and execute it as `./<file>`

#### Convert String to Uppercase

**File:** uppercase.sh

```bash
#!/bin/bash
read -p "Enter a string: " str
echo "Uppercase: ${str^^}"
```

#### Convert String to Lowercase

**File:** lowercase.sh

```bash
#!/bin/bash
read -p "Enter a string: " str
echo "Lowercase: ${str,,}"
```

#### Reverse a String

**File:** reverse_string.sh

```bash
#!/bin/bash
read -p "Enter a string: " str
rev_str=$(echo "$str" | rev)
echo "Reversed string: $rev_str"
```

**Note:** Bash specific code - `sh <filename>` will not work.

#### Check if Two Strings are Equal

**File:** compare_strings.sh

```bash
#!/bin/bash
read -p "Enter first string: " str1
read -p "Enter second string: " str2

if [[ "$str1" == "$str2" ]]; then
  echo "Strings are equal."
else
  echo "Strings are not equal."
fi
```

**Note:** Bash specific code

#### Extract a Substring

**File:** substring_extract.sh

```bash
#!/bin/bash
read -p "Enter a string: " str
read -p "Enter starting position: " pos
read -p "Enter length: " len
echo "Substring: ${str:$pos:$len}"
```

---

#### Example 1 — Bash-specific feature that fails in /bin/sh

**Script:** example.sh

```bash
#!/bin/bash
name="vilas"
echo "Uppercase: ${name^^}"
```

**Output:**

```
Uppercase: VILAS
```

Now change the first line to:

```bash
#!/bin/sh
```

and run again.

**Output:**

```
example.sh: 3: Bad substitution
```

**Why it failed:** `/bin/sh` doesn't understand the `${var^^}` syntax (Bash-only feature). So the script works in Bash, but breaks in sh.

#### Example 2 — Arrays

**Bash version (/bin/bash):**

```bash
#!/bin/bash
colors=("red" "green" "blue")
echo "First color: ${colors[0]}"
echo "All colors: ${colors[@]}"
```

**Output:**

```
First color: red
All colors: red green blue
```

If you run the same script with `/bin/sh`:

```
syntax error: "(" unexpected
```

`/bin/sh` doesn't support arrays.

#### Example 3 — Conditional Expressions

**Bash version (/bin/bash):**

```bash
#!/bin/bash
str="devops"
if [[ $str == devops ]]; then
  echo "Match"
fi
```

Works fine — `[[ ... ]]` is a Bash keyword.

**In /bin/sh:**

```
[: not found
```

`/bin/sh` only supports single brackets `[ ... ]`.

#### Example 4 — Command substitution and arithmetic

Both `/bin/sh` and `/bin/bash` support:

```bash
#!/bin/sh
echo $((3 + 4))
```

Works fine — because arithmetic expansion `$((...))` is POSIX-compliant. So if you stick to basic syntax, `/bin/sh` is enough.

---

### Practical Guidelines

| Situation | Which to use | Why |
|-----------|-------------|-----|
| Simple, portable scripts (init, cron, Docker entrypoint) | `/bin/sh` | Works across all Unix/Linux systems, lightweight |
| Scripts using arrays, regex, string manipulation, or color output | `/bin/bash` | Full Bash features available |
| Scripts meant for automation in modern Linux distros | `/bin/bash` | Bash is default on most systems |
| Minimalist or embedded systems (like Alpine) | `/bin/sh` (linked to ash) | Lightweight |

---

### Shell Script to Create a User

#### Without Following Standards

```bash
#!/bin/bash
USERNAME="$1"
GROUPNAME="$2"

groupadd "$GROUPNAME"
useradd -m -s /bin/bash -g "$GROUPNAME" "$USERNAME"

# Add welcome message to .bashrc
echo "echo \"Welcome, $USERNAME!!\"" >> /home/$USERNAME/.bashrc

echo "Setup complete! When '$USERNAME' logs in, they'll see a welcome message."
```

#### Same Code in Standard Format

```bash
#!/bin/bash
# ===============================================
# Script Name: create_user.sh
# Description: Create a new Linux user and group,
#              set home directory and shell.
# Usage: sudo ./create_user.sh <username> <groupname>
# ===============================================

# Exit immediately if a command fails
set -e

# Check if script is run as root (user management needs root)
if [[ $EUID -ne 0 ]]; then
  echo "This script must be run as root (use sudo)"
  exit 1
fi

# Check for required arguments
if [[ $# -ne 2 ]]; then
  echo "Usage: $0 <username> <groupname>"
  exit 1
fi

USERNAME="$1"
GROUPNAME="$2"

# Step 1: Create group (if not exists)
if getent group "$GROUPNAME" > /dev/null; then
  echo "✓ Group '$GROUPNAME' already exists."
else
  echo "→ Creating group '$GROUPNAME'..."
  groupadd "$GROUPNAME"
  echo "✓ Group '$GROUPNAME' created."
fi

# Step 2: Create user (if not exists)
if id "$USERNAME" &>/dev/null; then
  echo "✓ User '$USERNAME' already exists."
else
  echo "→ Creating user '$USERNAME'..."
  useradd -m -s /bin/bash -g "$GROUPNAME" "$USERNAME"
  echo "✓ User '$USERNAME' created with home directory /home/$USERNAME"
fi

# Step 3: (Optional) Add user to additional groups
# Example: Add to 'sudo' if needed
# usermod -aG sudo "$USERNAME"

# Step 4: Display user info
echo "-----------------------------------------"
echo "User Information:"
id "$USERNAME"
echo "-----------------------------------------"

# Step 5: Set password (optional prompt)
read -p "Do you want to set a password for $USERNAME? (y/n): " choice
if [[ "$choice" == "y" || "$choice" == "Y" ]]; then
  passwd "$USERNAME"
fi

echo "✓ User setup completed successfully!"
```

---

### Assignment Question

#### Objective

Create a reusable utility script and a main script that automate project setup by creating uniquely named directories with timestamps. This exercise will help you practice **functions, sourcing scripts, argument handling, and timestamp-based directory creation** in bash.

#### Instructions

1. **Create the Utility Library (`utils.sh`)**
   - Define a `bash` function named `create_timestamped_dir()` that:
     - Takes **one argument**: the project name (e.g., "webapp")
     - Creates a directory in `/tmp` named `[project_name]-[timestamp]`, with the timestamp in `YYYYMMDD-HHMMSS` format
     - Prints the **full path** of the created directory to the console

2. **Create the Main Script (`setup_project.sh`)**
   - Make it **executable** with the correct `bash` shebang

3. **Implement the Main Logic**
   - `source` the `utils.sh` file to import the `create_timestamped_dir` function
   - Call `create_timestamped_dir` with the project name `"my-new-app"` to create the directory

#### Important Notes

- Use `source "$(dirname "$0")/utils.sh"` to import functions from the library script reliably
- Use `date +%Y%m%d-%H%M%S` to generate timestamps in the desired format
- Access function arguments inside the function using `$1`
- Use `mkdir -p` to safely create directories

#### Outcome

By completing this lab, you will be able to:

- Write reusable bash functions and import them across scripts
- Dynamically create directories with unique timestamps
- Use arguments and command substitution to make scripts flexible and automated

#### Solution: utils.sh

```bash
#!/bin/bash
# utils.sh — Utility functions for project setup

# Function to create a timestamped directory
create_timestamped_dir() {
    local project_name="$1"

    # Check if project name is provided
    if [ -z "$project_name" ]; then
        echo "Error: Project name not provided."
        return 1
    fi

    # Generate timestamp (format: YYYYMMDD-HHMMSS)
    local timestamp
    timestamp=$(date +%Y%m%d-%H%M%S)

    # Construct directory path under /tmp
    local dir_path="/tmp/${project_name}-${timestamp}"

    # Create the directory
    mkdir -p "$dir_path"

    # Print the full path of the created directory
    echo "Directory created: $dir_path"
}
```

#### Solution: setup_project.sh

```bash
#!/bin/bash
# setup_project.sh — Main script to set up a new project

# Source the utility script (located in the same directory)
source "$(dirname "$0")/utils.sh"

# Call the utility function with project name
create_timestamped_dir "my-new-app"
```

---

### Additional Topic: ACLs (Access Control Lists)

#### 1. What are ACLs?

ACLs allow you to define fine-grained permissions for multiple users or groups on the same file or directory — something not possible with basic UNIX permissions.

**Example:** Normally you can assign access to:

- One owner
- One group
- Everyone else (others)

With ACLs, you can say things like: "User john can read this file, mary can write it, and devgroup can execute it."

#### 2. Checking if ACLs are enabled

Most modern filesystems (ext4, xfs, btrfs) support ACLs by default.

**To confirm:**

```bash
mount | grep acl
```

If you see `acl` in the mount options, it's enabled. If not, remount with ACL support:

```bash
sudo mount -o remount,acl /home
```

Or add `acl` to `/etc/fstab` for persistence:

```
UUID=xxxx /home ext4 defaults,acl 0 2
```

#### 3. Viewing ACLs

To view ACLs on a file or directory:

```bash
getfacl filename
```

**Example:**

```bash
$ getfacl project.txt
# file: project.txt
# owner: root
# group: root
user::rw-
user:john:r--
group::r--
mask::r--
other::---
```

This shows normal owner/group permissions plus extra ACL entries.

#### 4. Setting ACLs

Use `setfacl` to assign ACL entries.

**Give a user read access:**

```bash
setfacl -m u:john:r-- project.txt
```

**Give a group write access:**

```bash
setfacl -m g:developers:rw- project.txt
```

**Verify:**

```bash
getfacl project.txt
```

#### 5. Removing ACL entries

**Remove one entry:**

```bash
setfacl -x u:john project.txt
```

**Remove all ACLs:**

```bash
setfacl -b project.txt
```

#### 6. Setting ACLs on directories (and recursive)

**Example:**

```bash
setfacl -R -m u:john:rwX /var/www/
```

- `-R` → recursive
- `X` → execute permission only on directories (smart mode)

#### 7. Default ACLs (for newly created files)

Default ACLs apply to new files/directories created inside a directory.

**Example:**

```bash
setfacl -d -m u:john:rwX /var/www/
```

Now any new file in `/var/www/` will automatically give John read/write access.

**Check:**

```bash
getfacl /var/www/
```

#### 8. Understanding the "mask" field

When multiple ACL entries exist, Linux uses the mask to define the maximum allowed permissions for all users/groups other than the owner.

You can modify it with:

```bash
setfacl -m m::r-- file.txt
```

Even if an ACL entry grants `rw`, if the mask is `r--`, the user effectively gets read-only access.

#### 9. Integrating ACLs with scripts

**Example: give a team shared access automatically:**

```bash
#!/bin/bash
SHARE_DIR="/data/team"
USER_LIST="alice bob charlie"

for user in $USER_LIST; do
  setfacl -m u:$user:rwx $SHARE_DIR
done
```

**Make it executable:**

```bash
chmod +x set_team_acl.sh
```

---

## Version Control with Git

### Getting Started with Git

### Understanding Version Control - A Developer's Journey

#### The Problem: Life Without Version Control

Imagine a development team working on a project together. They're sharing code by emailing files back and forth:

"Attached is `project_final_v2_FINAL_updated.py`."

Before long, confusion reigns. Which version is current? Whose changes are included? One developer's updates accidentally overwrite another's work. This chaos is exactly why version control systems exist.

**Version Control** provides a systematic way to track every modification to your codebase over time.

#### Source Code Management (SCM) Explained

Source Code Management systems enable teams to collaborate on code while maintaining a complete history of changes.

SCM systems fall into three categories:

| Category | Description | Examples |
|----------|-------------|----------|
| **Local VCS** | Stores versions only on your local machine | RCS (Revision Control System) |
| **Centralized VCS** | Single server stores all versions; clients check out files | SVN (Subversion), CVS |
| **Distributed VCS** | Every developer has a complete copy of the repository | Git, Mercurial |

**Git operates as a distributed system** - every clone is a full repository with complete history. This enables offline work, multiple backup copies, and flexible collaboration workflows.

Git has become the de facto standard for version control in modern software development.

---

### Comparison of Repository Types

#### Chapter 3: Installing Git — The Developer's Toolkit

Maya opened her terminal. To begin her Git journey, she needed the tool itself.

```bash
sudo su
yum update
yum install git

# or, for Ubuntu users:
apt update -y
apt install git
```

Then she verified:

```bash
git --version
```

Git replied with a version number — the sword was ready.

#### Chapter 4: Configuring Git — The Identity Scroll

Linus appeared again: "Before you write history, you must sign your name in every chapter."

So Maya set her identity:

```bash
git config --global user.name "Maya Codeheart"
git config --global user.email "maya@codeville.dev"
git config --global core.editor "vim"
```

From then on, every commit she made would bear her signature.

#### Chapter 5: The Gateway — SSH Setup

Now, to share code with the outside world (GitHub!), she needed a secure connection.

She created SSH keys (the magic keys to GitHub's castle):

```bash
ssh-keygen -t rsa -b 4096 -C "maya@codeville.dev"
```

Then, she copied the public key and added it to her GitHub account's settings. Her computer was now trusted by GitHub's servers — no password needed every time she pushed code.

#### Chapter 6: GitHub — The Kingdom of Collaboration

GitHub was a vast land — filled with repositories (castles) and branches (towers). It was where developers across the world stored, shared, and collaborated on code.

To enter, Maya created an account on https://github.com. Then she created a new repository called "demo-project".

#### Chapter 7: Starting the Project

Maya began locally.

```bash
mkdir demo
cd demo
ls -a
```

She saw an empty folder — her blank canvas.

She initialized it as a Git repository:

```bash
cd demo
git init
```

A hidden `.git` folder appeared — her local repository was born. Now Git was watching everything.

She checked:

```bash
ls -a
```

and saw `.git` — the secret database where Git stores every version.

#### Chapter 8: The Four Kingdoms of Git

Linus drew a map on the wall:

| Area | Also Called | Description | Example Command |
|------|-------------|-------------|-----------------|
| **Working Tree** | "Workspace" | Where you edit actual files | `git status` shows modified/untracked files |
| **Staging Area** | "Index" / "cache" | Where you prepare files for commit | `git add file.txt` moves files here |
| **Local Repository** | ".git directory" | Stores commits and history locally | `git commit` saves changes here |
| **Remote Repository** | "Origin" | Hosted copy on GitHub for sharing | `git push` uploads your commits |

"Every journey moves files through these four lands," said Linus.

#### Chapter 9: Creating & Tracking Files

Maya began:

```bash
touch Abc.txt
touch Xyz.txt
git status
```

Git replied: "Untracked files: Abc.txt, Xyz.txt"

They weren't yet part of the story.

She staged one:

```bash
git add Abc.txt
```

When she peeked inside `.git/objects/`, a new folder appeared — "The first hash has been born!"

Each object represented a snapshot of her file.

Then:

```bash
git status
```

Git said: "Changes to be committed: Abc.txt" and "Untracked files: Xyz.txt"

#### Chapter 10: The First Commit

Maya sealed her first chapter into Git history:

```bash
git commit -m "Learn git commit"
```

Git responded with: "[master (root-commit)] Learn git commit"

She peeked again inside `.git/objects/` — More mysterious folders appeared, each representing a commit, tree, or blob object.

Linus smiled: "Each commit is a snapshot of your project at a moment in time. You can always return to it."

#### Chapter 11: The Great Push — Connecting to GitHub

Everything so far happened locally — no internet needed. Now it was time to share her work with others.

She connected her local repo to GitHub:

```bash
git remote add origin git@github.com:maya-codeheart/demo-project.git
```

Then she pushed it up:

```bash
git push origin main
```

The repository on GitHub lit up — her code was now online.

#### Chapter 12: Exploring & Comparing

Later, Maya made changes and wanted to see what was different.

She used:

```bash
git diff
```

→ shows all changes made in the working directory compared to the last commit.

She staged those changes:

```bash
git add .
```

Now she wanted to see only what's staged:

```bash
git diff --cached
```

→ shows differences between the staging area and the last commit — i.e., what will be committed next.

#### Chapter 13: The Scrolls of Knowledge

Whenever Maya got stuck, she turned to the Git manual:

```bash
man git
```

But when she needed only a quick summary:

```bash
git add -h
```

The concise guide reminded her of command syntax without overwhelming detail.

#### Chapter 14: Cloning and Collaboration

Leo wanted to contribute. He cloned the repo to his machine:

```bash
git clone git@github.com:maya-codeheart/demo-project.git
```

Now he had an exact copy — all commits, branches, and history.

They worked on different features, merged changes, and used Git branches to collaborate safely.

#### Chapter 15: The Bigger Picture — The Circle of Git Life

Here's how Maya summarized it for her team:

```
Working Tree → git add → Staging Area → git commit → Local Repo → git push → Remote Repo
```

And when someone else changes the remote repo, they can bring updates down:

```bash
git pull
```