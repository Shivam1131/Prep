# Java Interview Answers

**Category 24: Docker, Kubernetes & Deployment (30 Questions)**

# Questions

This set has **30 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic questions

**Q1.** What is Docker, and why would you use it to package a Spring Boot application?

**Q2.** What is the difference between a Docker image and a container?

**Q3.** How would you write a Dockerfile to build and run a Spring Boot application?

**Q4.** What is a multi-stage Docker build, and how can it reduce image size?

**Q5.** What is Kubernetes, and how does its role differ from Docker's?

**Q6.** What is a Kubernetes pod, and how does it relate to the containers running an application?

**Q7.** How do Kubernetes Deployment, StatefulSet, and DaemonSet resources differ?

**Q8.** How do liveness and readiness probes differ?

**Q9.** How do rolling, blue-green, and canary deployment strategies differ?

## Intermediate questions

**Q10.** How would you deploy a containerized Spring Boot application on Kubernetes and make it accessible to clients?

**Q11.** An application works locally but behaves differently inside Docker. Which runtime and environment differences would you investigate?

**Q12.** How would you configure health probes for an application that starts slowly or depends on external services?

**Q13.** How would you configure JVM heap limits relative to a container's memory limit while allowing room for non-heap memory?

**Q14.** How would you configure graceful shutdown for a Spring Boot application running in Kubernetes?

**Q15.** How would you achieve a rolling deployment without interrupting active requests or reducing capacity below the required level?

**Q16.** How would you validate a canary release and decide whether to increase traffic or roll it back?

**Q17.** How would you switch traffic between blue and green environments and preserve a safe rollback path?

**Q18.** How would you maintain compatibility between old and new application versions during a deployment, including database changes?

**Q19.** How would you investigate an application that behaves correctly in staging but fails in production?

**Q20.** How would you determine whether an application is safe to scale across multiple pods, including its use of local state and sessions?

## Advanced and scenario-based questions

**Q21.** A pod repeatedly restarts, but application logs contain no useful error. Which Kubernetes events, container states, and previous logs would you inspect?

**Q22.** A Java container is OOMKilled without reporting a Java OutOfMemoryError. How would you investigate the difference between heap usage and total container memory?

**Q23.** One pod fails while other replicas work correctly. How would you compare their images, configuration, resources, and placement?

**Q24.** Pods are marked Ready, but users receive errors or intermittent 504 responses. What does readiness establish, and where would you investigate next?

**Q25.** The Horizontal Pod Autoscaler increases replicas from 5 to 50, but latency gets worse. What shared resource limits or bottlenecks could explain this?

**Q26.** Restarting pods temporarily restores performance. How would you identify the underlying issue instead of relying on repeated restarts?

**Q27.** Users continue seeing old application behavior after a deployment. How would you verify image versions, rollout completion, traffic routing, and cached responses?

**Q28.** A deployment passes health checks but increases latency or error rates. What evidence would trigger rollback, and how would you execute it safely?

**Q29.** A deployment causes a sudden increase in 4xx responses rather than 5xx responses. Which compatibility, routing, and security changes would you investigate?

**Q30.** A pod is terminated while processing long-running requests. How would you coordinate traffic removal, termination grace periods, and application shutdown to minimize interrupted work?

---

# Part 1: Basic Questions

Versions used in this file: **Java 21/25**, **Spring Boot 3.5 / 4.0** (Actuator health groups and probes, graceful shutdown on by default since 3.4), **Docker / OCI images** built with Dockerfiles or Cloud Native Buildpacks, and **Kubernetes 1.33+** (Gateway API, native sidecar containers, the `sleep` preStop action). Running example: an `orders-service` Spring Boot application (REST API, PostgreSQL, Kafka) deployed to a Kubernetes cluster.

## Q1. What is Docker, and why would you use it to package a Spring Boot application?

### Meaning

**Docker** is a tool that packages an application with **everything it needs to run** (the JRE, OS libraries, configuration defaults, the JAR) into an **image**, and runs that image as an isolated process called a **container**. Containers share the host's kernel, so they start in seconds and are much lighter than virtual machines.

```text
Without Docker:  "Install Java 21, set JAVA_OPTS, copy app.jar, hope the server has the
                  right libraries and timezone"  -> works on my machine, fails on the server
With Docker:     docker run orders-service:1.4.2  -> same image everywhere
```

### Why package Spring Boot apps this way

| Benefit | Example |
|---|---|
| **Consistency** | The same image runs on a laptop, in CI, staging and production |
| **Dependency isolation** | Service A on Java 17, service B on Java 25, on the same host |
| **Immutable releases** | `orders-service:1.4.2` (or by digest) is a fixed artefact; rollback = run the previous image |
| **Fast start and density** | Many containers per host; scaling means starting more containers |
| **Orchestration** | Kubernetes, ECS, Cloud Run all run container images |
| **Reproducible local environments** | `docker compose up` starts PostgreSQL, Kafka, Redis for development; Spring Boot's Docker Compose support and Testcontainers use the same images |
| **Security scanning** | Images are scanned for vulnerable packages in CI |

### Example

```bash
./mvnw spring-boot:build-image -Dspring-boot.build-image.imageName=orders-service:1.4.2
docker run -p 8080:8080 -e SPRING_PROFILES_ACTIVE=dev orders-service:1.4.2
```

Spring Boot can build an optimised image without a Dockerfile using **Cloud Native Buildpacks** (layered, non-root, JVM memory calculated automatically); Q3 shows the Dockerfile approach.

## Q2. What is the difference between a Docker image and a container?

| | Image | Container |
|---|---|---|
| **What it is** | A read-only **template**: stacked filesystem layers + metadata (entrypoint, env, exposed ports) | A **running (or stopped) instance** of an image: a process with its own filesystem view, network and resource limits |
| **State** | Immutable; identified by a digest (`sha256:...`) and tags | Has a thin **writable layer** on top of the image; changes are lost when the container is removed |
| **Analogy** | A class | An object of that class |
| **Created by** | `docker build` (or buildpacks/Jib) | `docker run` / Kubernetes starting a pod |
| **Stored in** | Registries (Docker Hub, ECR, Artifact Registry, Harbor) | On the host where it runs |
| **Count** | One image | Many containers from the same image |

### Example

```bash
docker images | grep orders-service           # one image: orders-service:1.4.2
docker run -d --name orders-1 orders-service:1.4.2
docker run -d --name orders-2 orders-service:1.4.2
docker ps                                       # two containers from the same image
```

### Layers

An image is made of **layers** (base OS, JRE, dependencies, application classes). Layers are cached and shared: if only your code changed, only the top layer is rebuilt and pushed. Ordering the Dockerfile so rarely changing things come first (Q3, Q4) makes builds and deployments fast.

### Why it matters in practice

- Never store data in the container's writable layer: use volumes, databases or object storage.
- Deploy by **immutable tag or digest** (`orders-service@sha256:...`), not `latest`, so you know exactly which image runs (Q27).

## Q3. How would you write a Dockerfile to build and run a Spring Boot application?

### A production-ready Dockerfile

```dockerfile
# syntax=docker/dockerfile:1
FROM eclipse-temurin:21-jdk AS build
WORKDIR /workspace
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN --mount=type=cache,target=/root/.m2 ./mvnw -q dependency:go-offline
COPY src/ src/
RUN --mount=type=cache,target=/root/.m2 ./mvnw -q package -DskipTests \
 && java -Djarmode=tools -jar target/*.jar extract --layers --launcher \
         --destination extracted

FROM eclipse-temurin:21-jre
RUN groupadd --system app && useradd --system --gid app app
WORKDIR /app
COPY --from=build /workspace/extracted/dependencies/ ./
COPY --from=build /workspace/extracted/spring-boot-loader/ ./
COPY --from=build /workspace/extracted/snapshot-dependencies/ ./
COPY --from=build /workspace/extracted/application/ ./
USER app
EXPOSE 8080
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError"
ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

### What each decision does

| Decision | Reason |
|---|---|
| Multi-stage build (JDK to build, JRE to run) | Smaller, safer runtime image (Q4) |
| Copy `pom.xml` and download dependencies first | Dependency layer is cached when only code changes |
| Spring Boot **layered extraction** | Dependencies and application code in separate layers: pushes and pulls only changed layers |
| Non-root user | Limits damage if the app is compromised; required by many cluster policies |
| Exec-form `ENTRYPOINT` (JSON array) | Java is PID 1 and receives `SIGTERM` directly for graceful shutdown |
| `MaxRAMPercentage` | Heap sized from the container limit (Q13) |
| `ExitOnOutOfMemoryError` | A broken JVM exits and gets restarted instead of limping |
| No secrets in the image | Config and secrets come from environment/volumes at runtime |

### Build and run

```bash
docker build -t orders-service:1.4.2 .
docker run --rm -p 8080:8080 --memory=1g -e SPRING_PROFILES_ACTIVE=dev orders-service:1.4.2
```

Also add a `.dockerignore` (exclude `target/`, `.git/`, IDE files) so the build context is small and doesn't leak files into the image.

## Q4. What is a multi-stage Docker build, and how can it reduce image size?

### Meaning

A **multi-stage build** uses several `FROM` stages in one Dockerfile. Early stages contain build tools (JDK, Maven, source code); the **final stage** copies only the artefacts it needs. Everything from earlier stages is discarded from the final image.

```text
Stage "build":   JDK + Maven + source + ~/.m2 dependencies  (~800 MB)  -> app layers
Stage "runtime": JRE + app layers only                       (~200-300 MB)
```

### How it reduces size (and risk)

| Removed from the final image | Effect |
|---|---|
| JDK (compiler, tools) | JRE is much smaller |
| Maven/Gradle and the local repository | Hundreds of MB saved |
| Source code, tests, build caches | Smaller image, no source leakage |
| Build-only OS packages (git, curl, compilers) | Fewer vulnerabilities to patch |

### Going further

- **Smaller base images**: `eclipse-temurin:21-jre` (Ubuntu-based), Alpine variants (musl libc: test carefully), or **distroless** Java images (no shell or package manager: very small attack surface, harder to debug).
- **Custom runtime with jlink**: build a JRE containing only the modules the app uses (`jdeps` to find them).
- **GraalVM native image**: compiles to a native executable; tiny image and fast start-up, but longer builds and reflection configuration needs.
- **Layer ordering**: dependencies before application classes so most deployments transfer only a few MB.

### Example result

A single-stage image built from `maven:3-eclipse-temurin-21` was 820 MB; the multi-stage version with a JRE base and layered JAR is about 280 MB, and a typical code-only change pushes a ~5 MB layer.

## Q5. What is Kubernetes, and how does its role differ from Docker's?

### Meaning

**Kubernetes** is a **container orchestrator**: it runs containers across a **cluster** of machines and keeps the system in the **desired state** you declare (for example "3 replicas of orders-service:1.4.2, each with 1 CPU and 1 GiB, reachable as service `orders`").

### Docker vs Kubernetes

| | Docker | Kubernetes |
|---|---|---|
| Main job | Build images and run containers on **one host** | Schedule and manage containers across **many hosts** |
| Scope | Packaging and local runtime | Deployment, scaling, healing, networking, configuration, storage |
| Failure handling | A crashed container stays down unless restarted | Restarts containers, reschedules pods from failed nodes |
| Scaling | Manual (`docker run` more) | Declarative replicas, Horizontal Pod Autoscaler |
| Networking | Host ports, bridge networks | Service discovery (DNS), load-balanced Services, Ingress/Gateway |
| Deployments | Manual | Rolling updates, rollbacks |

They are complementary: you **build** images with Docker (or buildpacks), and **run** them on Kubernetes. Kubernetes doesn't use the Docker daemon itself; it uses a container runtime such as **containerd** or CRI-O, which run the same OCI images.

### What Kubernetes provides

- **Scheduling**: places pods on nodes with enough CPU/memory, respecting affinity rules.
- **Self-healing**: restarts failed containers (liveness probes), replaces pods on failed nodes.
- **Service discovery and load balancing**: a stable name `orders` in front of changing pods.
- **Rollouts and rollbacks**: Deployments update pods gradually.
- **Configuration and secrets**: ConfigMaps and Secrets mounted or injected.
- **Autoscaling**: HPA (pods), cluster autoscaler/Karpenter (nodes).
- **Declarative management**: YAML manifests in Git (GitOps with Argo CD/Flux).

### Example declaration

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: orders-service }
spec:
  replicas: 3
  selector: { matchLabels: { app: orders-service } }
  template:
    metadata: { labels: { app: orders-service } }
    spec:
      containers:
        - name: app
          image: registry.example.com/orders-service:1.4.2
          ports: [ { containerPort: 8080 } ]
```

## Q6. What is a Kubernetes pod, and how does it relate to the containers running an application?

### Meaning

A **pod** is the smallest deployable unit in Kubernetes: a group of **one or more containers** that are scheduled together on the same node and share:

- a **network namespace** (one IP address; containers talk via `localhost`),
- **volumes** mounted into each container,
- a lifecycle (created, scheduled and deleted together).

Most application pods contain **one main container** (the Spring Boot app), sometimes with helpers.

### Container patterns inside a pod

| Pattern | Example |
|---|---|
| Single container | `orders-service` only: the common case |
| **Sidecar** | Envoy proxy (service mesh), log shipper, OpenTelemetry collector: runs alongside the app for its whole life (native sidecars: init containers with `restartPolicy: Always`) |
| **Init container** | Runs to completion **before** the app starts: wait for a dependency, fetch certificates, run a one-time setup |
| Ambassador/adapter | Local proxy to an external system, metrics format adapter |

### Key properties

- Pods are **ephemeral**: when they die, they're replaced by new pods with new IPs and names (unless managed by a StatefulSet). Don't address pods directly; use **Services**.
- Pods are usually created by **controllers** (Deployment, StatefulSet, Job), not by hand.
- Resource **requests and limits** are set per container; the scheduler uses the pod's total requests.
- Scaling means running **more pods**, not more containers in one pod.

### Example

```yaml
spec:
  initContainers:
    - name: wait-for-db
      image: busybox:1.36
      command: ["sh", "-c", "until nc -z orders-db 5432; do sleep 2; done"]
  containers:
    - name: app
      image: registry.example.com/orders-service:1.4.2
      resources:
        requests: { cpu: "500m", memory: "1Gi" }
        limits:   { memory: "1Gi" }
```

(Waiting for the database in an init container is optional; a well-written app retries connections itself.)

## Q7. How do Kubernetes Deployment, StatefulSet, and DaemonSet resources differ?

| | Deployment | StatefulSet | DaemonSet |
|---|---|---|---|
| **For** | Stateless apps | Stateful apps needing stable identity/storage | One pod **per node** |
| **Pod identity** | Random names (`orders-7d9f-xk2p`), interchangeable | Stable ordinal names (`kafka-0`, `kafka-1`) and stable DNS per pod (via a headless Service) | One per node, tied to the node |
| **Storage** | Usually none, or shared volumes | **Per-pod PersistentVolumeClaims** via `volumeClaimTemplates`; volume follows the pod identity | Often host paths (logs, node metrics) |
| **Scaling and updates** | Parallel; rolling updates via ReplicaSets | Ordered by default (0, 1, 2 up; reverse down); rolling update from highest ordinal; partitioned rollouts | Follows nodes: new node → new pod |
| **Examples** | Spring Boot REST services, workers | Databases, Kafka, ZooKeeper, Elasticsearch, Redis clusters | Log collectors (Fluent Bit), node exporters, CNI/CSI agents, security agents |

### Choosing

- `orders-service` (stateless, state in PostgreSQL/Kafka) → **Deployment**.
- A self-hosted PostgreSQL or Kafka cluster → **StatefulSet** (often via an operator such as CloudNativePG or Strimzi that manages the StatefulSet for you).
- Fluent Bit shipping container logs from every node → **DaemonSet**.

Related controllers: **Job** (run to completion, e.g. a database migration), **CronJob** (scheduled jobs, e.g. nightly reports).

## Q8. How do liveness and readiness probes differ?

| | Liveness probe | Readiness probe |
|---|---|---|
| **Question asked** | "Is this container **broken** and needs a restart?" | "Can this pod **receive traffic** right now?" |
| **On failure** | Kubernetes **restarts** the container | Pod is **removed from Service endpoints** (no traffic), but not restarted |
| **Should check** | Only the app's own health (process responsive, not deadlocked) | App is started, warmed up, and critical local resources are usable |
| **Should not check** | External dependencies (a DB outage would restart every pod: makes things worse) | Usually not deep checks of shared dependencies either (all pods would go unready at once) |
| **Typical use** | Recover from deadlocks, unrecoverable states | Start-up warm-up, temporary overload, graceful shutdown |

A third probe, the **startup probe**, protects slow-starting apps: liveness and readiness checks don't begin until it succeeds (Q12).

### Spring Boot support

Actuator exposes `/actuator/health/liveness` and `/actuator/health/readiness` (auto-enabled on Kubernetes; enable elsewhere with `management.endpoint.health.probes.enabled=true`). They reflect the application's `LivenessState` and `ReadinessState`: readiness becomes `ACCEPTING_TRAFFIC` only after start-up completes, and switches to `REFUSING_TRAFFIC` when shutdown begins.

```yaml
livenessProbe:
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  periodSeconds: 10
  failureThreshold: 3
readinessProbe:
  httpGet: { path: /actuator/health/readiness, port: 8080 }
  periodSeconds: 5
  failureThreshold: 3
```

### Example of the difference

If the database is down, readiness may report unready only if the pod truly can't serve anything; liveness must stay **up**, because restarting the JVM doesn't fix the database and would only add restart storms.

## Q9. How do rolling, blue-green, and canary deployment strategies differ?

| | Rolling | Blue-green | Canary |
|---|---|---|---|
| **How** | Replace old pods with new ones gradually | Run a full new environment (green) beside the old (blue); switch all traffic at once | Send a small percentage of traffic to the new version, increase gradually |
| **Versions live together** | Yes, during the rollout | Briefly (or only one receives traffic) | Yes, deliberately, for a while |
| **Extra capacity** | Small (`maxSurge`) | Double during the switch | Small |
| **Rollback** | Roll back = another rolling update (minutes) | Switch traffic back to blue (seconds) | Route 0% to the canary (seconds) |
| **Risk exposure** | Grows with each batch | All users at switch time (but tested beforehand) | Limited to the canary percentage |
| **Complexity** | Built into Kubernetes Deployments | Needs traffic switching (Service selector, load balancer, Argo Rollouts) | Needs weighted routing and metrics analysis (service mesh, Gateway API, Argo Rollouts/Flagger) |

### When to use

- **Rolling**: default for most stateless services with good tests and backward compatibility.
- **Blue-green**: when you need instant rollback, want to test the full new environment before switching, or the versions shouldn't serve traffic simultaneously.
- **Canary**: high-traffic, high-risk services where real-traffic validation matters (Q16): payment or checkout flows.

### Example

`orders-service` uses canary releases: 5% of traffic for 10 minutes, automated analysis of error rate and p99 latency against the stable version, then 25%, 50%, 100%. A batch reporting service uses simple rolling updates. All strategies require that old and new versions can coexist with the same database (Q18).

# Part 2: Intermediate Questions

## Q10. How would you deploy a containerized Spring Boot application on Kubernetes and make it accessible to clients?

### Building blocks

```text
Client --> DNS --> cloud load balancer --> Gateway (Gateway API) or Ingress controller
       --> Service "orders" (ClusterIP, stable virtual IP + DNS)
       --> Pods of Deployment "orders-service" (selected by labels)
Config: ConfigMap (non-secret), Secret (or external secrets), ServiceAccount (identity)
Scaling/availability: HPA, PodDisruptionBudget, topology spread across zones
```

### Manifests

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: orders-service, labels: { app: orders-service } }
spec:
  replicas: 3
  selector: { matchLabels: { app: orders-service } }
  strategy:
    rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }
  template:
    metadata: { labels: { app: orders-service, version: "1.4.2" } }
    spec:
      serviceAccountName: orders-service
      terminationGracePeriodSeconds: 45
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector: { matchLabels: { app: orders-service } }
      containers:
        - name: app
          image: registry.example.com/orders-service:1.4.2
          ports: [ { name: http, containerPort: 8080 } ]
          envFrom:
            - configMapRef: { name: orders-config }
            - secretRef: { name: orders-secrets }
          resources:
            requests: { cpu: "500m", memory: "1Gi" }
            limits: { memory: "1Gi" }
          startupProbe:
            httpGet: { path: /actuator/health/liveness, port: http }
            periodSeconds: 5
            failureThreshold: 30
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: http }
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: http }
---
apiVersion: v1
kind: Service
metadata: { name: orders }
spec:
  selector: { app: orders-service }
  ports: [ { name: http, port: 80, targetPort: http } ]
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: { name: orders }
spec:
  parentRefs: [ { name: public-gateway, namespace: infra } ]
  hostnames: [ "api.example.com" ]
  rules:
    - matches: [ { path: { type: PathPrefix, value: /orders } } ]
      backendRefs: [ { name: orders, port: 80 } ]
```

### Exposure options

| Need | Option |
|---|---|
| Inside the cluster only | `ClusterIP` Service; other services call `http://orders.<namespace>.svc` |
| HTTP(S) from outside | **Gateway API** (`Gateway` + `HTTPRoute`), the newer standard, or an **Ingress** with a controller; TLS via cert-manager |
| TCP/UDP or a dedicated cloud load balancer | `Service` of type `LoadBalancer` |
| Debugging locally | `kubectl port-forward svc/orders 8080:80` |

### Also needed in production

HPA (scale on CPU or custom metrics), PodDisruptionBudget (`minAvailable: 2` so node drains don't take all pods), NetworkPolicies, resource quotas, GitOps (Argo CD/Flux) or Helm/Kustomize for managing manifests per environment.

## Q11. An application works locally but behaves differently inside Docker. Which runtime and environment differences would you investigate?

### Checklist

| Area | What differs | Typical symptom |
|---|---|---|
| **Configuration** | Active profile, environment variables, missing `application-*.yml`, property precedence | Connects to the wrong DB, features disabled |
| **Networking** | `localhost` inside a container is the **container itself**, not the host | "Connection refused" to `localhost:5432`; use the service name (`db:5432` in Compose) or `host.docker.internal` |
| **Binding address** | App listening on `127.0.0.1` only | Port published but unreachable from outside; bind to `0.0.0.0` (Spring Boot does by default) |
| **Memory and CPU** | Container limits; JVM sees the container limit (cgroups) | Smaller heap, OOM kills, fewer GC/ForkJoin threads, slower performance |
| **Java version/vendor** | Different JDK in the image than locally | Different behaviour, TLS defaults, missing features |
| **File system** | Read-only root FS, missing directories, file permissions (non-root user), case sensitivity (Linux vs Windows/macOS) | `AccessDeniedException`, `FileNotFoundException` on `Config.yml` vs `config.yml` |
| **Time zone and locale** | Container default UTC and `POSIX` locale | Dates shifted, number formatting, sorting differences |
| **Character encoding** | `file.encoding` defaults | Garbled non-ASCII characters (Java 18+ defaults to UTF-8, older JVMs don't) |
| **Certificates** | Corporate CA not in the container's trust store | `PKIX path building failed` calling internal HTTPS |
| **DNS** | Container DNS resolver, search domains | Hostname not found; slow DNS |
| **Signals and PID 1** | Shell-form `ENTRYPOINT` means `sh` is PID 1 and doesn't forward `SIGTERM` | No graceful shutdown, killed after the grace period |
| **Native libraries** | Alpine (musl) vs glibc | Crashes or `UnsatisfiedLinkError` with native libs (Netty, compression, fonts for PDFs) |
| **Missing tools/fonts** | Minimal images lack fonts or utilities | PDF/image generation fails |

### How to investigate

```bash
docker run --rm -it --entrypoint sh orders-service:1.4.2      # inspect the image
docker exec orders-1 env | sort                                # effective environment
docker exec orders-1 java -XshowSettings:system -version       # container limits seen
docker inspect orders-1 --format '{{json .HostConfig.Memory}}'
docker logs orders-1
```

Also enable `--debug` or `management.endpoint.env` (secured) to see effective configuration, and compare the JVM flags (`jcmd 1 VM.flags`) between environments.

## Q12. How would you configure health probes for an application that starts slowly or depends on external services?

### Slow start: use a startup probe

Without it, a liveness probe with a short delay can kill a JVM that is still starting (Flyway migrations, cache warm-up, large Spring contexts), creating a **restart loop**.

```yaml
startupProbe:                     # allows up to 5 s x 60 = 300 s to start
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  periodSeconds: 5
  failureThreshold: 60
livenessProbe:                    # only starts after the startup probe succeeds
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
readinessProbe:
  httpGet: { path: /actuator/health/readiness, port: 8080 }
  periodSeconds: 5
  failureThreshold: 2
```

Spring Boot marks readiness `ACCEPTING_TRAFFIC` only after the application context has started and `ApplicationRunner`s have finished, so warm-up code placed there delays traffic correctly.

### External dependencies: be careful

| Approach | Effect |
|---|---|
| DB check in **liveness** | Database outage → all pods restart repeatedly → slower recovery. **Avoid.** |
| DB check in **readiness** for all pods | Database outage → all pods unready → clients get errors from the load balancer instead of a useful degraded response; recovery causes thundering herds. Use only if the pod truly can't do anything useful |
| No external checks in probes; handle failures in code | Requests fail fast with clear errors, circuit breakers, cached fallbacks. **Usually best** |
| Include a dependency only when it is local/exclusive to the pod | E.g. a sidecar the pod needs |

Spring Boot health groups let you control this explicitly:

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
      group:
        readiness:
          include: readinessState, diskSpace     # not "db" or "kafka"
        liveness:
          include: livenessState
```

### Other tips

- Probe timeouts must be longer than GC pauses under load, or busy pods get killed.
- Keep probes cheap (no heavy queries) and on the main port or a separate management port.
- For dependency monitoring, use metrics and alerts, not probes.

## Q13. How would you configure JVM heap limits relative to a container's memory limit while allowing room for non-heap memory?

### The problem

The container memory **limit** applies to the **whole process**: heap **plus** non-heap memory. If the total exceeds the limit, the kernel **OOM-kills** the container (exit code 137), without a Java `OutOfMemoryError` (Q22).

```text
Container limit 1 GiB
 |- Java heap (-Xmx)                         e.g. 700 MiB
 |- Metaspace (class metadata)               60-150 MiB for a Spring Boot app
 |- Code cache (JIT-compiled code)           ~50-240 MiB
 |- Thread stacks (threads x ~1 MiB)         200 platform threads ~ up to 200 MiB reserved
 |- Direct/NIO buffers (Netty, Kafka client) tens to hundreds of MiB
 |- GC internal structures                   ~5-10% of heap (G1)
 |- malloc arenas, native libs, JNI          varies
```

### Configuration

- Modern JVMs (Java 10+, and Java 17/21/25 with cgroup v2 support) are **container-aware**: they read the container limit.
- Default max heap is only **25%** of the limit: too small for most services.
- Set heap as a percentage: `-XX:MaxRAMPercentage=70` to `75` for typical 1–4 GiB containers, leaving 25–30% for non-heap. Smaller containers need a lower percentage (non-heap is partly fixed).
- Or set explicit sizes for predictability: `-Xmx700m -XX:MaxMetaspaceSize=192m -XX:ReservedCodeCacheSize=128m -XX:MaxDirectMemorySize=128m -Xss512k`.
- Set **memory request = limit** for Java services (Guaranteed QoS for memory; no surprise evictions).
- Paketo buildpacks' memory calculator computes these values automatically from the limit and thread count.

### Example

```yaml
resources:
  requests: { cpu: "1", memory: "1536Mi" }
  limits:   { memory: "1536Mi" }
env:
  - name: JAVA_TOOL_OPTIONS
    value: >-
      -XX:MaxRAMPercentage=70 -XX:MaxMetaspaceSize=192m
      -XX:+ExitOnOutOfMemoryError -XX:+HeapDumpOnOutOfMemoryError
      -XX:HeapDumpPath=/dumps
```

### Verify

```bash
kubectl exec deploy/orders-service -- java -XX:+PrintFlagsFinal -version | grep MaxHeapSize
kubectl exec deploy/orders-service -- jcmd 1 VM.native_memory summary   # needs NMT enabled
kubectl top pod -l app=orders-service
```

Watch container working set vs limit over time, not just heap usage.

## Q14. How would you configure graceful shutdown for a Spring Boot application running in Kubernetes?

### What happens when a pod is deleted

```text
1. Pod marked Terminating; removal from Service endpoints starts (asynchronously:
   kube-proxy, ingress controllers and load balancers update over the next seconds)
2. preStop hook runs (if defined)
3. SIGTERM sent to the container's PID 1
4. Grace period (terminationGracePeriodSeconds, default 30 s) counts from step 1
5. SIGKILL if still running when the grace period ends
```

The race: in-flight load balancers may still send requests for a few seconds after `SIGTERM`. If the app stops accepting connections immediately, those requests fail.

### Configuration

**Spring Boot** (graceful shutdown is the default since 3.4):

```yaml
server:
  shutdown: graceful                     # stop accepting, finish in-flight requests
spring:
  lifecycle:
    timeout-per-shutdown-phase: 25s      # max wait for in-flight work
```

**Kubernetes**:

```yaml
spec:
  terminationGracePeriodSeconds: 45      # > preStop + shutdown timeout + margin
  containers:
    - name: app
      lifecycle:
        preStop:
          sleep: { seconds: 10 }         # or exec: ["sh","-c","sleep 10"] on older clusters
```

### Why the preStop sleep

It keeps the app serving normally for ~10 s while endpoint removal propagates, so new requests stop arriving **before** Spring starts refusing connections. Then `SIGTERM` triggers Spring's graceful shutdown: readiness becomes `REFUSING_TRAFFIC`, the web server stops accepting new connections, waits for active requests (up to 25 s), then closes beans (connection pools, Kafka consumers commit offsets, executors finish).

### Timing budget

`terminationGracePeriodSeconds (45) ≥ preStop (10) + timeout-per-shutdown-phase (25) + bean shutdown margin (10)`.

### Also check

- Exec-form `ENTRYPOINT` so Java receives `SIGTERM` (not a shell).
- Kafka/SQS consumers stop polling and commit; scheduled jobs stop; long tasks checkpoint (Q30).
- Load balancer deregistration delay (cloud LBs) aligned with the preStop time.

## Q15. How would you achieve a rolling deployment without interrupting active requests or reducing capacity below the required level?

### Rollout settings

```yaml
spec:
  replicas: 6
  minReadySeconds: 20                 # new pod must stay Ready 20 s before counting
  progressDeadlineSeconds: 600        # mark rollout failed if stuck
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0               # never go below 6 ready pods
      maxSurge: 2                     # create up to 2 extra pods at a time
```

With `maxUnavailable: 0`, Kubernetes only removes an old pod after a new one is **Ready** (and has been for `minReadySeconds`), so serving capacity never drops below the replica count.

### Requirements for zero interruption

| Requirement | How |
|---|---|
| New pods get traffic only when truly ready | Readiness probe reflects start-up and warm-up (Q12) |
| Old pods finish in-flight requests | Graceful shutdown + preStop delay + sufficient grace period (Q14) |
| Cluster has room for surge pods | Spare node capacity or fast node autoscaling; resource quotas allow surge |
| Voluntary disruptions don't stack | PodDisruptionBudget (`maxUnavailable: 1`) during node drains |
| Old and new versions coexist | Backward-compatible APIs, messages and database schema (Q18) |
| Long-lived connections | WebSockets/gRPC streams: clients reconnect; server sends GOAWAY/close on shutdown |
| Warm caches/JIT | Warm-up in start-up (`ApplicationRunner`), or `minReadySeconds`, so new pods don't serve slowly |
| Bad versions don't roll out fully | Monitor rollout; automated rollback on failed progress or bad metrics (`kubectl rollout undo`, Argo Rollouts analysis) |

### Example capacity reasoning

Peak needs 5 pods' worth of capacity; run 6 replicas (N+1). With `maxUnavailable: 0` and `maxSurge: 2`, during the rollout there are 6–8 pods, at least 6 Ready at all times, so the service always exceeds the required capacity even if one pod fails during the deployment.

### Verify

```bash
kubectl rollout status deploy/orders-service --timeout=10m
kubectl get pods -l app=orders-service -L version -w
```

And watch error rate and latency dashboards during the rollout; a load test running through a rollout in staging proves no requests are dropped.

## Q16. How would you validate a canary release and decide whether to increase traffic or roll it back?

### Before starting: define success

Decide the **metrics, thresholds and duration** in advance (not while staring at dashboards):

| Signal | Example criterion (canary vs stable baseline) |
|---|---|
| Error rate (5xx, and unexpected 4xx) | Canary ≤ baseline + 0.5 percentage points |
| Latency | p99 ≤ baseline × 1.2 |
| Saturation | CPU/memory per request similar; no restarts or OOM kills |
| Business metrics | Order success rate, payment authorisation rate not lower |
| Logs | No new exception types (error grouping) |
| Dependencies | No rise in DB errors, downstream timeouts, Kafka consumer lag |

### Running the canary

```text
step 1: 5% traffic   -> analyse 10 min
step 2: 25% traffic  -> analyse 10 min
step 3: 50% traffic  -> analyse 10 min
step 4: 100%         -> keep the old version scaled for quick rollback for a while
any failed analysis  -> route 0% to canary, scale it down, alert the team
```

Tools: **Argo Rollouts** or **Flagger** automate this with analysis templates querying Prometheus/Datadog/CloudWatch; traffic split via a service mesh (Istio/Linkerd), Gateway API weighted `backendRefs`, or ingress annotations.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata: { name: orders-service }
spec:
  strategy:
    canary:
      canaryService: orders-canary
      stableService: orders-stable
      trafficRouting:
        plugins: { argoproj-labs/gatewayAPI: { httpRoute: orders, namespace: shop } }
      steps:
        - setWeight: 5
        - analysis: { templates: [ { templateName: error-rate-and-latency } ] }
        - setWeight: 25
        - pause: { duration: 10m }
        - setWeight: 50
        - pause: { duration: 10m }
```

### Making the comparison valid

- Compare canary to the **stable version at the same time** (not to yesterday): same traffic pattern.
- Enough traffic for statistical meaning: 5% of 10 requests/s for 10 minutes is only 300 requests; low-traffic services need longer steps or synthetic traffic.
- Label metrics by version (`version` pod label → metrics dimension).
- Sticky routing (by user/header) if the feature has multi-request flows, so a user doesn't flip between versions.
- Watch for effects that appear later (memory leaks, batch jobs, caches filling): keep the final step longer.

### Deciding

- All criteria pass → promote to the next step automatically.
- Any hard criterion fails → **automatic rollback** (weight to 0), then investigate.
- Ambiguous (slightly worse, noisy) → pause and get a human decision; don't promote on hope.

## Q17. How would you switch traffic between blue and green environments and preserve a safe rollback path?

### Setup

```text
Blue (live)   : Deployment orders-blue  (v1.4.2), Service orders-blue
Green (new)   : Deployment orders-green (v1.5.0), Service orders-green / preview route
Live traffic  : Service "orders" selector -> color: blue   (or Gateway route weight)
```

### Steps

**Step 1: Deploy green** alongside blue with full production capacity (same replica count and resources), connected to the same database and message brokers (compatible schema, Q18).

**Step 2: Test green privately**: smoke tests, synthetic transactions, and optionally internal users via a preview hostname or header-based routing (`x-env: green`). Warm caches and JIT.

**Step 3: Switch** live traffic to green atomically:

```bash
kubectl patch service orders -p '{"spec":{"selector":{"app":"orders","color":"green"}}}'
```

(Or flip Gateway API / load balancer weights 0/100, or use Argo Rollouts' blue-green strategy with `activeService`/`previewService` and automated pre/post-promotion analysis.)

**Step 4: Monitor closely** (error rate, latency, business KPIs) for a defined period.

**Step 5: Keep blue running** unchanged, fully scaled, for the rollback window (e.g. 1–24 hours). Rollback = switch the selector back to blue: seconds.

**Step 6: Retire blue** after the window; the next release deploys into the idle colour.

### Preserving a safe rollback path

| Risk | Mitigation |
|---|---|
| Database migration incompatible with blue | Expand/contract migrations; blue must work with the new schema (Q18) |
| Data written by green in a new format | Backward-compatible formats; feature flags so new behaviour can be disabled |
| Messages produced by green that blue can't read | Schema evolution with compatibility checks (Avro/Protobuf, schema registry) |
| Long-lived connections stay on blue after the switch | Drain: blue closes idle keep-alive connections; clients reconnect |
| Background jobs running in both colours | Only the active colour runs schedulers/consumers (leader election or a flag), or both are safe to run |
| Blue scaled down too early | Keep it scaled during the rollback window |

### DNS-based switches

Switching via DNS is slow and uneven because of TTL caching; prefer load-balancer or service-level switching.

## Q18. How would you maintain compatibility between old and new application versions during a deployment, including database changes?

### Why it matters

During rolling, canary and blue-green deployments, **old and new versions run at the same time** against the same database, queues and clients. A rollback means the old version runs against whatever the new one changed.

### Database: expand and contract (parallel change)

Example: rename column `customer_name` to `full_name`.

| Release | Database change | Application behaviour |
|---|---|---|
| **1. Expand** | Add `full_name` (nullable) | v2 writes **both** columns, reads `full_name` falling back to `customer_name` |
| **2. Migrate** | Backfill `full_name` in batches | v2 continues dual-writing |
| **3. Switch** | — | v3 reads and writes only `full_name` |
| **4. Contract** | Drop `customer_name` (after no version uses it and rollback window passed) | — |

Rules:

- Migrations are **additive** in the release that deploys them; destructive changes come in a later release.
- New `NOT NULL` columns need defaults; large backfills run in batches (not inside the deployment migration).
- Avoid long locks: create indexes `CONCURRENTLY` (PostgreSQL); check migration lock impact.
- Run migrations (Flyway/Liquibase) **before** the new code rolls out, as a separate Job or pipeline step, and make the old code tolerate the new schema.

### APIs

- Additive changes only (new optional fields, new endpoints); clients ignore unknown fields (`FAIL_ON_UNKNOWN_PROPERTIES=false`, Spring Boot's default).
- Never remove or rename fields or change meaning in place; version the API (`/v2`) for breaking changes, keep v1 until consumers migrate.
- Consumer-driven contract tests (Spring Cloud Contract/Pact) in CI.

### Messages and events

- Schema evolution with compatibility rules (Avro/Protobuf + schema registry with `BACKWARD`/`FULL` compatibility).
- Consumers deployed before producers start emitting new event types or fields.

### Behaviour changes

**Feature flags**: deploy code dark, enable gradually, disable instantly without redeploying; decouples deployment from release.

### Caches and sessions

Serialised objects in Redis or sessions must be readable by both versions (version the cache key prefix, or use tolerant JSON); otherwise new pods fail reading old entries.

## Q19. How would you investigate an application that behaves correctly in staging but fails in production?

### Principle

Something **differs**. List the differences systematically and test hypotheses with evidence.

| Category | What to compare |
|---|---|
| **Artefact** | Same image digest? Same build? (`kubectl get pod -o jsonpath='{..imageID}'`) |
| **Configuration** | ConfigMaps, Secrets, env vars, active profiles, feature flags, Helm values per environment (`helm get values`, diff GitOps manifests) |
| **Data** | Volume (10× more rows → slow queries, timeouts), data shapes (nulls, Unicode, legacy records), edge cases never present in staging |
| **Traffic** | Load, concurrency, request mix, payload sizes, burstiness, specific clients/partners |
| **Infrastructure** | Resource requests/limits, node types (ARM vs x86), replica counts, HPA settings, cluster/K8s versions |
| **Dependencies** | Real third-party endpoints vs sandboxes/mocks, rate limits, latency, certificates, IP allow-lists |
| **Network and security** | NetworkPolicies, service mesh mTLS policies, firewall rules, WAF, egress restrictions, DNS |
| **Permissions** | Service account/IAM roles, database grants, secret access |
| **Time** | Time zones, daylight-saving transitions, certificate expiry, scheduled jobs running only in prod |
| **State** | Long-running pods (memory leaks, cache growth), queue backlogs, stuck locks |

### Process

1. **Characterise the failure** in production: error messages, which requests/users, since when, correlation with deploys or traffic peaks (logs, traces, metrics by version and pod).
2. **Diff the environments** (manifests, config, image digests, flags).
3. **Form hypotheses** and test them cheaply: reproduce with production-like data volume in a performance environment, replay sanitised production traffic, enable debug logging for a subset, use feature flags to disable the suspect path.
4. **Fix** and make staging closer to production where it matters (data volume, config parity via the same Helm chart with fewer overrides, contract tests against real dependency behaviours).

### Example

A report endpoint worked in staging and timed out in production. Same image and config; traces showed a 25 s query. Production had 40 million orders vs 50,000 in staging; the query used `LOWER(email) = ?` without a functional index. Fix: functional index, plus a performance test environment seeded with production-scale anonymised data.

## Q20. How would you determine whether an application is safe to scale across multiple pods, including its use of local state and sessions?

### Questions to ask about the code

| Concern | Risk with multiple pods | Fix |
|---|---|---|
| **HTTP sessions** stored in memory | User's next request goes to another pod → logged out, lost cart | Stateless JWT, or Spring Session with Redis; sticky sessions only as a temporary workaround |
| **In-memory caches** of mutable data | Pods serve different values; updates not seen by others | TTLs, distributed cache (Redis), or invalidation events |
| **Local files** (uploads, generated reports) | Saved on one pod, requested from another; lost on restart | Object storage (S3), shared volume only if unavoidable |
| **Scheduled jobs** (`@Scheduled`) | Run N times, once per pod: duplicate emails, double billing | ShedLock/leader election, Kubernetes CronJob, or a job queue |
| **In-memory locks/`synchronized`** for business rules | Protects only within one pod | Database constraints, optimistic locking, distributed locks with fencing |
| **In-memory counters/rate limits** | Each pod counts separately | Redis-based or gateway rate limiting |
| **In-memory queues/async tasks** | Lost on pod termination | Durable queue (Kafka/SQS/RabbitMQ) |
| **WebSocket connections** | Message for user X must reach the pod holding X's connection | Pub/sub fan-out (Redis/Kafka) or a broker relay (STOMP) |
| **Generated IDs** (local counters) | Collisions between pods | UUIDs, DB sequences, Snowflake-style IDs with pod-unique worker IDs |
| **Message consumers** | Parallel consumption changes ordering | Partition by key (Kafka), FIFO groups (SQS) |
| **Database connections** | Pods × pool size can exceed DB limits | Pool sizing, PgBouncer/RDS Proxy |

### How to verify

1. **Code review** for the patterns above (search for `HttpSession`, `@Scheduled`, `static Map`, `synchronized`, `new File(`).
2. **Test with multiple replicas** in staging: run 3 pods, disable sticky sessions, run end-to-end tests and a load test; kill pods randomly during the test.
3. **Check idempotency**: retries and duplicate deliveries hit different pods.
4. **Watch shared resources** while scaling: DB connections, locks, cache hit ratio.

### Rule of thumb

A pod should be **disposable**: it can be killed at any moment and any other pod can serve the next request. If that's true, horizontal scaling is safe; if not, move the state out first.

# Part 3: Advanced and Scenario-Based Questions

## Q21. A pod repeatedly restarts, but application logs contain no useful error. Which Kubernetes events, container states, and previous logs would you inspect?

### Step 1: Container state and exit code

```bash
kubectl get pod orders-7d9f-xk2p -o wide          # RESTARTS count, node
kubectl describe pod orders-7d9f-xk2p             # Last State, Reason, Exit Code, Events
kubectl get pod orders-7d9f-xk2p \
  -o jsonpath='{.status.containerStatuses[0].lastState}'
```

| Last state / exit code | Meaning | Next step |
|---|---|---|
| `OOMKilled`, exit 137 | Kernel killed the container for exceeding its memory limit | Q22 |
| exit 137 without OOMKilled | SIGKILL: often **liveness probe failure** or grace period exceeded | Check probe events |
| exit 143 | SIGTERM: stopped by Kubernetes (probe failure, eviction, rollout) | Check events |
| exit 1 (or other app code) | Application exited with an error (often during start-up) | Previous logs |
| `Error` with exit 127/126 | Command not found / not executable: wrong entrypoint | Check image and command |
| `CrashLoopBackOff` | Kubernetes waiting between restarts (backoff up to 5 min) | Look at the previous attempt |
| `CreateContainerConfigError` | Missing ConfigMap/Secret key | Events show which |

### Step 2: Events

```bash
kubectl get events --field-selector involvedObject.name=orders-7d9f-xk2p \
  --sort-by=.lastTimestamp
```

Look for: `Liveness probe failed: ... connection refused / timeout`, `Startup probe failed`, `Killing: Container app failed liveness probe, will be restarted`, `Evicted` (node memory/disk pressure), `FailedMount`, `BackOff`, image pull errors.

### Step 3: Previous container's logs

```bash
kubectl logs orders-7d9f-xk2p --previous         # logs of the crashed instance
kubectl logs orders-7d9f-xk2p -c istio-proxy     # sidecar logs, if any
```

The current container's logs show only the new start; `--previous` shows the last lines before the crash. Also check the central log system (logs shipped by Fluent Bit), which keeps output even after the pod is gone.

### Step 4: Common "no error in logs" causes

- **Liveness probe kills a slow-starting JVM** → add a startup probe (Q12).
- **Liveness probe timeouts** under load or GC pauses → longer `timeoutSeconds`, lighter health checks, more CPU.
- **OOMKilled**: the process is killed instantly, so the JVM can't log anything (Q22).
- **CPU throttling** making start-up exceed probe deadlines → raise the CPU request, remove the CPU limit, or extend the startup probe.
- **Wrong command/entrypoint** or missing file → the JVM never starts.
- **Logging misconfigured** (logs to a file instead of stdout, async appender lost on crash).
- **Sidecar or init container** failing, not the app.
- **Node problems**: evictions, node restarts (`kubectl describe node`).

### Step 5: Reproduce

Run the same image with the same config interactively (`kubectl debug` with a copy of the pod and a shell entrypoint, or `kubectl run --rm -it`) to watch start-up directly.

## Q22. A Java container is OOMKilled without reporting a Java OutOfMemoryError. How would you investigate the difference between heap usage and total container memory?

### Why there's no OutOfMemoryError

- A Java `OutOfMemoryError` happens when the **JVM** can't allocate inside its own limits (heap full, metaspace limit, direct memory limit).
- An **OOMKill** happens when the **whole process** (heap + non-heap) exceeds the **container's cgroup limit**; the kernel kills it with SIGKILL. The JVM gets no chance to log.

So: heap may be fine (e.g. 600 MiB used of 700 MiB max), but heap + metaspace + threads + direct buffers + native allocations exceeded 1 GiB.

### Step 1: Confirm

```bash
kubectl describe pod <pod>      # Last State: Terminated, Reason: OOMKilled, Exit Code: 137
```

Check container memory metrics: `container_memory_working_set_bytes` trend against the limit (does it climb steadily = leak, or spike = burst?).

### Step 2: Compare heap settings with the limit

```bash
kubectl exec <pod> -- jcmd 1 VM.flags | tr ' ' '\n' | grep -E 'MaxHeapSize|MaxRAM'
```

Common finding: `-Xmx` set to the same value as the container limit (e.g. `-Xmx1g` with a 1 GiB limit), or `MaxRAMPercentage=90`: no room for non-heap.

### Step 3: Measure non-heap memory with Native Memory Tracking

```bash
# start with -XX:NativeMemoryTracking=summary (small overhead)
kubectl exec <pod> -- jcmd 1 VM.native_memory summary
kubectl exec <pod> -- jcmd 1 VM.native_memory baseline     # later: summary.diff
```

NMT reports: Java Heap, Class (metaspace), Thread (stacks), Code (code cache), GC, Internal, Other (direct buffers), Symbol, and more. Compare the total with the container's RSS (`ps`/`/sys/fs/cgroup/memory.current`).

### Typical culprits

| Area | Cause | Fix |
|---|---|---|
| Heap max too high | `-Xmx` ≈ limit | `MaxRAMPercentage=70–75`, or explicit `-Xmx` leaving headroom |
| Threads | Hundreds of platform threads (Tomcat 200 + executors + Kafka clients), 1 MiB stacks | Fewer threads, `-Xss512k`, virtual threads |
| Direct buffers | Netty (WebClient/gRPC), Kafka, NIO not released or too large | `-XX:MaxDirectMemorySize`, fix leaks (Netty leak detector) |
| Metaspace growth | Class loader leaks, dynamic proxies, Groovy/scripting | `MaxMetaspaceSize`, fix the leak |
| glibc malloc arenas | Many threads → many 64 MiB arenas fragmenting native memory | `MALLOC_ARENA_MAX=2`, or jemalloc |
| Native libraries | Compression, image processing, JNI leaks | Native memory profiling (jemalloc profiling, async-profiler) |
| Other processes | Sidecars count separately, but extra processes in the same container count toward its limit | Check `ps` in the container |
| tmpfs / emptyDir with `medium: Memory` | Files written to memory-backed volumes count toward memory | Use disk-backed volumes |

### Step 4: Fix and protect

Right-size the limit using measured peak usage plus margin; set heap as a percentage; add container memory alerts at 85–90% of limit; keep `-XX:+ExitOnOutOfMemoryError` and heap dumps for genuine heap OOMs.

## Q23. One pod fails while other replicas work correctly. How would you compare their images, configuration, resources, and placement?

### Hypothesis: something about **that pod** is different

```bash
kubectl get pods -l app=orders-service -o wide          # node, IP, restarts, age
kubectl get pods -l app=orders-service \
  -o custom-columns=NAME:.metadata.name,IMAGE:.status.containerStatuses[0].imageID,\
NODE:.spec.nodeName,REV:.metadata.labels.pod-template-hash
```

### Compare

| Aspect | Check | Example cause |
|---|---|---|
| **Image** | `imageID` digest and `pod-template-hash` (ReplicaSet) | Mutable tag (`latest`) resolved to a different image on that node; pod from an old ReplicaSet after a stuck rollout |
| **Configuration** | `kubectl get pod -o yaml` diff between a good and bad pod: env, mounted ConfigMap/Secret versions, annotations, sidecar injection | ConfigMap changed after the other pods started (mounted files update, env vars don't); sidecar injected only in new pods |
| **Resources** | Requests/limits, CPU throttling, memory usage | Pod on a node with noisy neighbours; different limits from a manual edit or VPA |
| **Placement** | Node, zone, node pool/instance type, architecture (arm64 vs amd64), kernel | Node with disk pressure, broken DNS, network issue in one AZ, missing GPU/driver, different CPU type |
| **Network** | Can the pod reach dependencies? NetworkPolicy, DNS, IP allow-lists | Database firewall allows only certain node subnets; new node pool in a new subnet |
| **State** | Pod age, local cache, leader role, assigned Kafka partitions | The pod is the "leader" running scheduled jobs; it owns a hot partition |
| **Volumes** | PVC binding, mounted data | StatefulSet pod with a corrupted volume |

### Tools

```bash
kubectl describe node <node>                       # conditions, pressure, allocations
kubectl top pod <pod> --containers
kubectl exec <bad-pod> -- nslookup orders-db       # DNS from that pod
kubectl exec <bad-pod> -- sh -c 'nc -zv orders-db 5432'
kubectl debug -it <bad-pod> --image=nicolaka/netshoot --target=app
```

Compare metrics and traces **by pod** (labels) to see whether errors are specific to one pod, node or zone.

### Mitigation

Delete the bad pod (it's rescheduled, maybe on another node); cordon and drain a bad node; if the issue follows the node, fix the node; if it follows the pod's state (leader, partition), fix that logic. Always capture evidence (describe output, logs, a heap/thread dump) **before** deleting.

## Q24. Pods are marked Ready, but users receive errors or intermittent 504 responses. What does readiness establish, and where would you investigate next?

### What readiness establishes

Only that the **kubelet** got a successful response from the probe endpoint **from inside the node**, at the probe interval. It does **not** prove that:

- real requests on real paths succeed (business logic, dependencies),
- the path from the user through DNS, CDN, load balancer, ingress/gateway, service mesh and Service to the pod works,
- the pod is fast enough under load,
- all ingress/LB targets are updated (endpoint propagation lag).

### A 504 means a gateway timed out waiting for an upstream

So find **which hop** returned the 504 and **which upstream** was slow.

### Investigate along the path

| Hop | What to check |
|---|---|
| CDN / cloud load balancer | LB logs: target response time, target status, which target IP; idle timeouts (LB timeout shorter than app processing time) |
| Ingress / Gateway controller | Controller logs (upstream timed out, upstream address), proxy timeouts (`proxy-read-timeout`), retries, connection reuse to dead pods |
| Service mesh sidecar | Envoy access logs (`UT` = upstream timeout, `UF` = upstream failure), mesh timeouts and retry policies, mTLS errors |
| Service and endpoints | `kubectl get endpointslices -l kubernetes.io/service-name=orders`: terminated pod IPs still listed? Rolling updates without preStop delay (Q14) |
| Pods | Latency by pod, thread pool saturation (Tomcat busy threads), Hikari pool waits, GC pauses, CPU throttling |
| Dependencies | Traces: slow DB queries, downstream calls without timeouts, locks |

### Common causes

- **Timeout mismatch**: app takes 65 s for a report; ingress times out at 60 s → 504. Fix: async processing for long tasks, align timeouts so each inner hop gives up before the hop in front of it, or raise the gateway timeout deliberately for that route.
- **Keep-alive mismatch**: LB reuses a connection the app (Tomcat `keepAliveTimeout`) already closed → intermittent 502/504. Fix: app idle timeout **longer** than the LB's.
- **Endpoint lag during deployments/scale-in** → requests to terminating pods. Fix: preStop sleep and graceful shutdown.
- **Overload**: readiness stays green while request queues grow. Fix: capacity, autoscaling on latency/RPS, load shedding, a readiness signal for overload if appropriate.
- **Partial dependency failures**: one DB replica slow, one downstream instance bad.
- **Network issues in one zone/node**: errors correlate with specific nodes.

### Improve the signal

Synthetic checks through the full public path, SLO alerts on user-facing 5xx/504 rates, dashboards per hop, and tracing with the same trace ID across ingress and app.

## Q25. The Horizontal Pod Autoscaler increases replicas from 5 to 50, but latency gets worse. What shared resource limits or bottlenecks could explain this?

### Principle

Adding pods only helps when the bottleneck is **inside the pods**. If it's a **shared** resource, ten times more pods create ten times more pressure on it (more connections, more contention), so latency rises.

### Candidates

| Shared resource | How 50 pods make it worse | Evidence |
|---|---|---|
| **Database connections** | 50 × pool 20 = 1,000 connections; DB `max_connections` hit or DB thrashing with context switches | DB connection count, Hikari pending threads, "too many connections" |
| **Database CPU/locks** | More concurrent queries → lock contention, I/O saturation | DB CPU, lock waits, slow query log |
| **Downstream service** | Calls multiply; downstream throttles (429) or slows; retries amplify | Downstream latency/error metrics, retry counts |
| **Cache/Redis** | Hot key on one shard; connection count per Redis node | Redis CPU per shard, latency |
| **Kafka consumers** | More consumers than partitions → idle; constant rebalancing during scale-up stops consumption | Consumer group rebalances, lag |
| **Node resources** | New pods packed onto the same nodes → CPU contention, noisy neighbours; pending pods waiting for nodes | Node CPU, CPU throttling, `Pending` pods |
| **Cold start** | 45 new JVMs starting at once (JIT warm-up, cache misses) take traffic slow | Latency by pod age |
| **Network** | NAT gateway port exhaustion, conntrack table limits, DNS (CoreDNS) overload | DNS latency, conntrack drops, NAT errors |
| **External rate limits** | Third-party API quota shared by all pods | 429 responses |
| **Locks and leader-based work** | Distributed lock contention; a single leader does the real work | Lock wait metrics |
| **Wrong scaling metric** | HPA on CPU, but CPU rose because of **waiting/retries/GC**, not real work | CPU vs throughput correlation |

### Fixes

- **Find the real bottleneck** with traces and saturation metrics before adding capacity.
- **Cap concurrency to shared resources**: smaller pools, a connection pooler (PgBouncer), bulkheads, rate limiting.
- **Set HPA `maxReplicas`** based on the capacity of downstream systems; scale on better metrics (RPS per pod, latency, queue lag).
- **Scaling behaviour**: HPA `behavior` with stabilisation windows and step limits to avoid sudden 10× jumps.
- **Reduce work**: caching, batching, async processing.
- **Scale the shared tier** (read replicas, more partitions, Redis sharding) when it is the true limit.
- **Warm up** new pods before readiness.

### Example

`orders-service` scaled 5 → 50 pods on CPU. Traces showed 80% of time in `HikariPool.getConnection`. PostgreSQL allowed 500 connections; 50 × 20 exceeded it, so pods waited and retried, which burned CPU and triggered more scaling. Fix: PgBouncer in transaction mode, pool size 8, HPA max 20 and scaling on RPS per pod; latency fell back below 200 ms at the same traffic.

## Q26. Restarting pods temporarily restores performance. How would you identify the underlying issue instead of relying on repeated restarts?

### What "restart helps" tells you

Something **accumulates over time inside the process** and a restart resets it. Typical candidates:

| Accumulating problem | Symptom pattern |
|---|---|
| **Memory leak** (heap) | Heap after GC rises steadily; GC becomes frequent and long; latency grows |
| **Native memory leak** | RSS grows while heap is stable; eventually OOMKilled |
| **Thread leak** | Thread count grows (unclosed executors, blocked threads) |
| **Connection leak** | Hikari active connections stay high, pool exhausted (`leakDetectionThreshold` warnings) |
| **Unbounded caches/collections** | `static Map`, caches without size/TTL |
| **File descriptor leak** | "Too many open files" eventually |
| **Lock contention build-up / stuck threads** | Threads waiting on the same monitor |
| **Fragmentation, metaspace growth** | Class loader leaks, dynamic class generation |
| **Stale state** | DNS cached forever, broken connections kept in pools, circuit breaker stuck open |

### Collect evidence before the next restart

1. **Metrics over time** (per pod, since start): heap used after GC, GC pause time, RSS/working set, thread count, open files, connection pool usage, request latency. Plot against **pod age**: the trend that grows with age is the suspect.
2. **Thread dump** of a slow pod: `jcmd 1 Thread.print` (or `jstack`); look for many threads blocked on the same lock or waiting on pool connections.
3. **Heap dump** of a degraded pod (`jcmd 1 GC.heap_dump /dumps/orders.hprof`), copy it out (`kubectl cp`), analyse with Eclipse MAT: dominator tree, leak suspects, biggest collections.
4. **Java Flight Recorder**: `jcmd 1 JFR.start duration=5m filename=/dumps/rec.jfr`, low overhead, shows allocation hot spots, lock contention, GC, I/O.
5. **Native memory**: NMT `summary.diff` against a baseline taken after start (Q22).
6. **Compare** a young pod and an old pod under the same load.

### Then fix the cause

Close resources (try-with-resources), bound caches (Caffeine with `maximumSize`/TTL), fix listener/ThreadLocal leaks, configure connection validation and `max-lifetime`, set JVM DNS cache TTL, fix lock design.

### Meanwhile

If restarts are needed as a stopgap, make them **safe and visible**: rolling restarts (`kubectl rollout restart`) during low traffic, alerts on the leading indicator (heap after GC > 80%), and a ticket with a deadline. Don't hide the problem behind a liveness probe that restarts pods silently.

### Example

Latency of `orders-service` grew from 80 ms to 900 ms over three days; restarts fixed it. Heap-after-GC climbed linearly with pod age. A heap dump showed a `ConcurrentHashMap` in a custom "request deduplication" component holding 12 million entries, never evicted. Replaced with a Caffeine cache (`expireAfterWrite(10, MINUTES)`, `maximumSize(500_000)`); heap became flat.

## Q27. Users continue seeing old application behavior after a deployment. How would you verify image versions, rollout completion, traffic routing, and cached responses?

### Step 1: Did the rollout actually complete?

```bash
kubectl rollout status deploy/orders-service
kubectl get rs -l app=orders-service            # old ReplicaSet should be at 0 replicas
kubectl get pods -l app=orders-service -o wide   # any pods still from the old hash?
kubectl describe deploy orders-service           # conditions: Progressing / Available
```

A rollout can stall (new pods failing readiness, insufficient resources, quota, PDB), leaving old pods serving.

### Step 2: Is the right image running?

```bash
kubectl get pods -l app=orders-service \
  -o custom-columns='NAME:.metadata.name,IMAGE:.status.containerStatuses[0].imageID'
```

- Compare the **digest** with the one built by CI.
- Mutable tags (`latest`, `1.4`) + `imagePullPolicy: IfNotPresent` → nodes may run a cached older image with the same tag. Fix: immutable tags or deploy by digest.
- Did the manifest change at all? (GitOps sync status in Argo CD/Flux; Helm release revision; a pipeline that "succeeded" but didn't apply.)
- Expose the version: `/actuator/info` with build info (`spring-boot-maven-plugin` `build-info` goal, git commit) and a response header like `X-App-Version`.

### Step 3: Is traffic going to the new pods?

- **Service selectors** still match old pods (e.g. a separate old Deployment with the same labels)?
- **Blue-green/canary** routing still pointing to the old version or a small canary weight (Gateway/mesh routes, Argo Rollouts state).
- **Multiple clusters/regions**: deployed to one, users served by another.
- **DNS** pointing at an old load balancer or environment.

### Step 4: Caches

| Cache | Check |
|---|---|
| Browser | Cached JS/CSS bundles without content hashes; `Cache-Control` headers |
| CDN | Cached API responses or assets; purge or use versioned URLs |
| Service worker (SPAs) | Old app shell; update strategy |
| Application caches | Redis entries with old computed values; version the key prefix on schema/logic changes |
| HTTP caches/proxies | `ETag`/`Last-Modified` returning 304 for changed content |

### Step 5: Configuration and flags

The new code may be deployed but the behaviour switched off: feature flags not enabled, ConfigMap not updated, or config read only at start-up (pods need a restart).

### Example

After releasing new pricing logic, some users saw old prices. Rollout was complete and digests correct. `X-App-Version` headers showed the new version; the CDN was caching `GET /prices` for 1 hour. Purged the CDN path and reduced the TTL with `stale-while-revalidate`; added cache purges to the deployment pipeline for affected paths.

## Q28. A deployment passes health checks but increases latency or error rates. What evidence would trigger rollback, and how would you execute it safely?

### Health checks are not enough

Probes confirm the process is up; they don't measure user experience. Rollback decisions use **SLO-level signals compared with the previous version**.

### Evidence that should trigger rollback

| Signal | Example threshold |
|---|---|
| Error rate (5xx and unexpected 4xx) | > 2× baseline, or above the SLO burn-rate alert threshold |
| Latency | p99 > baseline × 1.3 for 5 minutes |
| Business KPIs | Checkout success rate down > 1%; payment failures up |
| Saturation | CPU, memory, GC time, DB connections clearly higher per request |
| New errors | New exception groups in error tracking after the deploy |
| Dependency impact | Downstream errors, DB load, Kafka consumer lag rising |

Decide these thresholds **before** deploying; automate the comparison (Argo Rollouts analysis, Flagger, Spinnaker Kayenta-style canary analysis, or pipeline checks against Prometheus/Datadog).

### Rule: mitigate first, investigate second

If the new version is plausibly the cause and rollback is safe, **roll back immediately**; root-cause analysis happens afterwards with the evidence captured.

### Executing rollback safely

**Option 1: Deployment rollback**

```bash
kubectl rollout history deploy/orders-service
kubectl rollout undo deploy/orders-service              # or --to-revision=41
kubectl rollout status deploy/orders-service
```

With GitOps, **revert the commit** in Git (otherwise Argo CD/Flux re-applies the bad version).

**Option 2: Traffic switch** (blue-green/canary): route 100% back to the stable version: fastest.

**Option 3: Feature flag**: disable the new behaviour without redeploying, if the change was flagged.

### Safety checks for rollback

- **Database compatibility**: the old version must work with the current schema (expand/contract, Q18). If a migration was destructive, rollback may be unsafe → roll **forward** with a fix instead.
- **Data written by the new version**: can the old version read it? (New enum values, new JSON fields, new message types.)
- **Messages in flight**: events produced by the new version in queues; old consumers must tolerate them.
- **Caches**: entries written in a new format; version cache keys.
- **Communicate**: incident channel, status page if users are affected.

### After rollback

Confirm metrics recovered, capture logs/traces/dumps from the bad version (keep a canary pod or reproduce in staging), write a post-incident review, and add a test or analysis check that would have caught it.

## Q29. A deployment causes a sudden increase in 4xx responses rather than 5xx responses. Which compatibility, routing, and security changes would you investigate?

### Why 4xx is different

4xx means the server (or something in front of it) **rejected the request as invalid or unauthorised**. After a deployment, it usually means a **contract, routing or security** change: clients are sending what they always sent, but the new version or new configuration no longer accepts it.

### Break it down by status code and caller

| Code | Likely causes after a deployment |
|---|---|
| **400 Bad Request** | Stricter validation (new `@NotNull`, size limits), changed JSON field names or types, `FAIL_ON_UNKNOWN_PROPERTIES` enabled, date/enum format changes, request size limits lowered |
| **401 Unauthorized** | Token validation changes: new issuer/audience config, JWKS URL, clock skew, missing auth on a newly secured path, mTLS now required |
| **403 Forbidden** | New authorisation rules, roles/scopes renamed, CSRF protection enabled for APIs, CORS rejections (preflight failing), WAF rules |
| **404 Not Found** | Path changes (`/api/v1/orders` → `/orders`), context path or servlet path change, ingress/gateway route rewrites, trailing-slash matching changes (Spring Framework 6 no longer matches trailing slashes by default), removed endpoints |
| **405 Method Not Allowed** | Handler mapping changed, HTTP method changed |
| **406/415** | Content negotiation: `Accept`/`Content-Type` handling changed, missing message converter |
| **409/412/422** | New business rules or optimistic locking (ETags) now enforced |
| **429** | New or tighter rate limits at gateway or app |

### Investigation steps

1. **Slice the 4xx** by status, endpoint, client (user agent, API key, partner), and version (canary vs stable). Is it one client app version? One endpoint?
2. **Diff the release**: API changes (OpenAPI diff), security config, gateway/ingress manifests, WAF and rate-limit changes, dependency upgrades (Spring Boot/Spring Security/Jackson upgrades change defaults).
3. **Read the error bodies** (Problem Details `application/problem+json`) and access logs: which validation failed, which auth rule.
4. **Check routing**: does the ingress/gateway route to the right service and path? Rewrite rules? Host headers?
5. **Check security**: token issuer/audience, JWKS reachability, clock skew, CORS allowed origins, CSRF.
6. **Reproduce** with a recorded request from an affected client.

### Prevention

Consumer-driven contract tests, OpenAPI breaking-change checks in CI (e.g. `oasdiff`), canary analysis that includes 4xx rates by client, backward-compatible validation (accept old formats during a deprecation period), and upgrade notes review for framework version bumps.

### Example

After upgrading Spring Boot, mobile clients got 404s on `POST /orders/`. Spring Framework 6 no longer treats `/orders/` the same as `/orders` (trailing-slash matching was removed). Fixed with an explicit additional mapping (or a redirect filter) and coordinated a client fix.

## Q30. A pod is terminated while processing long-running requests. How would you coordinate traffic removal, termination grace periods, and application shutdown to minimize interrupted work?

### The timeline to design for

```text
t=0     Pod deletion starts (rollout, scale-in, node drain). Endpoint removal begins.
t=0     preStop hook runs: sleep 10 s (traffic stops arriving during this time)
t=10    SIGTERM -> Spring Boot graceful shutdown:
          readiness = REFUSING_TRAFFIC, web server stops accepting new requests,
          in-flight requests continue up to timeout-per-shutdown-phase
          consumers stop polling, executors finish or checkpoint
t=10+X  JVM exits when work is done
t=G     SIGKILL if still running (G = terminationGracePeriodSeconds)
```

### Configuration

```yaml
# Pod spec
terminationGracePeriodSeconds: 330   # longest expected request (300 s) + preStop + margin
containers:
  - name: app
    lifecycle:
      preStop:
        sleep: { seconds: 10 }
```

```yaml
# application.yml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 300s
```

Also align: the cloud load balancer's deregistration delay, the ingress/mesh drain time, and client/gateway timeouts.

### Better: don't keep long work in requests

| Approach | Effect |
|---|---|
| **Make long work asynchronous** | `POST /reports` → `202 Accepted` + job ID; a worker processes it from a durable queue; the client polls or gets a callback. A terminated worker's job is redelivered to another worker |
| **Checkpointing** | Long batch steps save progress (Spring Batch restartable jobs, chunk commits) so a restart resumes rather than restarting from zero |
| **Idempotency** | Re-running interrupted work doesn't duplicate effects |
| **Stop taking new work early** | Consumers stop polling at shutdown; in-progress messages finish or are released (visibility timeout / no ack) |
| **Streaming connections** | WebSockets/SSE/gRPC streams: send a close/GOAWAY, clients reconnect to other pods |

### Reduce how often pods are terminated

- **PodDisruptionBudget** limits voluntary disruptions (drains, upgrades) to one pod at a time.
- Avoid aggressive scale-in: HPA `behavior.scaleDown` stabilisation window (e.g. 10 minutes).
- For Spot/preemptible nodes, handle the termination notice (often only ~2 minutes) by draining quickly: long jobs belong on on-demand nodes or must checkpoint.
- Cluster autoscaler can respect `safe-to-evict: "false"` annotations for pods running critical jobs (use sparingly).

### Verify

Run a test that starts long requests, triggers `kubectl rollout restart`, and checks that all requests complete (or are retried idempotently) and that pods exit before the grace period ends. Monitor "requests interrupted by shutdown" (connection reset counts at the LB) during real deployments.

### Rule of thumb

Graceful shutdown handles seconds to a few minutes. Work that takes longer should be **resumable** and **queue-based**, so a terminated pod loses nothing.
