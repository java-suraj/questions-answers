# DevOps: Docker & Kubernetes

### Question 1

What is a Docker container and how does it differ from a Virtual Machine (VM)?

### Answer

A container is a lightweight, standalone, executable package of software that includes everything needed to run it. Unlike VMs, containers share the host's OS kernel instead of having their own, making them much faster and more efficient.

### Explanation

- **Isolation**: Containers use Linux namespaces and cgroups for isolation.
- **Size**: Containers are MBs; VMs are GBs.
- **Portability**: "Build once, run anywhere."

---

### Question 2

Explain the difference between a Docker "Image" and a "Container".

### Answer

A Docker Image is a read-only template used to create containers. A Container is a running instance of an image.

### Explanation

- **Analogy**: Image is the Class; Container is the Object.

---

### Question 3

What is a Docker "Layer" and why is it important?

### Answer

Docker images are built from a series of read-only layers. Each instruction in a Dockerfile creates a new layer.

### Explanation

- **Caching**: Docker caches layers. If you only change the last line of your Dockerfile, Docker will reuse the cached layers for all previous steps, speeding up the build.
- **Storage**: Layers are shared across images, saving disk space.

---

### Question 4

Explain Multi-stage builds in Docker.

### Answer

A feature that allows you to use multiple `FROM` statements in a single Dockerfile. You can use one stage for building (e.g., with Maven) and another for running (with just a JRE).

### Explanation

- **Benefit**: Significantly reduces the final image size by excluding build tools and intermediate artifacts.

---

### Question 5

What is Kubernetes (K8s) and what problem does it solve?

### Answer

K8s is a container orchestration platform that automates the deployment, scaling, and management of containerized applications.

### Explanation

- **Problems Solved**: Service Discovery, Load Balancing, Self-healing (restarting failed containers), Horizontal Scaling, and Secrets/Config management at scale.

---

### Question 6

Explain the core K8s objects: Pod, Service, Deployment, and ConfigMap.

### Answer

- **Pod**: The smallest deployable unit (wraps one or more containers).
- **Service**: Provides a stable IP address and DNS name for a set of Pods.
- **Deployment**: Manages the desired state of Pods (how many replicas).
- **ConfigMap**: Stores non-confidential configuration data (e.g., environment variables).

---

### Question 7

What is a "Kubernetes Node" and "Cluster"?

### Answer

A **Cluster** is a set of nodes. A **Node** is a worker machine (physical or virtual) that runs the containerized applications managed by the K8s control plane.

---

### Question 8

Explain "Liveness" vs "Readiness" Probes.

### Answer

- **Liveness**: Tells K8s if the container is alive. If it fails, K8s restarts the container.
- **Readiness**: Tells K8s if the container is ready to serve traffic. If it fails, the Pod is removed from Service load balancers.

---

### Question 9

What are Kubernetes "Namespaces"?

### Answer

A way to divide cluster resources between multiple users or projects, providing a scope for names and resource quotas.

---

### Question 10

How do you manage Secrets in Kubernetes?

### Answer

By using **Secrets** objects, which are similar to ConfigMaps but specifically designed to hold sensitive information like passwords or API keys, stored in base64.

### Explanation

- **Production Tip**: For better security, integrate K8s with external secret managers like AWS Secrets Manager or HashiCorp Vault.

---

### Question 11

What is a "Helm" chart?

### Answer

Helm is a package manager for Kubernetes. A "Chart" is a collection of files that describe a related set of Kubernetes resources.

### Explanation

- **Templating**: Allows you to package your application and deploy it with different configurations for different environments (Dev, Staging, Prod) using a single command.

---

### Question 12

Explain "Container Orchestration" and its benefits.

### Answer

Managing the lifecycle of containers in complex, dynamic environments. Benefits include high availability, easy updates (rolling updates), and efficient resource utilization.
