# Kubernetes Cloud Benchmarking & Observability Platform

A containerized **cloud benchmarking and observability platform** built with **Kubernetes, Docker, Python, Prometheus, and Grafana**.

The project deploys a CPU-intensive Java benchmarking application to Kubernetes, generates configurable HTTP workloads using a custom Python load generator, and monitors application behaviour through real-time CPU and memory metrics collected by Prometheus and visualized in Grafana.

The platform demonstrates practical cloud-native engineering concepts including **containerization, Kubernetes orchestration, service discovery, workload generation, observability, performance benchmarking, and infrastructure monitoring**.

Originally developed as part of the **CSC8110 Cloud Computing** module at Newcastle University and subsequently organized as a reproducible cloud engineering portfolio project.

---

## Architecture

```text
                         Kubernetes / MicroK8s Cluster
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│   ┌──────────────────────┐        HTTP Requests                     │
│   │  Python Load         │ ─────────────────────────┐               │
│   │  Generator           │                          │               │
│   │                      │                          ▼               │
│   │  • Configurable load │                ┌─────────────────────┐   │
│   │  • Response timing   │                │ Java Benchmark App  │   │
│   │  • Failure tracking  │                │                     │   │
│   └──────────────────────┘                │ PrimeCheck workload │   │
│                                           │ Port 8080           │   │
│                                           └──────────┬──────────┘   │
│                                                      │              │
│                                                      │ Metrics      │
│                                                      ▼              │
│                                           ┌─────────────────────┐   │
│                                           │    Prometheus       │   │
│                                           │                     │   │
│                                           │ Metrics Collection  │   │
│                                           └──────────┬──────────┘   │
│                                                      │              │
│                                                      ▼              │
│                                           ┌─────────────────────┐   │
│                                           │      Grafana        │   │
│                                           │                     │   │
│                                           │ CPU / Memory        │   │
│                                           │ Visualization       │   │
│                                           └─────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Key Features

* **Kubernetes application deployment** using declarative Deployment and Service manifests.
* **Containerized Java benchmark workload** performing computationally intensive prime-number checks.
* **Custom Python load generator** for generating continuous HTTP workloads.
* **Configurable workload parameters** using Kubernetes environment variables.
* **Request failure tracking** and response-time measurement.
* **10-second request timeout handling** for failed or unresponsive requests.
* **Docker containerization** of the load-generation component.
* **Local Docker registry integration** for storing and deploying the load-generator image.
* **Kubernetes service discovery** for communication between workloads.
* **Prometheus-based metrics collection** through the MicroK8s observability stack.
* **Grafana dashboards** for monitoring container CPU and memory behaviour.
* **Kubernetes Dashboard** for cluster and workload inspection.
* **NodePort services** for exposing selected applications outside the cluster.

---

## Technology Stack

| Area                    | Technology                                 |
| ----------------------- | ------------------------------------------ |
| Container Orchestration | Kubernetes, MicroK8s                       |
| Containerization        | Docker                                     |
| Load Generation         | Python, Requests                           |
| Benchmark Application   | Java, Tomcat                               |
| Monitoring              | Prometheus                                 |
| Visualization           | Grafana                                    |
| Kubernetes Management   | kubectl, Kubernetes Dashboard              |
| Networking              | Kubernetes Services, NodePort, Cluster DNS |
| Configuration           | YAML                                       |
| Platform                | Linux                                      |

---

## Benchmarking Workflow

The platform follows a simple workload-to-observability pipeline:

```text
Configure Workload
       │
       ▼
Python Load Generator
       │
       │ HTTP requests
       ▼
Kubernetes Service
       │
       ▼
Java Benchmark Application
       │
       │ CPU + Memory consumption
       ▼
Prometheus Metrics Collection
       │
       ▼
Grafana Dashboard
       │
       ▼
Performance Analysis
```

The Java application performs computationally expensive prime-number checks, creating measurable CPU and memory load.

The Python load generator continuously sends HTTP requests to the application. The request interval and target service can be configured through environment variables in the Kubernetes deployment.

During execution, the generator records:

* total requests;
* successful requests;
* failed requests;
* individual response times; and
* average response time.

Prometheus collects container and cluster metrics while Grafana provides dashboards for analysing resource utilization as workload increases.

---

## Repository Structure

```text
IoT-cloud-benchmarking-k8s/
│
├── docs/
│   ├── cluster-node-memory.png
│   ├── cluster-pod-cpu.png
│   ├── cluster-pod-cpu1.png
│   ├── dashboard-interface-2.png
│   ├── dashboard-interface-4.png
│   ├── dashboard-access.png
│   ├── docker-build.png
│   ├── docker-push.png
│   ├── get-services-output.png
│   ├── grafana-cpu-usage.jpeg
│   ├── grafana-dashboard-ui.png
│   ├── grafana-memory-usage.jpeg
│   ├── grafana-service-check.png
│   ├── kubectl-apply-yamls.png
│   ├── load-generator-logs.png
│   └── microk8s-enable.png
│
├── k8s-yaml/
│   ├── admin-user.yaml
│   ├── cluster-role-binding.yaml
│   ├── javabenchmarkapp-deployment.yaml
│   ├── javabenchmarkapp-service.yaml
│   └── load-generator-deployment.yaml
│
├── load-generator/
│   ├── Dockerfile
│   └── load_generator.py
│
├── .gitignore
└── README.md
```

---

## Components

### 1. Java Benchmark Application

The benchmark workload is deployed as a Kubernetes `Deployment`.

The application runs inside a Tomcat container and exposes a PrimeCheck endpoint. Prime-number computation provides a CPU-intensive workload that makes changes in resource utilization observable during benchmarking.

```yaml
containers:
  - name: javabenchmarkapp
    image: nclcloudcomputing/javabenchmarkapp
    ports:
      - containerPort: 8080
```

A Kubernetes Service exposes the application and provides stable service discovery for the load-generator workload.

---

### 2. Python Load Generator

A custom Python load generator produces continuous traffic against the benchmark application.

The generator supports configurable values for:

```text
TARGET
FREQUENCY
```

For example:

```yaml
env:
  - name: TARGET
    value: "http://javabenchmarkapp:8080/primecheck"

  - name: FREQUENCY
    value: "10"
```

For each request, the generator measures response time and records unsuccessful requests as failures.

Requests exceeding the configured 10-second HTTP timeout are treated as failures.

Example benchmark output:

```text
Request 1: Successful | Response Time = 0.42s
Request 2: Successful | Response Time = 0.39s
Request 3: Successful | Response Time = 0.45s
```

When execution stops, aggregate benchmark statistics are reported.

---

### 3. Dockerized Workload Generation

The Python load generator is packaged as a Docker image.

Build the image:

```bash
cd load-generator
docker build -t load-generator .
```

Tag it for the local registry:

```bash
docker tag load-generator localhost:32000/load-generator:latest
```

Push the image:

```bash
docker push localhost:32000/load-generator:latest
```

The resulting container can then be deployed as another Kubernetes workload.

---

### 4. Kubernetes Deployment

Deploy the Java benchmarking application:

```bash
kubectl apply -f k8s-yaml/javabenchmarkapp-deployment.yaml
kubectl apply -f k8s-yaml/javabenchmarkapp-service.yaml
```

Verify the resources:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

Deploy the load generator:

```bash
kubectl apply -f k8s-yaml/load-generator-deployment.yaml
```

Verify that it is running:

```bash
kubectl get pods
```

View the generated workload:

```bash
kubectl logs -f deployment/load-generator
```

---

## Observability with Prometheus and Grafana

MicroK8s provides an observability stack that can be enabled with:

```bash
microk8s enable observability
```

The stack provides monitoring components including **Prometheus and Grafana**.

Prometheus collects Kubernetes and container metrics, while Grafana provides dashboards for analysing the behaviour of the benchmark application.

### Metrics Analysed

The project focuses particularly on:

```text
container_cpu_usage_seconds_total
container_memory_usage_bytes
```

These metrics provide visibility into how the Java workload behaves as traffic is generated.

---

## Monitoring Results

### CPU Utilization

The CPU dashboard shows how processor consumption changes while the Java application processes requests generated by the load generator.

![Grafana CPU Usage](docs/grafana-cpu-usage.jpeg)

---

### Memory Utilization

Container memory consumption is monitored throughout the benchmarking workload.

![Grafana Memory Usage](docs/grafana-memory-usage.jpeg)

---

### Cluster Pod CPU

Cluster-level Kubernetes metrics provide additional visibility into pod CPU behaviour.

![Cluster Pod CPU](docs/cluster-pod-cpu1.png)

---

### Node Memory

Node-level monitoring provides visibility into available memory during application execution.

![Cluster Node Memory](docs/cluster-node-memory.png)

---

## Kubernetes Dashboard

The Kubernetes Dashboard was used to inspect cluster resources and deployed workloads.

![Kubernetes Dashboard](docs/dashboard-access.png)

Applied Kubernetes manifests:

![kubectl Apply](docs/kubectl-apply-yamls.png)

Service configuration:

![Kubernetes Services](docs/get-services-output.png)

---

## Grafana Monitoring Environment

The MicroK8s observability stack was enabled to provide Prometheus metrics collection and Grafana visualization.

![Enable Observability](docs/microk8s-enable.png)

Grafana service configuration:

![Grafana Service](docs/grafana-service-check.png)

Grafana dashboard:

![Grafana Dashboard](docs/grafana-dashboard-ui.png)

---

## Docker Build and Deployment

The load generator is packaged into a Docker image before being deployed into Kubernetes.

### Docker Build

![Docker Build](docs/docker-build.png)

### Local Registry Push

![Docker Push](docs/docker-push.png)

### Kubernetes Load Generator Logs

![Load Generator Logs](docs/load-generator-logs.png)

---

## Running the Project

### Prerequisites

You will need:

* Linux environment
* Docker
* Kubernetes or MicroK8s
* `kubectl`
* access to a container registry
* Prometheus and Grafana, or the MicroK8s observability add-on

### 1. Start MicroK8s

```bash
microk8s start
microk8s status --wait-ready
```

### 2. Enable Required Services

```bash
microk8s enable dns
microk8s enable registry
microk8s enable observability
```

### 3. Deploy the Benchmark Application

```bash
kubectl apply -f k8s-yaml/javabenchmarkapp-deployment.yaml
kubectl apply -f k8s-yaml/javabenchmarkapp-service.yaml
```

### 4. Build the Load Generator

```bash
cd load-generator

docker build -t load-generator .
docker tag load-generator localhost:32000/load-generator:latest
docker push localhost:32000/load-generator:latest

cd ..
```

### 5. Deploy the Load Generator

```bash
kubectl apply -f k8s-yaml/load-generator-deployment.yaml
```

### 6. Verify the Deployment

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

### 7. Monitor Generated Traffic

```bash
kubectl logs -f deployment/load-generator
```

### 8. Analyse Resource Usage

Open Grafana and monitor CPU and memory metrics while the load generator sends requests to the Java application.

---

## What This Project Demonstrates

This project demonstrates practical experience across several areas of cloud and software engineering:

* containerizing applications with Docker;
* deploying and managing workloads using Kubernetes;
* defining infrastructure through Kubernetes YAML manifests;
* implementing HTTP workload generation with Python;
* configuring communication between Kubernetes workloads;
* collecting infrastructure and container metrics with Prometheus;
* building Grafana dashboards for performance analysis;
* analysing CPU and memory behaviour under application load;
* working with Linux-based cloud environments; and
* troubleshooting distributed containerized workloads.

---

## Security Note

The `admin-user.yaml` and `cluster-role-binding.yaml` manifests were created for a controlled educational Kubernetes environment.

The example `ClusterRoleBinding` grants the service account the Kubernetes `cluster-admin` role and therefore provides broad administrative privileges.

**This configuration is intended only for local/demo environments and should not be used as-is in production.**

Production deployments should follow the principle of least privilege and use appropriately scoped Kubernetes RBAC roles.

No Kubernetes access tokens or credentials are stored in this repository.

---

## Future Improvements

Potential extensions to the platform include:

* Kubernetes Horizontal Pod Autoscaling (HPA);
* configurable concurrent load generation;
* percentile latency metrics such as P50, P95 and P99;
* Prometheus instrumentation for application-level metrics;
* automated benchmark execution;
* Kubernetes resource requests and limits;
* Grafana dashboard provisioning;
* CI/CD using GitHub Actions;
* Helm-based deployment; and
* deployment to managed Kubernetes platforms such as Amazon EKS, Azure AKS or Google Kubernetes Engine.

---

## Author

**Karthikeyan**

Email: **[karthikeyan30cse@gmail.com](mailto:karthikeyan30cse@gmail.com)**

Newcastle University
Cloud Computing / Kubernetes Benchmarking Project
