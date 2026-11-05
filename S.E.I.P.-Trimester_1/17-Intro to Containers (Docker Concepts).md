<div align="center"><img src="https://github.com/ksyv/holbertonschool-web_front_end/blob/main/baniere_holberton.png"></div>

# Intro to Containers (Docker Concepts)

## Table of Contents :

  - [0. Computing Environment](#subparagraph0)
  - [1. Identifying Development Challenges](#subparagraph1)
  - [2. Preparing the Local Environment](#subparagraph2)
  - [3. Pulling and Running a Basic Container](#subparagraph3)
  - [4. Inspecting Images and Containers](#subparagraph4)
  - [5. Creating a Custom Dockerfile](#subparagraph5)
  - [6. Observing Docker Build Cache Behavior](#subparagraph6)
  - [7. Understanding the Container Lifecycle](#subparagraph7)
  - [8. Volumes and Persistence Basics](#subparagraph8)
  - [9. Cleaning Up the Docker System State](#subparagraph9)
## **Introduction**

Modern software development requires environments that are predictable, reproducible, and easy to share. As applications become more complex, configuring systems manually leads to inconsistencies, hidden dependencies, and difficult-to-reproduce errors.

Containers address these problems by packaging an application together with its runtime environment in a lightweight, isolated unit. Instead of depending on how a machine is configured, containers provide a consistent execution context that behaves the same way across different systems.

This project introduces the foundational concepts of containerization using Docker. The emphasis is on understanding how containers work, what problems they solve, and how their behavior differs from traditional execution environments.

---

## **Context**

Containers define a specific way of running software:

* Applications execute inside isolated environments.
* Filesystems are composed of immutable layers with a temporary writable layer.
* Processes have a defined lifecycle that starts and ends explicitly.
* Data persistence must be configured intentionally.

This project explores these characteristics through observation and reasoning. By interacting directly with containers, inspecting their structure, and modifying their behavior, you will develop a mental model of how containerized systems operate and why they are widely used in modern development workflows.

---

## **Learning Objectives**

By completing this project, you will be able to:

* Explain the differences between physical machines, virtual machines, and containers.
* Describe the problems containers are designed to solve.
* Install Docker and verify that the container runtime is functioning.
* Pull images from a container registry and run basic containers.
* Inspect containers and images to understand configuration, metadata, and runtime information.
* Understand the purpose and structure of a Dockerfile.
* Build custom images and reason about image layers.
* Explain how Docker reuses or rebuilds layers during image builds.
* Describe how containers move through different lifecycle states.
* Distinguish between ephemeral container storage and persistent volumes.
* Manage disk usage by removing unused Docker resources.

These objectives focus on understanding behavior, causality, and system design rather than memorizing commands.

---

## **Resources**

The following resources are recommended for research and reference:

### **Official Documentation**

* Docker Overview:
  [https://docs.docker.com/get-started/overview/](/rltoken/CWf0UEavtbjb1-dwKxsllw)
* Docker Installation Guide:
  [https://docs.docker.com/get-docker/](/rltoken/CaEBI3VtsbmsMJWtrgSyDA)
* Docker Command-Line Reference:
  [https://docs.docker.com/engine/reference/commandline/docker/](/rltoken/E3xmzS-z8m0v2wN6OxLd9A)
* Dockerfile Reference:
  [https://docs.docker.com/engine/reference/builder/](/rltoken/1KjrU3Qd23EW1wGTfRRC_Q)

### **Storage and Persistence**

* Docker Storage Overview:
  [https://docs.docker.com/storage/](/rltoken/MZl5aqsg4i5AtoAkIMcLQQ)
* Docker Volumes Documentation:
  [https://docs.docker.com/storage/volumes/](/rltoken/8AnTybE7wedHkWJUgifing)

### **Images and Layers**

* Images, Containers, and Storage Drivers:
  [https://docs.docker.com/storage/storagedriver/](/rltoken/yUzh9mddjR5YOMZF7OoqnQ)

### **Supplementary Reading**

* Containers vs. Virtual Machines (conceptual comparison):
  [https://www.redhat.com/en/topics/containers/containers-vs-vms](/rltoken/BTKBJqzlvgq0srN1bVnE1Q)

You are expected to use these resources to **investigate, verify, and reason** about container behavior rather than relying on surface-level explanations.


## Task
### 0. Computing Environment <a name='subparagraph0'></a>

### **Introduction**

Physical machines, virtual machines, and containers differ in how they use hardware, manage isolation, and run workloads. Understanding these differences is essential for anyone working with modern infrastructure. This activity requires interpreting a set of characteristics and determining which environment each one describes.

By analyzing instead of memorizing, you strengthen your ability to reason about system behavior — a skill that becomes increasingly important when you begin working with real containerized workflows.

### Objective

Map a set of characteristic to the environment where that applies.

Environments:

* Physical Machine
* Virtual Machine
* Container

---

### 1. Identifying Development Challenges <a name='subparagraph1'></a>

### **Introduction**

Containers did not become popular simply because they are lightweight. They solve specific and recurring problems developers face when working across different machines, operating systems, and dependency sets. To understand why containers matter, you must be able to recognize these problems when you see them and understand which container feature addresses them.

This activity requires analyzing multiple development-related situations and identifying the primary benefit of containers demonstrated by each one. Instead of writing explanations, you will classify each scenario according to which container advantage it represents.

This builds the foundation for evaluating when containerization is appropriate and when it is unnecessary, a key competency for any modern software engineer.

### **Objective**

Link each scenario to the container capability that solves or mitigates the situation. You must reason about the underlying problem (e.g., environment drift, reproducibility, isolation, portability).

**Capabilities:**

* `CONSISTENCY` → Ensuring identical environments across machines
* `ISOLATION` → Preventing dependencies from interfering with each other or the host
* `PORTABILITY` → Running the same packaged application on any supported system
* `REPRODUCIBILITY` → Guaranteeing deterministic builds and executions
* `LIGHTWEIGHT` → Achieving fast start-up and low-overhead execution

#### **Instructions**

1. Review official documentation and reliable sources describing core container advantages.
2. Understand what each concept means in practice.
3. Choose the correct classification code for each scenario based on container behavior and purpose.
4. Each scenario corresponds to one of the five container benefits listed above.

---

### 2. Preparing the Local Environment <a name='subparagraph2'></a>

### **Introduction**

Before any meaningful interaction with containers, a functioning Docker runtime must be installed locally. Docker Desktop provides the Docker Engine, system tray controls, and the command-line interface required to pull images, run containers, and inspect container states.

A correct installation ensures that the environment behaves consistently with course expectations. This activity focuses on verifying that the installation works and that the Docker CLI responds correctly. Understanding how to validate your own environment is an essential real-world skill: developers frequently need to confirm whether the issue is their code or a misconfigured runtime.

### **Objective**

Install Docker Desktop and verify that both the application and the command-line interface operate correctly.

### **Instructions**

1. Download Docker Desktop for your operating system using the official documentation:

* https://docs.docker.com/get-docker/

1. Complete the installation according to your platform’s requirements.
Ensure that Docker Desktop launches successfully and shows that the Docker Engine is running (e.g., the status indicator is green or shows “Running”).
2. Open a terminal or command prompt and execute the following diagnostic command:

```css
docker --version
```

This must return the version of the Docker client installed. An example of valid output (your version may differ):

```undefined
Docker version 26.0.1, build f46102e
```

1. Next, verify that the Docker Engine is active by running:

```undefined
docker info
```

This command contacts the engine and prints configuration and system details. A small excerpt of expected output (your values will differ):

```yaml
Client:
    Version:           26.0.1
   ...

   Server:
    Containers:        0
    Images:            0
    Storage Driver:    overlay2
```

Seeing a **Server** section confirms that the Docker daemon is reachable.

1. Finally, test that Docker can run a container by executing:

```undefined
docker run hello-world
```

If the installation is correct, you should see a message similar to:

```css
Hello from Docker!
   This message shows that your installation appears to be working correctly.
```

The image will be downloaded automatically if it is not already present.

1. No files need to be created for this activity.

---

### 3. Pulling and Running a Basic Container <a name='subparagraph3'></a>

### **Introduction**

Running a container for the first time is a key milestone in learning how containerized environments work. Unlike traditional applications, containers bundle their own isolated environment and execute consistently across systems. Pulling an image retrieves a ready-to-run packaged filesystem and metadata, while running the container launches a process inside that isolated environment.

This activity focuses on verifying that your Docker installation can pull images from a registry and run them successfully. These two abilities—retrieving images and executing them—are the foundation for virtually every container workflow in real development environments.

### **Objective**

Confirm that your local Docker installation can download images and execute containers using standard official images.

### **Instructions**

1. Open a terminal or command prompt where Docker is available.
2. Pull the official **hello-world** image from Docker Hub:

```undefined
docker pull hello-world
```

A correct execution prints messages describing the steps completed. An example of valid output (your digest and layers may differ):

```yaml
Using default tag: latest
   latest: Pulling from library/hello-world
   Digest: sha256:...
   Status: Downloaded newer image for hello-world:latest
```

1. Run the container based on this image:

```undefined
docker run hello-world
```

When executed successfully, the container prints a friendly confirmation message and exits. You should see something similar to:

```css
Hello from Docker!
   This message shows that your installation appears to be working correctly.
```

1. Pull a second lightweight image, **alpine**, which will be used throughout later activities:

```undefined
docker pull alpine
```

Expected output includes lines indicating that one or more layers were downloaded.

1. Start an interactive shell inside a new container created from the `alpine` image:

```undefined
docker run -it alpine sh
```

Once inside the container, confirm you are running in an isolated environment by executing:

```bash
uname -a
```

and

```bash
ls /
```

These commands should reveal a minimal filesystem with a different root directory from your host.

1. Exit the container by typing:

```bash
exit
```

1. No files need to be created or submitted.

---

### 4. Inspecting Images and Containers <a name='subparagraph4'></a>

## **Introduction**

Images and containers form the foundation of Docker’s execution model. Images define *what* a container will look like; containers represent a running instance with its own state and lifecycle. Inspecting them reveals how Docker structures data, tracks configuration, handles filesystem changes, and reports real-time behavior.

By exploring these inspection commands, you begin to understand Docker beyond surface-level usage. The conceptual classification that follows reinforces how image layers, container layers, metadata, and runtime information differ.

### **Practical Exploration**

The following actions help you build intuition about how Docker exposes information. Each command explanation clarifies what it does and why it matters.

#### **Listing images**

```undefined
docker images
```

**Purpose:** Displays all locally stored images. Shows repository, tag, image ID, size, and creation date.

#### **Listing running containers**

```undefined
docker ps
```

**Purpose:** Lists only containers that are currently executing. Indicates status, runtime command, container name, and more.

#### **Listing all containers, including stopped ones**

```css
docker ps -a
```

**Purpose:** Lists *all* containers, regardless of state. **Parameter:** `-a` (all) includes exited containers.

#### **Creating a container for inspection**

```css
docker run -it --name inspect-demo alpine sh
```

**Purpose:** Launches a new container and starts an interactive shell in it. **Parameters:**

* `-i` → keeps STDIN open
* `-t` → allocates a pseudo-terminal
* `--name inspect-demo` → assigns a readable name
* `alpine` → base image
* `sh` → shell executed inside the container

Inside the container:

```bash
echo "test" > /tmp/example.txt
```

Creates a file inside the container’s writable layer.

```bash
ls /tmp
```

Shows that the file exists in the container filesystem.

Exit the container:

```bash
exit
```

### **Inspecting container metadata**

```undefined
docker inspect inspect-demo
```

**Purpose:** Shows detailed JSON metadata. Includes environment variables, config, mounts, networking, and other persistent properties.

### **Viewing container logs**

```undefined
docker logs inspect-demo
```

**Purpose:** Prints the container’s STDOUT/STDERR history. Useful when applications inside containers produce output or errors.

### **Viewing live resource usage**

```undefined
docker stats
```

**Purpose:** Displays real-time CPU, memory, network, and I/O usage of running containers. Displayed values change continuously as the container runs.

---

### 5. Creating a Custom Dockerfile <a name='subparagraph5'></a>

### **Introduction**

A Dockerfile describes how an image is built. It defines the base environment, the files added, the commands executed to configure the image, and the default behavior when a container starts. Understanding Dockerfile instructions is essential because images define the foundation for all containerized applications. This activity introduces the core structure of a Dockerfile and how it defines layered, reproducible environments.

The practical part guides you through writing a simple Dockerfile and building an image from it. The conceptual classification ensures you understand what each common instruction does.

### **Practical Exploration**

The following actions familiarize you with the mechanics of creating, building, and running a custom image. They do not produce files for validation but must be performed to understand the conceptual portion.

#### **Creating the project directory**

Create a directory named:

```undefined
dockerfile_project
```

Enter it:

```bash
cd dockerfile_project
```

**Purpose:** Keeps the Dockerfile and related files isolated in a clean workspace.

#### **Creating a file to include in the image**

Create a small text file:

```bash
echo "Hello from inside the image" > message.txt
```

**Purpose:** This file will be embedded into the image using a Dockerfile instruction. `echo` writes the string into a file named `message.txt`.

#### **Writing the Dockerfile**

Create a file named:

```undefined
Dockerfile
```

Inside it, you must include:

* A `FROM` instruction defining the base image (`alpine`).
**Purpose:** Specifies the starting filesystem and environment.
* A `COPY` instruction adding `message.txt` into the image.
**Purpose:** Places files into the filesystem of the image.
* A `RUN` instruction installing at least one package.
Example packages: `curl` for Alpine (`apk add curl`), or `requests` if using Python + pip.
**Purpose:** Executes build-time commands to modify the image.
* A `CMD` instruction defining the default command executed when a container starts.
Example:

```css
CMD ["cat", "/message.txt"]
```

This produces a minimal but functional image demonstrating the core Dockerfile lifecycle.

#### **Building the image**

From inside `dockerfile_project`, build the custom image:

```undefined
docker build -t mycustomimage .
```

**Purpose:**

* `docker build` constructs an image from a Dockerfile.
* `-t mycustomimage` assigns a tag (a human-readable name).
* `.` tells Docker to use the current directory as the build context.

When successful, the output will show build steps corresponding to each instruction in the Dockerfile.

#### **Running the image**

Execute the custom image:

```undefined
docker run mycustomimage
```

**Purpose:** Creates a container from the newly built image and runs the default command defined with `CMD`.

You should see the message printed from inside the image.

---

### 6. Observing Docker Build Cache Behavior <a name='subparagraph6'></a>

### **Introduction**

Docker images are built in layers. Each Dockerfile instruction typically creates a new layer, and Docker can reuse layers from previous builds when the instruction and its context have not changed. This *build cache* makes rebuilds much faster, especially when only a small part of the Dockerfile changes.

Understanding how this cache behaves is crucial for efficient image design. Poorly structured Dockerfiles rebuild unnecessarily and slow down feedback loops. Well-structured ones take advantage of caching so that only the truly changed parts rebuild.

This activity combines a practical build/rebuild exercise with a conceptual classification of how caching works.

### Practical Exploration

The practical goal is to:

* Build your existing custom image.
* Run it to confirm it works.
* Modify one line in the Dockerfile.
* Rebuild and observe which layers are reused and which are rebuilt.

No files are produced for evaluation here, but performing these actions is necessary to understand the conceptual part.

#### Using the previous Dockerfile

Use the same directory created in the previous activity (for example, `dockerfile_project`) containing:

* A `Dockerfile` based on `alpine` or `python`.
* A `message.txt` file copied into the image.
* At least one `RUN` instruction installing a package.
* A `CMD` instruction that prints the message or runs a simple program.

If that directory does not exist anymore, recreate it with the same structure before continuing.

#### Building the initial image

From inside the project directory, build an image with a clear tag:

```bash
docker build -t mycustomimage:v1 .
```

**Purpose:**

* `docker build` creates an image from the Dockerfile and build context.
* `-t mycustomimage:v1` assigns the tag `mycustomimage:v1` to the resulting image.
* `.` tells Docker to use the current directory as the build context.

During the build, pay attention to lines such as `Using cache` or `Running in ...`, as they indicate whether Docker is reusing a cached layer or executing the instruction again.

#### Running the image

Run the image to confirm it behaves as expected:

```bash
docker run mycustomimage:v1
```

**Purpose:**

* `docker run` creates a container from `mycustomimage:v1` and runs the default command defined in `CMD`.

You should see the expected output (for example, the content of `message.txt`).

#### Modifying the Dockerfile

Choose **one single Dockerfile instruction** to change in a meaningful way. For example:

* Modify the `RUN` instruction that installs packages by adding an extra package.
Example (Alpine):

```Dockerfile
RUN apk add --no-cache curl
```

changed to:

```Dockerfile
RUN apk add --no-cache curl wget
```

or

* Change the `CMD` instruction to print an additional line or run a slightly different command.

The change must be significant enough that Docker treats that instruction as different from the previous build.

#### Rebuilding with a new tag

Rebuild the image with a **new tag**:

```bash
docker build -t mycustomimage:v2 .
```

**Purpose:**

* Reuses existing cached layers when possible.
* Builds new layers when instructions or their context have changed.
* `mycustomimage:v2` is a new tag pointing to the newly built image.

While the build runs, carefully watch which instructions show `Using cache` and which ones run again. Instructions before the change may be cached; the modified instruction and those after it are usually rebuilt.

Run the new image:

```bash
docker run mycustomimage:v2
```

Verify that the visible behavior reflects the change you made (for example, additional output or changed behavior).

**Repo:**

* GitHub repository: `holbertonschool-docker`
* Directory: `intro_to_containers`
* File: `docker_build_cache_behavior.csv`

---

### 7. Understanding the Container Lifecycle <a name='subparagraph7'></a>

### **Introduction**

A container is not just a process running in isolation — it transitions through multiple states such as created, running, stopped, restarted, and removed. Understanding these states is essential for controlling application behavior, debugging, and predicting how changes inside a container persist (or fail to persist).

Containers are inherently **ephemeral**. They start quickly, run a process, and stop when that process exits. Their writable filesystem layer exists only for the life of the container unless external volumes are used. This activity explores that lifecycle and the consequences of container recreation.

### **Practical Exploration**

These actions help build intuition about lifecycle transitions and filesystem persistence. No files must be submitted for this portion.

#### **Creating and starting a container**

Run the following:

```css
docker run -it --name lifecycle-demo alpine sh
```

**Purpose:** Creates a new container named `lifecycle-demo` from the `alpine` image and opens an interactive shell.

**Parameters:**

* `-i` → keeps STDIN open
* `-t` → allocates a terminal
* `--name lifecycle-demo` → assigns a reusable container name
* `alpine` → base image
* `sh` → shell run inside the container

Inside the container, create a file:

```bash
echo "persistent?" > /tmp/testfile.txt
```

Verify it exists:

```bash
ls /tmp
```

Exit the container:

```bash
exit
```

#### **Stopping and starting again**

Start the same container:

```sql
docker start lifecycle-demo
```

**Purpose:** Moves the container from the “stopped” state to the “running” state.

Attach to it:

```bash
docker exec -it lifecycle-demo sh
```

**Purpose:** Enters a running container without recreating it.

Check whether `/tmp/testfile.txt` still exists.

Exit again:

```bash
exit
```

Stop the container:

```vbnet
docker stop lifecycle-demo
```

#### **Restarting the container**

```undefined
docker restart lifecycle-demo
```

**Purpose:** Stops and immediately starts the same container. Check again that the file persists:

```bash
docker exec -it lifecycle-demo ls /tmp
```

Exit:

```bash
exit
```

#### **Removing and recreating the container**

Remove the container:

```bash
docker rm lifecycle-demo
```

**Purpose:** Deletes the container *and its writable layer*.

Create a new container with the same name:

```css
docker run -it --name lifecycle-demo alpine sh
```

Check whether `/tmp/testfile.txt` exists. It should not, the container starts fresh from the image.

Exit:

```bash
exit
```

---

### 8. Volumes and Persistence Basics <a name='subparagraph8'></a>

### **Introduction**

Containers are intentionally ephemeral. Their writable layer disappears when the container is removed, which means data stored inside the container’s filesystem is not preserved by default. Volumes solve this problem by providing a persistent, host-managed storage mechanism that survives container deletion. Understanding volumes is essential for developing real-world applications such as databases, logs, and user-generated content.

This activity introduces the basics of Docker volumes and how they behave across container lifecycles.

### **Practical Exploration**

These actions will help you understand how volumes provide persistence independent of container lifetime.

#### **Creating a volume**

Create a named volume using:

```lua
docker volume create mydata
```

**Purpose:** Creates a persistent storage location managed by Docker. `mydata` is the name of the volume, which you will reference later.

You can confirm its existence with:

```bash
docker volume ls
```

#### **Attaching the volume to a container**

Run a container that mounts the volume at `/data`:

```bash
docker run -it --name volume-demo -v mydata:/data alpine sh
```

**Parameters Explained:**

* `-v mydata:/data`
Mounts the `mydata` volume to the container’s `/data` directory.
Any file written in `/data` persists outside the container.
* `alpine`
The base image.
* `sh`
Shell process inside the container.

Inside the container, write a file:

```bash
echo "saved across containers" > /data/example.txt
```

Verify it exists:

```bash
ls /data
```

Exit:

```bash
exit
```

#### **Destroying the container**

Remove the container:

```bash
docker rm volume-demo
```

**Purpose:** Deletes the container *and its writable layer*, but **does not** delete volumes.

Verify the volume still exists:

```bash
docker volume ls
```

#### **Recreating a container with the same volume**

Run a new container using the same volume:

```bash
docker run -it --name volume-demo2 -v mydata:/data alpine sh
```

Inside the container:

```bash
ls /data
```

You should see `example.txt`, demonstrating persistence beyond container deletion.

Exit:

```bash
exit
```

---

### 9. Cleaning Up the Docker System State <a name='subparagraph9'></a>

### **Introduction**

Docker accumulates data over time: unused images, stopped containers, orphaned volumes, networks, and various cached layers. Without cleanup, disk usage increases unnecessarily, builds slow down, and outdated artifacts remain on the system. Learning to manage Docker resources is essential for maintaining a healthy development environment.

This activity introduces practical cleanup commands and requires conceptual classification of what each cleanup operation affects.

### **Practical Exploration**

The following actions help you understand how Docker consumes disk space and how cleanup commands affect the system. No files need to be submitted.

#### **Checking current disk usage**

```bash
docker system df
```

**Purpose:** Displays how much disk space images, containers, local volumes, and cache layers consume. This command helps you compare resource usage before and after cleanup.

#### **Listing unused containers and images**

List all containers:

```css
docker ps -a
```

**Purpose:** Shows both running and stopped containers. Stopped containers may be safe to remove.

List all images:

```undefined
docker images
```

**Purpose:** Displays images stored on the system, including unused ones.

#### **Removing unused containers**

```undefined
docker container prune
```

**Purpose:** Deletes all stopped containers. Docker will ask for confirmation before removing them.

#### **Removing unused images**

```undefined
docker image prune
```

**Purpose:** Removes dangling images — images not associated with any tag or running container.

To remove **all** unused images (not just dangling ones), use:

```css
docker image prune -a
```

**Parameter:**

* `-a` → remove all unused images.

Use this option carefully: it erases images that may be needed later.

#### **Removing unused networks**

```undefined
docker network prune
```

**Purpose:** Deletes networks not used by any container.

#### **Removing build cache and unused data**

```undefined
docker builder prune
```

**Purpose:** Clears cached build layers that are no longer needed. Useful when Docker builds consume significant space.

#### **Removing everything unused**

```perl
docker system prune
```

**Purpose:** Combines multiple prune operations to remove unused containers, images, networks, and build cache.

To include unused volumes as well:

```sql
docker system prune --volumes
```

**Parameter:**

* `--volumes` → removes unused volumes (a more destructive cleanup).

#### **Checking disk usage again**

Run:

```bash
docker system df
```

Compare with your earlier result to confirm that space was reclaimed.

---


## Authors
Ksyv - [GitHub Profile](https://github.com/ksyv)
