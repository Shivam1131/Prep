# Java Interview Answers

**Category 23: Cloud Platforms (40 Questions)**

# Questions

This set has **40 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic questions

**Q1.** Which AWS services are commonly used in Java backend applications, and what purpose does each serve?

**Q2.** How do EC2, ECS, EKS, and Lambda differ, and when would you choose each?

**Q3.** What is Elastic Beanstalk, and when would you use it to deploy a Spring Boot application?

**Q4.** What is Amazon S3, and what application use cases does it support?

**Q5.** How do S3, EBS, and EFS differ?

**Q6.** What are S3 storage classes, and how would you choose one for a workload?

**Q7.** What is an S3 presigned URL, and when would you use it?

**Q8.** How would you choose between Amazon RDS, Aurora, and DynamoDB?

**Q9.** How do IAM users and IAM roles differ?

**Q10.** What are security groups, and how do they differ from network ACLs?

**Q11.** What is an Auto Scaling Group, and how does it support application scaling?

**Q12.** How do Application Load Balancers and Network Load Balancers differ?

**Q13.** How do Amazon SQS and SNS differ?

**Q14.** How do SQS Standard and FIFO queues differ?

**Q15.** What is Amazon CloudWatch, and what can you monitor with it?

## Intermediate questions

**Q16.** How would you deploy a Spring Boot application on AWS and configure its runtime dependencies?

**Q17.** How would a Spring Boot application securely connect to a database hosted on AWS?

**Q18.** An EC2 instance needs access to S3. How would you grant access without storing long-lived credentials on the instance?

**Q19.** How would you store application secrets securely and make them available to running services?

**Q20.** How would you manage application user identities and passwords securely in an AWS-hosted application?

**Q21.** How would you use AWS services to secure access to your application’s APIs?

**Q22.** How would you implement large-file uploads to S3, including recovery from interrupted uploads?

**Q23.** How would you use presigned URLs to support direct uploads while controlling access and expiration?

**Q24.** How would you evaluate S3 durability and availability requirements when choosing a storage configuration?

**Q25.** How does DynamoDB partition data, and how would you choose an effective partition key?

**Q26.** What are DynamoDB Global Secondary Indexes, and when would you introduce one?

**Q27.** When would you choose Amazon MQ instead of SQS?

**Q28.** What is Amazon EventBridge, and how would you use it to route application events?

**Q29.** How would you design asynchronous event processing using AWS services?

**Q30.** How would you configure logs, metrics, dashboards, and alarms for a Spring Boot application using CloudWatch?

## Advanced and scenario-based questions

**Q31.** How would you design an AWS-hosted application to meet a 99.9% availability target?

**Q32.** How would you define and implement a disaster recovery strategy, including recovery time and acceptable data loss?

**Q33.** A Spring Boot application on AWS suddenly becomes slow or starts failing. How would you investigate compute resources, database performance, networking, and dependencies?

**Q34.** Traffic increases sharply, but adding application instances does not improve performance. How would you identify scaling limits and adjust the architecture?

**Q35.** A DynamoDB workload develops hot partitions and throttling. How would you investigate and improve its key design and access patterns?

**Q36.** How would you reduce AWS infrastructure costs while preserving required performance and availability?

**Q37.** How would you migrate an on-premises Java application to AWS, including data migration, cutover, and rollback?

**Q38.** How would you deploy and scale a Java microservice on GCP?

**Q39.** How would you troubleshoot a production service running on GCP?

**Q40.** How would you design reliable cloud infrastructure for a banking application, covering availability, access control, auditability, and disaster recovery?

---

# Part 1: Basic Questions

Versions used in this file: **Java 21/25**, **Spring Boot 3.5 / 4.0**, **AWS SDK for Java 2.x**, **Spring Cloud AWS 3.x** (Spring Boot starters for S3, SQS, SNS, Secrets Manager and Parameter Store) and, for Google Cloud, **Spring Framework on Google Cloud** (formerly Spring Cloud GCP). AWS service behaviour is described as of late 2026. Running example: an online banking and payments platform built from Spring Boot microservices (accounts, payments, statements, notifications).

## Q1. Which AWS services are commonly used in Java backend applications, and what purpose does each serve?

### Meaning

A Java backend on AWS uses a small set of building blocks: something to **run** the code, somewhere to **store** data, ways to **connect** services, **secure** access and **observe** what happens.

### The common services

| Area | Service | Purpose in a Java backend |
|---|---|---|
| **Compute** | EC2 | Virtual machines: full control over OS and JVM |
| | ECS (with Fargate or EC2) | Run Docker containers of Spring Boot apps without managing Kubernetes |
| | EKS | Managed Kubernetes for container platforms |
| | Lambda | Functions that run on events; pay per invocation (SnapStart reduces Java cold starts) |
| | Elastic Beanstalk | Platform that deploys a JAR/WAR with load balancer and scaling configured for you |
| **Networking** | VPC, subnets, route tables, NAT gateway | Private network for services and databases |
| | ALB / NLB | Load balancing HTTP (ALB) or TCP/UDP (NLB) traffic |
| | Route 53 | DNS, health-checked routing, failover |
| | API Gateway | Managed API front door: auth, throttling, usage plans |
| | CloudFront | CDN for static content and API acceleration |
| **Databases** | RDS (PostgreSQL, MySQL, Oracle, SQL Server) | Managed relational databases for JPA/JDBC apps |
| | Aurora | AWS's high-performance MySQL/PostgreSQL-compatible database |
| | DynamoDB | Serverless key-value/document database for very high scale |
| | ElastiCache / MemoryDB | Managed Redis/Valkey for caching and sessions |
| **Storage** | S3 | Object storage: files, documents, backups, data lake |
| | EBS, EFS | Block disks for EC2; shared file system |
| **Messaging** | SQS, SNS, EventBridge, MSK, Amazon MQ | Queues, pub/sub fan-out, event routing, Kafka, JMS/AMQP brokers |
| **Security** | IAM | Who can do what on which AWS resource |
| | Secrets Manager, Parameter Store | Secrets and configuration |
| | KMS | Encryption keys |
| | Cognito | User sign-up/sign-in, OAuth/OIDC tokens |
| | WAF, Shield | Web firewall and DDoS protection |
| **Observability** | CloudWatch (metrics, logs, alarms), X-Ray / Application Signals | Monitoring, logging, tracing |
| | CloudTrail | Audit log of every AWS API call |
| **Delivery** | ECR, CodePipeline/CodeBuild, CloudFormation/CDK | Image registry, CI/CD, infrastructure as code |

### Example: the banking platform

```text
Route 53 -> CloudFront + WAF -> ALB -> ECS Fargate services (Spring Boot)
   accounts/payments -> Aurora PostgreSQL (Multi-AZ)      statements -> S3
   sessions/cache    -> ElastiCache (Valkey)              events -> SQS/SNS/EventBridge
   secrets -> Secrets Manager, keys -> KMS, logs/metrics -> CloudWatch, audit -> CloudTrail
```

From Java, these services are reached with the **AWS SDK for Java 2.x** (or Spring Cloud AWS on top of it), using credentials that come from an IAM role, never from keys in code.

## Q2. How do EC2, ECS, EKS, and Lambda differ, and when would you choose each?

### Meaning

They are four levels of "how much of the platform do you manage".

| | EC2 | ECS | EKS | Lambda |
|---|---|---|---|---|
| **What you run** | A VM | Containers (AWS's orchestrator) | Containers (Kubernetes) | Functions |
| **You manage** | OS, JVM, patching, scaling setup | Task definitions, services; with **Fargate** no servers | Kubernetes objects; nodes (or Fargate/Auto Mode) | Only code and configuration |
| **Scaling** | Auto Scaling Groups | Service auto scaling | HPA, Karpenter/Cluster Autoscaler | Automatic per request |
| **Billing** | Per instance-second | Per task resources (Fargate) or instances | Cluster fee + nodes | Per request + GB-seconds |
| **Limits** | None special | None special | Kubernetes complexity | Max 15 min per invocation, 10 GB memory, cold starts |
| **Portability** | High | AWS-specific | Kubernetes is portable | AWS-specific |

### When to choose

- **EC2**: legacy apps needing OS-level control, special software (licensed products), or stable heavy workloads where reserved/savings plans make it cheap.
- **ECS on Fargate**: most teams running Spring Boot containers on AWS who don't want to operate Kubernetes; simple, integrated with ALB, IAM task roles, CloudWatch.
- **EKS**: organisations standardised on Kubernetes (multi-cloud, existing Helm charts, service mesh, operators), large platforms with many teams.
- **Lambda**: event-driven and spiky work (S3 upload processing, SQS consumers, scheduled jobs, light APIs). For Java, use **SnapStart** (restores a snapshot of an initialised JVM) or a native image to reduce cold starts; long-running or constantly busy services are cheaper on containers.

### Example

In the banking platform: core APIs on **ECS Fargate** (always-on, predictable), statement PDF generation triggered by S3 events on **Lambda**, a legacy batch product that needs a specific OS on **EC2**. A company with a Kubernetes platform team would run the same services on **EKS**.

## Q3. What is Elastic Beanstalk, and when would you use it to deploy a Spring Boot application?

### Meaning

**Elastic Beanstalk** is a platform service: you upload a JAR (or Docker image), and it creates and manages the EC2 instances, Auto Scaling Group, load balancer, health monitoring, logs and rolling deployments for you. You still have access to the underlying resources.

### Deploying a Spring Boot app

```bash
./mvnw clean package                     # target/payments-service.jar
eb init -p "corretto-21" payments-service --region eu-west-1
eb create payments-prod --elb-type application --instance_type t3.medium
eb setenv SPRING_PROFILES_ACTIVE=prod SERVER_PORT=5000
eb deploy                                # new version, rolling deployment
```

- The Java SE platform runs `java -jar` behind an nginx reverse proxy (default port 5000, so set `SERVER_PORT=5000` or configure the proxy).
- Configuration through environment properties; customisation through `.ebextensions` or `.platform` hooks.
- Deployment policies: all-at-once, rolling, rolling with additional batch, immutable, traffic splitting (canary).

### When to use it

| Good fit | Poor fit |
|---|---|
| Small teams, a few services, wanting a fast path to production | Many microservices with shared platform needs |
| Prototypes and internal tools | Container-native platforms (ECS/EKS already in place) |
| Teams without container/Kubernetes skills | Fine-grained networking, service mesh, complex deployments |

Today most new Spring Boot services go to ECS/EKS or App Runner-like container platforms; Beanstalk remains useful for simple deployments and existing estates.

## Q4. What is Amazon S3, and what application use cases does it support?

### Meaning

**Amazon S3** (Simple Storage Service) is **object storage**: you store objects (files of any type) in **buckets**, each identified by a **key** (like `statements/2026/12/ACC-77.pdf`). It is accessed over HTTPS APIs, scales without limits on total storage, and is designed for **99.999999999% (eleven nines) durability**. It provides strong read-after-write consistency for all operations.

### Key features

- Versioning, lifecycle rules (move or expire objects), replication (cross-region/same-region), Object Lock (WORM retention).
- Encryption at rest (SSE-S3 by default, SSE-KMS), bucket policies, Block Public Access (on by default).
- Event notifications (to Lambda, SQS, SNS, EventBridge) when objects are created or deleted.
- Presigned URLs for temporary direct access (Q7).

### Use cases in a Java backend

| Use case | Example |
|---|---|
| User uploads and documents | KYC documents, profile pictures, invoices |
| Generated files | Monthly account statements (PDF), exports, reports |
| Static website and assets | Front-end bundles served via CloudFront |
| Backups and archives | Database exports, audit archives with Object Lock |
| Data lake | Events and transactions in Parquet, queried by Athena/Spark |
| Integration | Partners drop files; S3 events trigger processing |
| Large payloads for messaging | Claim-check pattern: store payload in S3, send key in SQS |

### Java example

```java
@Service
class StatementStore {
    private final S3Client s3;
    StatementStore(S3Client s3) { this.s3 = s3; }

    void save(String accountId, YearMonth month, byte[] pdf) {
        s3.putObject(b -> b.bucket("bank-statements")
                           .key("statements/%s/%s.pdf".formatted(month, accountId))
                           .contentType("application/pdf")
                           .serverSideEncryption(ServerSideEncryption.AWS_KMS),
                     RequestBody.fromBytes(pdf));
    }
}
```

S3 is not a file system (no appends, no partial in-place updates, no locking) and not a database (no queries across objects other than via tools like Athena).

## Q5. How do S3, EBS, and EFS differ?

| | S3 | EBS | EFS |
|---|---|---|---|
| **Type** | Object storage | Block storage (a virtual disk) | Network file system (NFS) |
| **Accessed by** | HTTPS API from anywhere (with permission) | One EC2 instance at a time (Multi-Attach only for special cases) in one AZ | Many EC2 instances, containers, Lambdas across AZs |
| **Interface** | `PutObject` / `GetObject` | Mounted as a disk with a file system | Mounted as a shared directory |
| **Scope** | Regional | Single AZ (snapshots to S3 for backup) | Regional (or One Zone class) |
| **Scaling** | Unlimited | Provisioned size (resizable) | Grows/shrinks automatically |
| **Performance** | High throughput, higher latency per request (ms) | Lowest latency, high IOPS (gp3, io2) | Shared, moderate latency |
| **Cost** | Lowest per GB | Pay for provisioned size | Highest per GB (with cheaper IA tiers) |
| **Typical use** | Documents, backups, data lake, static assets | OS disk, database on EC2, Kafka broker logs | Shared files for legacy apps, CMS content, ML datasets |

### Example choices

- Statement PDFs and uploaded documents → **S3**.
- A self-managed PostgreSQL on EC2 → **EBS** gp3/io2 volume.
- A legacy Java app that writes shared files to `/shared/reports` from several servers → **EFS** (better long-term: change it to S3).

A Spring Boot service in containers should normally treat local disk as temporary and store durable files in S3.

## Q6. What are S3 storage classes, and how would you choose one for a workload?

### Meaning

Storage classes trade **storage price** against **retrieval cost, retrieval time and availability**. All classes (except One Zone) store data across at least three AZs with eleven-nines durability.

| Class | Use for | Retrieval | Notes |
|---|---|---|---|
| **S3 Standard** | Frequently accessed data | Milliseconds | Highest storage price, no retrieval fee |
| **S3 Intelligent-Tiering** | Unknown or changing access patterns | Milliseconds (archive tiers optional) | Moves objects between tiers automatically; small monitoring fee |
| **S3 Express One Zone** | Very low-latency, high request-rate data in one AZ | Single-digit ms | Directory buckets; one AZ |
| **S3 Standard-IA** | Infrequently accessed but needed quickly | Milliseconds | Per-GB retrieval fee, 30-day minimum, 128 KB minimum billable size |
| **S3 One Zone-IA** | Re-creatable infrequent data | Milliseconds | One AZ: lost if the AZ is destroyed |
| **S3 Glacier Instant Retrieval** | Archive accessed about once a quarter | Milliseconds | 90-day minimum |
| **S3 Glacier Flexible Retrieval** | Archives, backups | Minutes to hours | 90-day minimum |
| **S3 Glacier Deep Archive** | Long-term compliance archives | Within 12–48 hours | Cheapest; 180-day minimum |

### How to choose

1. How often is the data read, and how fast must it come back?
2. Can it be re-created if lost (One Zone is acceptable)?
3. How long is it kept (minimum durations make short-lived objects expensive in IA/Glacier)?
4. Are objects small (minimum billable size makes many tiny objects expensive in IA)?

### Example: bank statements

```json
{ "Rules": [ { "ID": "statements-lifecycle", "Status": "Enabled",
    "Filter": { "Prefix": "statements/" },
    "Transitions": [ { "Days": 90,  "StorageClass": "STANDARD_IA" },
                     { "Days": 365, "StorageClass": "GLACIER_IR" },
                     { "Days": 1095, "StorageClass": "DEEP_ARCHIVE" } ],
    "Expiration": { "Days": 3650 } } ] }
```

Statements are read often in the first months, occasionally for a year, rarely afterwards, and must be kept 10 years: lifecycle rules move them through cheaper classes automatically.

## Q7. What is an S3 presigned URL, and when would you use it?

### Meaning

A **presigned URL** is a normal S3 URL with a signature and expiry in its query string, generated with the credentials of someone who has permission. Anyone holding the URL can perform **that one operation** (GET or PUT of a specific key) until it expires, without having AWS credentials.

### Why use it

- Clients download or upload files **directly to S3**, so the bytes don't pass through your application servers.
- The bucket stays private; access is temporary and limited to one object and method.

### Java example (download)

```java
@Service
class StatementLinks {
    private final S3Presigner presigner;
    StatementLinks(S3Presigner presigner) { this.presigner = presigner; }

    URL downloadLink(String key) {
        var get = GetObjectRequest.builder().bucket("bank-statements").key(key).build();
        var req = GetObjectPresignRequest.builder()
                .signatureDuration(Duration.ofMinutes(5))
                .getObjectRequest(get).build();
        return presigner.presignGetObject(req).url();
    }
}
```

The API checks that the logged-in customer owns the account, then returns a 5-minute link.

### When to use

- Downloading private documents (statements, invoices) from a web or mobile app.
- Uploading large files directly from the client (Q23).
- Giving a partner temporary access to one export file.

### Cautions

The URL is a bearer credential: keep expiry short, use HTTPS, avoid logging full URLs. The URL can't outlive the credentials that signed it (a URL signed with temporary role credentials expires when those credentials do).

## Q8. How would you choose between Amazon RDS, Aurora, and DynamoDB?

| | RDS | Aurora | DynamoDB |
|---|---|---|---|
| **Model** | Managed relational engines (PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, Db2) | AWS-built MySQL/PostgreSQL-compatible relational database | Key-value / document NoSQL, serverless |
| **Storage and replication** | EBS volumes; Multi-AZ standby (or Multi-AZ cluster with readable standbys) | Distributed storage: 6 copies across 3 AZs; up to 15 low-lag read replicas | Partitioned automatically, replicated across 3 AZs |
| **Failover** | Typically 1–2 minutes (faster with Multi-AZ clusters) | Typically under 30 seconds | Built in, no failover to manage |
| **Scaling** | Vertical, read replicas | Vertical, replicas, Serverless v2 (scales capacity automatically), Global Database | Virtually unlimited throughput with a good key design |
| **Queries** | Full SQL, joins, transactions | Full SQL, joins, transactions | Access by key and indexes; limited transactions (up to 100 items); no joins |
| **Cost** | Lowest for steady small/medium workloads | Higher per instance, efficient at scale | Pay per request or provisioned capacity; cheap at low use, efficient at massive scale if designed well |

### How to choose

- **RDS**: standard relational workloads, specific engine requirements (Oracle, SQL Server), cost-sensitive steady workloads.
- **Aurora**: relational workloads that need higher throughput, fast failover, many read replicas, cross-region replication (Global Database) or variable load (Serverless v2).
- **DynamoDB**: very high request rates with known access patterns (sessions, idempotency keys, device state, carts, event lookups), single-digit-millisecond latency at any scale, serverless operations.

### Example in the banking platform

- Accounts, payments and ledger: **Aurora PostgreSQL** (transactions, constraints, joins, auditing queries).
- Idempotency keys and API session data: **DynamoDB** with TTL.
- A vendor-supported product requiring Oracle: **RDS for Oracle**.

The deciding factor is usually the **access pattern**: if you need ad-hoc queries and relational integrity, choose SQL; if you know every query in advance and need massive scale, DynamoDB fits.

## Q9. How do IAM users and IAM roles differ?

### Meaning

- An **IAM user** is a permanent identity with **long-term credentials** (password for the console, access keys for APIs).
- An **IAM role** is an identity that is **assumed** by someone or something trusted. Assuming it returns **temporary credentials** (from AWS STS) that expire automatically.

| | IAM user | IAM role |
|---|---|---|
| Credentials | Long-term (password, access keys) | Temporary (minutes to hours), rotated automatically |
| Who uses it | One specific person or legacy application | EC2 instances, ECS tasks, Lambda functions, EKS pods, other accounts, federated users |
| Trust | Not applicable | A **trust policy** defines who may assume it |
| Risk | Leaked keys are valid until revoked | Leaked credentials expire quickly |

### Current best practice

- **Humans**: sign in through **IAM Identity Center** (SSO with the corporate identity provider) and assume roles per account; no IAM users for people.
- **Workloads**: use roles: EC2 instance profiles, ECS task roles, Lambda execution roles, EKS Pod Identity / IRSA.
- IAM users with access keys only for rare cases that can't use roles (some third-party tools), with rotation and tight permissions.

### Example: payments service role

```json
{ "Version": "2012-10-17",
  "Statement": [ { "Effect": "Allow",
      "Principal": { "Service": "ecs-tasks.amazonaws.com" },
      "Action": "sts:AssumeRole" } ] }
```

The **trust policy** above lets ECS tasks assume the role; a separate **permissions policy** allows only `sqs:SendMessage` on the payments queue and `secretsmanager:GetSecretValue` on the payments DB secret. The Spring Boot app uses the AWS SDK's default credentials provider chain, which picks up the task role automatically: no keys in configuration.

## Q10. What are security groups, and how do they differ from network ACLs?

### Meaning

Both filter network traffic in a VPC, at different levels.

| | Security group | Network ACL |
|---|---|---|
| **Applies to** | Network interfaces (instances, tasks, RDS, load balancers) | Subnets |
| **State** | **Stateful**: return traffic is allowed automatically | **Stateless**: return traffic needs its own rule (ephemeral ports) |
| **Rules** | Allow rules only | Allow and deny rules |
| **Evaluation** | All rules evaluated together | Rules evaluated in number order; first match wins |
| **Sources** | IPs/CIDRs **or other security groups** | IPs/CIDRs only |
| **Default** | Deny all inbound, allow all outbound | Default NACL allows all |

### Example: three-tier banking app

```text
ALB security group (sg-alb):      inbound 443 from 0.0.0.0/0
App security group (sg-app):      inbound 8080 from sg-alb only
Database security group (sg-db):  inbound 5432 from sg-app only
```

Referencing security groups instead of IP ranges means new app tasks are allowed automatically when they get `sg-app`, whatever their IPs.

### When to use NACLs

As a coarse, subnet-level second layer: for example, explicitly **deny** a malicious IP range, or ensure the database subnets never accept traffic from public subnets. Most day-to-day control is done with security groups; NACLs are kept simple to avoid hard-to-debug stateless rule problems.

## Q11. What is an Auto Scaling Group, and how does it support application scaling?

### Meaning

An **Auto Scaling Group (ASG)** manages a fleet of EC2 instances from a **launch template**. It keeps the number of healthy instances between a **minimum** and **maximum**, replaces unhealthy instances, spreads them across AZs, and adds or removes instances according to scaling policies.

### Scaling policies

| Policy | How it works | Example |
|---|---|---|
| **Target tracking** | Keep a metric at a target value | Average CPU at 50%, or ALB requests per target at 1,000 |
| **Step scaling** | Add/remove capacity in steps based on alarm thresholds | CPU > 70% add 2, > 85% add 4 |
| **Scheduled** | Change capacity at known times | Scale to 20 instances at 08:00 on salary day |
| **Predictive** | Forecasts from history and scales ahead | Daily traffic patterns |

### How it supports applications

- With an **ALB target group**, new instances are registered automatically and receive traffic only after passing health checks.
- ASG health checks can use ELB health (application-level `/actuator/health/readiness`) rather than only EC2 status.
- **Instance refresh** rolls out new launch templates (new AMI or JVM version) gradually.
- **Lifecycle hooks** allow warm-up or graceful draining.
- **Warm pools** keep pre-initialised instances to reduce JVM start latency.

### Things to get right for Java

- Make the app **stateless** (sessions in Redis/tokens) so any instance can be removed.
- Set a **warm-up / health check grace period** that covers JVM start-up and cache warming.
- Scale on a metric that reflects load (requests per target, queue depth), not only CPU.
- Remember shared limits: more instances mean more DB connections (Q34).

ECS services and Kubernetes have equivalent mechanisms (service auto scaling, HPA); the ideas are the same.

## Q12. How do Application Load Balancers and Network Load Balancers differ?

| | Application Load Balancer (ALB) | Network Load Balancer (NLB) |
|---|---|---|
| **OSI layer** | Layer 7 (HTTP/HTTPS, HTTP/2, gRPC, WebSocket) | Layer 4 (TCP, UDP, TLS) |
| **Routing** | By host, path, headers, query, method; weighted target groups | By port/protocol only |
| **Performance** | Very high; adds a little latency | Extremely high, millions of requests/s, lowest latency |
| **IP addresses** | Dynamic (use DNS name) | **Static IP per AZ** or Elastic IPs |
| **TLS** | Terminates TLS; integrates with ACM certificates | TLS termination or passthrough to targets |
| **Extra features** | Authentication (OIDC/Cognito), WAF integration, redirects, fixed responses, sticky sessions | Preserve client source IP, PrivateLink endpoint services |
| **Targets** | Instances, IPs, Lambda functions, containers | Instances, IPs, ALBs |

### When to choose

- **ALB**: HTTP APIs and web apps, path-based routing to microservices (`/payments/*` → payments service), gRPC, blue/green with weighted target groups, WAF protection. The default for Spring Boot REST services.
- **NLB**: non-HTTP protocols (TCP, MQTT, custom), very high throughput or ultra-low latency, partners needing **static IPs for allow-listing**, exposing services via **PrivateLink**, end-to-end TLS passthrough (mTLS terminated by the app).

### Example

The banking platform uses an **ALB** behind CloudFront/WAF for customer APIs, and an **NLB** with Elastic IPs for a card-network connection that requires fixed IPs and a TCP protocol.

## Q13. How do Amazon SQS and SNS differ?

### Meaning

- **SQS** (Simple Queue Service) is a **queue**: producers send messages, **one consumer** processes each message, and messages wait in the queue until processed (up to 14 days).
- **SNS** (Simple Notification Service) is **pub/sub**: a message published to a **topic** is **pushed to all subscribers** (SQS queues, Lambda, HTTP endpoints, email/SMS). SNS doesn't store messages for later consumers.

| | SQS | SNS |
|---|---|---|
| Pattern | Point-to-point (work queue) | Publish/subscribe (fan-out) |
| Delivery | Consumers **pull** (long polling) | SNS **pushes** to subscribers |
| Persistence | Messages kept until deleted or retention expires | No storage; retries delivery, then DLQ |
| Consumers per message | One (competing consumers) | Every subscription gets a copy |
| Filtering | No (consumers get everything in the queue) | Subscription **filter policies** on attributes or body |

### The common combination: SNS → SQS fan-out

```text
payments service --publish PaymentCompleted--> SNS topic payment-events
      |--> SQS notifications-queue  --> notification service
      |--> SQS ledger-queue         --> ledger service
      |--> SQS analytics-queue      --> analytics (filter: amount > 10000)
```

Each consumer service gets its **own queue**, so it can process at its own speed, retry, and have its own DLQ.

### Spring Cloud AWS example

```java
@Component
class PaymentEventsListener {
    @SqsListener("notifications-queue")
    void onPayment(PaymentCompleted event) {
        notifications.sendReceipt(event);       // message deleted after success
    }
}
```

## Q14. How do SQS Standard and FIFO queues differ?

| | Standard queue | FIFO queue |
|---|---|---|
| **Ordering** | Best-effort; messages can arrive out of order | Strict order **within a message group** (`MessageGroupId`) |
| **Delivery** | At-least-once; occasional duplicates | Exactly-once processing within the deduplication window (5 minutes), using `MessageDeduplicationId` or content-based deduplication |
| **Throughput** | Nearly unlimited | 300 messages/s per API action (3,000 with batching); high-throughput mode raises this much further |
| **Queue name** | Any | Must end with `.fifo` |
| **Parallelism** | Any number of consumers | Parallel across message groups; one in-flight batch per group |

### When to choose

- **Standard**: most background jobs where order doesn't matter and consumers are idempotent: sending emails, generating statements, image processing.
- **FIFO**: order matters per entity: events for the same account must be processed in sequence (`AccountOpened` before `AccountDebited`). Use the account ID as `MessageGroupId` so different accounts still process in parallel.

### Example

```java
sqs.sendMessage(b -> b.queueUrl(accountEventsFifoUrl)
        .messageGroupId(event.accountId())                 // order per account
        .messageDeduplicationId(event.eventId())           // drop duplicate sends
        .messageBody(json(event)));
```

Even with FIFO, consumers should be **idempotent**: FIFO deduplication covers producer retries within 5 minutes, not every failure scenario (for example, a consumer that processed a message but crashed before deleting it will see it again).

## Q15. What is Amazon CloudWatch, and what can you monitor with it?

### Meaning

**CloudWatch** is AWS's monitoring and observability service. It collects **metrics**, **logs** and **events**, lets you build **dashboards**, set **alarms**, and investigate with queries.

### What it covers

| Feature | What you monitor | Example |
|---|---|---|
| **Metrics** (AWS services) | Built-in metrics from EC2, ALB, RDS, SQS, Lambda, DynamoDB... | ALB `TargetResponseTime`, RDS `CPUUtilization`, SQS `ApproximateAgeOfOldestMessage` |
| **Custom metrics** | Application metrics you publish | Payments per minute, failed logins, JVM heap usage |
| **Logs** | Application and system logs in log groups | Spring Boot JSON logs from ECS tasks |
| **Logs Insights** | Query logs with a query language | Errors per service in the last hour |
| **Alarms** | Threshold, anomaly-detection or composite alarms → SNS, auto scaling, automated actions | p99 latency > 500 ms for 5 minutes |
| **Dashboards** | Visual overviews | Service health per environment |
| **Container Insights / Lambda Insights** | Container and function performance | ECS task CPU/memory, restarts |
| **Application Signals / X-Ray** | Distributed traces and service-level metrics (OpenTelemetry-based) | Slow downstream calls in the payment flow |
| **Synthetics** | Canary scripts that test endpoints | Login journey every 5 minutes |
| **RUM** | Real user monitoring in browsers | Page load times |

### Example: a useful alarm set for a Spring Boot service

- ALB 5xx rate > 1% for 5 minutes.
- p99 `TargetResponseTime` > 800 ms.
- ECS service running task count < desired.
- RDS free storage < 10%, CPU > 80% for 15 minutes.
- SQS age of oldest message > 5 minutes (consumers falling behind).
- DLQ message count > 0.

Q30 shows how to send Spring Boot logs and Micrometer metrics to CloudWatch.

# Part 2: Intermediate Questions

## Q16. How would you deploy a Spring Boot application on AWS and configure its runtime dependencies?

### Approach

A typical production setup is a **container on ECS Fargate** (or EKS) behind an **ALB**, with configuration and secrets injected at runtime and all infrastructure defined as code.

```text
GitHub/GitLab --> CI: build, test, scan --> image --> ECR
CD (CodePipeline/GitHub Actions/Argo) --> ECS service update (rolling or blue/green)
VPC: public subnets: ALB, NAT gateways
     private subnets: ECS tasks (Spring Boot), Aurora, ElastiCache
Runtime config: Parameter Store/AppConfig (non-secret), Secrets Manager (secrets),
                task role (IAM permissions), CloudWatch Logs (awslogs/FireLens)
```

### Steps

**Step 1: Build the image.** Use Spring Boot's buildpacks (`./mvnw spring-boot:build-image`) or a multi-stage Dockerfile with a JRE base image; run as non-root; set JVM memory as a percentage of the container (`-XX:MaxRAMPercentage=75`).

**Step 2: Push to ECR** with immutable tags (git SHA) and image scanning enabled.

**Step 3: Define infrastructure as code** (CDK, Terraform or CloudFormation): VPC, ALB, target group with health check on `/actuator/health/readiness`, ECS cluster/service, task definition, auto scaling, security groups, log groups, alarms.

**Step 4: Task definition** declares CPU/memory, port, environment, secrets and roles:

```json
{ "family": "payments-service",
  "cpu": "1024", "memory": "2048", "networkMode": "awsvpc",
  "taskRoleArn": "arn:aws:iam::111122223333:role/payments-task-role",
  "executionRoleArn": "arn:aws:iam::111122223333:role/ecs-execution-role",
  "containerDefinitions": [ {
    "name": "app",
    "image": "111122223333.dkr.ecr.eu-west-1.amazonaws.com/payments:4f2a9c1",
    "portMappings": [ { "containerPort": 8080 } ],
    "environment": [ { "name": "SPRING_PROFILES_ACTIVE", "value": "prod" } ],
    "secrets": [ { "name": "SPRING_DATASOURCE_PASSWORD",
      "valueFrom": "arn:aws:secretsmanager:eu-west-1:111122223333:secret:payments-db" } ],
    "logConfiguration": { "logDriver": "awslogs",
      "options": { "awslogs-group": "/ecs/payments", "awslogs-region": "eu-west-1",
                   "awslogs-stream-prefix": "app" } } } ] }
```

**Step 5: Runtime dependencies.** Database endpoint and Redis endpoint come from Parameter Store or environment; credentials from Secrets Manager (Q19); AWS SDK clients get permissions from the task role; outbound calls to the internet through NAT gateways or VPC endpoints (S3, SQS, Secrets Manager) to avoid NAT costs and keep traffic private.

**Step 6: Deploy safely.** Rolling update with minimum healthy percent 100% and the deployment circuit breaker (automatic rollback), or CodeDeploy blue/green with test traffic; graceful shutdown (`server.shutdown=graceful`) and ALB deregistration delay aligned.

**Step 7: Observe.** Logs to CloudWatch, metrics via Micrometer, traces via OpenTelemetry, alarms on 5xx and latency.

### Example Spring configuration

```yaml
spring:
  config:
    import: "aws-parameterstore:/config/payments/"   # Spring Cloud AWS
  datasource:
    url: jdbc:postgresql://${DB_HOST}:5432/payments
    username: payments_app
server:
  shutdown: graceful
management:
  endpoint.health.probes.enabled: true
```

## Q17. How would a Spring Boot application securely connect to a database hosted on AWS?

### Layers of protection

| Layer | Measure |
|---|---|
| **Network** | Database in **private subnets**, no public access; security group allows port 5432 only from the app's security group |
| **Encryption in transit** | TLS required (`rds.force_ssl=1` for PostgreSQL); client verifies the server certificate (`sslmode=verify-full` with the RDS CA bundle) |
| **Encryption at rest** | Storage encrypted with KMS (snapshots and replicas too) |
| **Credentials** | Stored in **Secrets Manager** with automatic rotation, or **IAM database authentication** (short-lived tokens instead of passwords) |
| **Least privilege in the DB** | Separate users per service; application user has DML on its schema only; migrations run with a separate user |
| **Connection management** | HikariCP sized properly; **RDS Proxy** for many clients or Lambda (pools connections, faster failover, supports IAM auth) |
| **Audit** | Database activity streams/pgaudit logs; CloudTrail for management actions |

### Example: TLS + Secrets Manager with Spring Cloud AWS

```yaml
spring:
  config:
    import: "aws-secretsmanager:/secret/payments-db"   # provides username/password keys
  datasource:
    url: >-
      jdbc:postgresql://payments.cluster-abc.eu-west-1.rds.amazonaws.com:5432/payments
      ?sslmode=verify-full&sslrootcert=/etc/ssl/rds-global-bundle.pem
    hikari:
      maximum-pool-size: 20
      max-lifetime: 840000        # shorter than rotation and proxy limits
```

### IAM database authentication

The app generates a token signed with its role credentials (valid 15 minutes) and uses it as the password; no static password exists. The AWS Advanced JDBC Wrapper can do this automatically and also speeds up failover detection for Aurora.

```java
String token = RdsUtilities.builder().region(Region.EU_WEST_1).build()
        .generateAuthenticationToken(b -> b.hostname(host).port(5432)
                .username("payments_app"));
```

### Rotation without outages

With Secrets Manager rotation, use the "alternating users" strategy or the AWS JDBC wrapper's Secrets Manager plugin, which refreshes credentials when authentication fails; keep Hikari `max-lifetime` short enough so connections are re-created with new credentials.

## Q18. An EC2 instance needs access to S3. How would you grant access without storing long-lived credentials on the instance?

### Answer: an IAM role attached through an instance profile

1. Create a role with a trust policy for `ec2.amazonaws.com`.
2. Attach a **least-privilege** permissions policy (only the bucket and actions needed).
3. Attach the role to the instance via an **instance profile**.
4. The AWS SDK's **default credentials provider chain** fetches temporary credentials from the **instance metadata service (IMDSv2)** and refreshes them automatically.

```json
{ "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::bank-statements/statements/*" },
    { "Effect": "Allow", "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::bank-statements",
      "Condition": { "StringLike": { "s3:prefix": "statements/*" } } } ] }
```

```java
S3Client s3 = S3Client.builder().region(Region.EU_WEST_1).build();
// No keys: DefaultCredentialsProvider finds the instance role credentials
```

### Hardening

- Enforce **IMDSv2** (session tokens, hop limit 1 for containers) to block SSRF attacks that try to steal credentials from the metadata endpoint.
- Use an **S3 gateway VPC endpoint** so traffic doesn't traverse the internet, and a bucket policy that only allows access via that endpoint (`aws:SourceVpce`).
- Encrypt with SSE-KMS and grant the role `kms:Decrypt`/`GenerateDataKey` on that key only.

### Equivalents elsewhere

ECS: **task role**; Lambda: **execution role**; EKS: **Pod Identity** or IRSA; on-premises servers: **IAM Roles Anywhere** (X.509 certificates exchanged for temporary credentials). The principle is the same: **identities get temporary credentials; nobody stores access keys**.

## Q19. How would you store application secrets securely and make them available to running services?

### Options

| Store | Use for | Features |
|---|---|---|
| **AWS Secrets Manager** | DB passwords, API keys, OAuth client secrets | Automatic rotation (Lambda-based, built in for RDS), versioning (`AWSCURRENT`/`AWSPREVIOUS`), cross-region replication, resource policies |
| **SSM Parameter Store** (`SecureString`) | Configuration and simpler secrets | KMS encryption, hierarchy (`/payments/prod/...`), cheaper, no built-in rotation |
| **KMS** | Encryption keys themselves | Keys never leave KMS; envelope encryption |

### Getting secrets into services

**Option A: injected by the platform.** ECS task definition `secrets` (Q16) or EKS with the Secrets Store CSI driver / External Secrets Operator. The app reads environment variables or files.

**Option B: loaded by the app at start-up.** Spring Cloud AWS config import:

```yaml
spring:
  config:
    import:
      - "aws-secretsmanager:/secret/payments-db;/secret/card-network-api"
      - "aws-parameterstore:/config/payments/"
```

**Option C: fetched on demand with caching.** For secrets that rotate often, use the Secrets Manager caching client or reload on authentication failure.

### Good practices

- Least privilege: each service's role can read only its own secrets (`secretsmanager:GetSecretValue` on specific ARNs); KMS key policies restrict decryption.
- Rotation enabled; applications tolerate rotation (re-read on failure, short connection lifetimes).
- Never in code, Git, Docker images, build logs or plain environment files; mask secrets in logs and actuator endpoints.
- CloudTrail audits every `GetSecretValue`; alerts on unusual access.
- Separate secrets per environment and account.

## Q20. How would you manage application user identities and passwords securely in an AWS-hosted application?

### Principle

Don't build password storage yourself unless you must. Use a managed identity provider: **Amazon Cognito user pools** (or another OIDC provider such as Okta, Auth0, Entra ID, Keycloak). The application receives **tokens**, never passwords.

### With Cognito

- **User pool**: sign-up, sign-in, password policies, MFA (TOTP, SMS, email), passkeys/WebAuthn, account recovery, email/phone verification, advanced security (compromised-credential detection, adaptive authentication), federation with SAML/OIDC and social providers.
- **Managed login** pages or your own UI using the APIs; OAuth 2.0 authorization code flow with PKCE.
- **Tokens**: ID token, access token (JWT), refresh token; app clients and scopes per application.
- Lambda triggers for custom logic (pre-sign-up checks, custom claims, migration of users from a legacy store).

### Spring Boot as a resource server

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://cognito-idp.eu-west-1.amazonaws.com/eu-west-1_AbC123
```

```java
@Bean
SecurityFilterChain api(HttpSecurity http) throws Exception {
    return http.authorizeHttpRequests(a -> a
                   .requestMatchers("/actuator/health/**").permitAll()
                   .requestMatchers("/payments/**").hasAuthority("SCOPE_payments/write")
                   .anyRequest().authenticated())
               .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))
               .build();
}
```

### If you must store passwords yourself

Hash with a slow, salted algorithm (Argon2id or bcrypt via Spring Security's `DelegatingPasswordEncoder`), never encrypt or log them; enforce MFA, rate-limit login, detect credential stuffing, check breached-password lists.

### Bank-specific points

Strong customer authentication (MFA) for payments, step-up authentication for high-risk actions, device binding for mobile apps, audit of authentication events.

## Q21. How would you use AWS services to secure access to your application's APIs?

### Layered approach

```text
Client --> CloudFront + AWS WAF (managed rules, rate-based rules, bot control, geo rules)
       --> Shield (DDoS; Advanced for critical apps)
       --> API Gateway or ALB
             - TLS 1.2+ with ACM certificates; mTLS for partner APIs
             - authentication: Cognito/JWT authorizer, Lambda authorizer, IAM (SigV4)
             - throttling and usage plans/API keys (for metering, not security)
       --> Spring Boot (private subnets): validates JWT again, scope/role checks,
           fine-grained authorization (e.g. Amazon Verified Permissions/Cedar or in-app)
       --> Data access with least-privilege IAM roles
```

### Choices per client type

| Client | Mechanism |
|---|---|
| Customer web/mobile app | OAuth/OIDC with Cognito (authorization code + PKCE), JWT access tokens |
| Partner systems | mTLS on API Gateway custom domains or NLB + client credentials grant |
| Internal AWS services | IAM authorization (SigV4) on API Gateway, or private APIs with VPC endpoints |
| Service-to-service in the VPC | Private ALB/VPC Lattice with IAM auth policies, or mTLS via service mesh |

### Additional controls

- **Private APIs** reachable only from specific VPCs (resource policies + interface endpoints).
- **Input validation** and request size limits (API Gateway models, WAF body inspection, Bean Validation in Spring).
- **Logging and audit**: access logs (API Gateway/ALB), WAF logs, CloudTrail, application audit logs.
- **Secrets** for third parties in Secrets Manager; no API keys in clients.
- **Defence in depth**: services still validate tokens and authorise every request; the gateway is not the only line.

### Example rule

A WAF rate-based rule blocks any IP sending more than 2,000 requests in 5 minutes to `/login`, and the payments endpoint requires the `payments/write` scope in the JWT, checked at the gateway and again in Spring Security.

## Q22. How would you implement large-file uploads to S3, including recovery from interrupted uploads?

### Multipart upload

Large objects are uploaded in **parts** (5 MiB to 5 GiB each, up to 10,000 parts), in parallel, then combined:

```text
CreateMultipartUpload -> uploadId
UploadPart(1..N) in parallel (each retried independently) -> ETags
CompleteMultipartUpload(uploadId, [partNumber, ETag]...) -> single object
(AbortMultipartUpload to cancel)
```

AWS recommends multipart for objects above ~100 MB.

### From a Java server: S3 Transfer Manager

```java
S3AsyncClient s3 = S3AsyncClient.crtBuilder()
        .targetThroughputInGbps(10.0)
        .minimumPartSizeInBytes(16L * 1024 * 1024)
        .build();
S3TransferManager tm = S3TransferManager.builder().s3Client(s3).build();

FileUpload upload = tm.uploadFile(b -> b
        .putObjectRequest(r -> r.bucket("bank-archive").key("exports/2026-12.parquet"))
        .source(Paths.get("/data/exports/2026-12.parquet")));
CompletedFileUpload done = upload.completionFuture().join();
```

The CRT-based client splits, parallelises and retries parts automatically.

### Recovery from interruptions

- **Within the process**: failed parts are retried; the transfer manager can **pause** an upload and serialise a `ResumableFileUpload` to disk; after a restart, `tm.resumeUploadFile(resumable)` continues with only the missing parts.
- **From clients (browser/mobile)**: the server keeps the `uploadId` per upload session; on resume, it calls `ListParts` to see which parts exist and returns presigned URLs for the missing ones (Q23).
- **Integrity**: per-part checksums (`x-amz-checksum-sha256` or CRC32C) verified by S3; full-object checksum checked after completion.
- **Cleanup**: lifecycle rule `AbortIncompleteMultipartUpload` after N days, because incomplete parts are billed but invisible in normal listings.

### Faster uploads from far away

S3 Transfer Acceleration (uploads go to the nearest edge location) for global users.

## Q23. How would you use presigned URLs to support direct uploads while controlling access and expiration?

### Flow

```text
1. Client -> API: "I want to upload passport.jpg, 4 MB, image/jpeg" (authenticated)
2. API checks permissions, size, type; creates key uploads/{customerId}/{uuid}.jpg;
   returns a presigned PUT URL valid for 5 minutes (or presigned POST with conditions)
3. Client PUTs the file directly to S3
4. S3 event -> SQS -> processor: virus scan, validation, move to final location,
   update the DB (document status = RECEIVED)
```

### Generating the URL

```java
PresignedPutObjectRequest presigned = presigner.presignPutObject(p -> p
        .signatureDuration(Duration.ofMinutes(5))
        .putObjectRequest(r -> r.bucket("kyc-uploads")
                .key("uploads/%s/%s.jpg".formatted(customerId, UUID.randomUUID()))
                .contentType("image/jpeg")
                .serverSideEncryption(ServerSideEncryption.AWS_KMS)));
return new UploadTicket(presigned.url(), presigned.signedHeaders());
```

The client must send the same signed headers (content type, encryption); otherwise the signature fails.

### Controlling access

| Concern | Control |
|---|---|
| Who can upload | The API authenticates and authorises before issuing the URL |
| Where | Server chooses the key (never trust a client-provided path) |
| What size/type | **Presigned POST policy** with `content-length-range` and `Content-Type` conditions (presigned PUT can't limit size; validate afterwards) |
| How long | Short expiry (minutes); signing credentials' lifetime also limits it |
| Integrity | Require a checksum header in the signed request |
| Safety | Upload into a **quarantine prefix/bucket**; process only after scanning; block public access |
| Abuse | Rate limit URL issuance per user; lifecycle rules delete unprocessed uploads |

For large files, issue presigned URLs for each **multipart part** (Q22) instead of one PUT (single PUT is limited to 5 GB).

## Q24. How would you evaluate S3 durability and availability requirements when choosing a storage configuration?

### Two different properties

- **Durability**: the probability that data is **not lost**. S3 Standard is designed for 99.999999999% (eleven nines) by storing data across at least three AZs. Store 10 million objects and you'd expect to lose one object about every 10,000 years.
- **Availability**: the probability that you can **access** data at a given time. S3 Standard is designed for 99.99% (SLA 99.9%); Standard-IA 99.9%; One Zone-IA 99.5%.

### Questions to ask

| Question | Influences |
|---|---|
| Can the data be re-created? | One Zone-IA acceptable for re-creatable data (thumbnails, derived files) |
| What if a whole region is unavailable? | Cross-Region Replication (CRR) to a second region |
| What about mistakes and malicious deletes? | **Versioning**, MFA delete, **Object Lock** (WORM), backups (AWS Backup) |
| Legal retention? | Object Lock compliance mode, lifecycle rules for retention and expiry |
| How quickly must reads succeed? | Storage class (Glacier classes need restores), multi-region access points |
| Ransomware/insider risk? | Replication to a separate account with restricted permissions + Object Lock |

Eleven-nines durability protects against **hardware** failures, not against **someone deleting the data**. Most real data loss comes from application bugs, misconfiguration and compromised credentials.

### Example: banking statements and KYC documents

- S3 Standard with **versioning** and **SSE-KMS**.
- **CRR** to a second region in a separate **backup account** (DR and isolation).
- **Object Lock** in compliance mode for the regulatory retention period.
- Lifecycle transitions to cheaper classes (Q6); noncurrent versions expired after 90 days.
- Block Public Access, bucket policy requiring TLS (`aws:SecureTransport`) and the VPC endpoint.

### Example: thumbnails of uploaded images

S3 One Zone-IA or Standard without replication: they can be regenerated from the originals.

## Q25. How does DynamoDB partition data, and how would you choose an effective partition key?

### How partitioning works

- Every item has a **primary key**: a **partition key** (PK), optionally with a **sort key** (SK).
- DynamoDB hashes the PK to choose a **partition**. Items with the same PK (an **item collection**) are stored together, sorted by SK.
- Each partition holds up to ~10 GB and serves up to **3,000 read capacity units and 1,000 write capacity units per second**. DynamoDB splits partitions automatically as data or traffic grows, and **adaptive capacity** shifts throughput to busy partitions, but a single **key** can't exceed the per-partition limits.

### A good partition key

1. **High cardinality**: many distinct values (customer ID, account ID, order ID).
2. **Even access**: requests spread across many keys; no single key receiving a large share of traffic.
3. **Matches the access patterns**: the main queries become `PK = x` (and SK conditions), not scans.

### Example: transactions per account

```text
Table: account_transactions
PK = ACCOUNT#ACC-77            SK = TX#2026-12-11T10:02:03Z#tx-981
Query: PK = ACCOUNT#ACC-77 AND SK BETWEEN TX#2026-12-01 AND TX#2026-12-31
```

### Bad choices and fixes

| Bad key | Problem | Fix |
|---|---|---|
| `status` (PENDING/DONE) | Few values; all writes on 2 partitions | Use entity ID as PK; GSI on status with sharding |
| `date` | All of today's writes hit one key | PK = entity ID; or `date#shard` with random shard 0–9 |
| `merchant_id` for a giant merchant | One hot key | **Write sharding**: `MERCHANT#M1#3` (suffix 0–N), query all suffixes and merge |

### Design method

List the access patterns first ("get account's transactions by month", "get transaction by ID", "find pending transactions older than 1 hour"), then design keys and indexes for them. Single-table designs often use generic `PK`/`SK` attributes with prefixes (`ACCOUNT#`, `TX#`).

## Q26. What are DynamoDB Global Secondary Indexes, and when would you introduce one?

### Meaning

A **Global Secondary Index (GSI)** is an alternative key structure on a table: it has its **own partition key and optional sort key**, chosen from any attributes, and its own throughput. DynamoDB copies (projects) items into the index **asynchronously**.

| | GSI | LSI (Local Secondary Index) |
|---|---|---|
| Partition key | Any attribute | Same as the table |
| Sort key | Any attribute | Different from the table's |
| When created | Any time | Only at table creation |
| Consistency | **Eventually consistent** reads only | Strongly consistent reads possible |
| Limits | Up to 20 per table (default) | Up to 5; item collection limited to 10 GB |

### When to introduce one

When a **new access pattern** needs a different key than the table's primary key.

```text
Table PK = ACCOUNT#id, SK = TX#timestamp#txId
New need: find a transaction by its external payment reference
GSI1: GSI1PK = PAYREF#<reference>  ->  Query GSI1 where GSI1PK = PAYREF#PR-7781
New need: list pending transactions by age for a reconciliation job
GSI2: GSI2PK = STATUS#PENDING#<shard 0-9>, GSI2SK = createdAt (sparse index)
```

### Design points

- **Projection**: `KEYS_ONLY`, `INCLUDE` (selected attributes) or `ALL`: more projection means faster reads but more storage and write cost.
- **Sparse indexes**: only items that have the GSI key attributes appear (set `GSI2PK` only while a transaction is pending, remove it when done): small, cheap indexes for "work queues".
- **Write cost**: every table write that changes indexed attributes also writes the GSI; a throttled GSI (provisioned mode) can throttle table writes.
- **Hot keys apply to GSIs too**: `STATUS#PENDING` alone would be a hot key, hence the shard suffix.
- **Eventual consistency**: just-written items may not appear in the GSI for a moment; don't use a GSI for uniqueness checks.

## Q27. When would you choose Amazon MQ instead of SQS?

### Meaning

- **SQS** is a serverless, AWS-native queue with its own API: virtually unlimited throughput, no brokers to manage.
- **Amazon MQ** is a managed **message broker** running **Apache ActiveMQ** or **RabbitMQ**, supporting standard protocols: JMS, AMQP 0-9-1/1.0, MQTT, STOMP, OpenWire.

### Choose Amazon MQ when

| Situation | Why MQ |
|---|---|
| **Migrating existing applications** that use JMS/ActiveMQ/RabbitMQ | Lift and shift without rewriting messaging code |
| Need **standard protocols** (AMQP, MQTT, STOMP) for interoperability with partners or devices | SQS only has its own API |
| Need broker features: **topics with durable subscriptions**, **message selectors**, complex routing (RabbitMQ exchanges), **request/reply** with temporary queues, **priorities** | Not available (or limited) in SQS |
| **XA/JMS transactions** across messaging and a database (legacy designs) | JMS transaction semantics |

### Choose SQS when

New cloud-native applications; very high or spiky throughput; no broker operations, patching or capacity sizing; pay-per-use; deep integration with Lambda, SNS, EventBridge.

### Trade-offs

| | SQS | Amazon MQ |
|---|---|---|
| Operations | None | Broker instances, sizing, maintenance windows, active/standby |
| Throughput | Nearly unlimited | Limited by broker instance size |
| Cost model | Per request | Per broker hour + storage |
| Protocols | AWS API (JMS via a client library) | JMS, AMQP, MQTT, STOMP, OpenWire |

### Example

A bank migrating a core banking integration layer that uses JMS queues with message selectors and XA transactions moves it to **Amazon MQ for ActiveMQ** first (no code change), then gradually rewrites new integrations with SQS/SNS/EventBridge.

## Q28. What is Amazon EventBridge, and how would you use it to route application events?

### Meaning

**EventBridge** is a serverless **event bus**. Producers put events (JSON) on a bus; **rules** match events by content and route them to **targets** (Lambda, SQS, SNS, Step Functions, API destinations over HTTP, other buses or accounts, and more). It also receives events from AWS services and SaaS partners.

### Main features

- **Content-based filtering** with event patterns (match on source, detail-type, field values, prefixes, numeric ranges).
- **Input transformation** before delivery.
- **Archive and replay** of events.
- **Schema registry** and code bindings.
- **Cross-account/cross-region** routing (central event bus).
- **EventBridge Pipes** (point-to-point source → filter → enrich → target) and **EventBridge Scheduler** (cron/one-off scheduled invocations).
- Retries with a DLQ per target.

### Example: payment events

```java
eventBridge.putEvents(b -> b.entries(PutEventsRequestEntry.builder()
        .eventBusName("payments-bus")
        .source("bank.payments")
        .detailType("PaymentCompleted")
        .detail("""
            {"paymentId":"p-981","accountId":"ACC-77","amount":25000,"currency":"EUR"}
            """)
        .build()));
```

```json
{ "source": ["bank.payments"],
  "detail-type": ["PaymentCompleted"],
  "detail": { "amount": [ { "numeric": [">=", 10000] } ] } }
```

The rule above sends large payments to the AML (anti-money-laundering) review queue; another rule sends all `PaymentCompleted` events to the notifications queue; a third routes everything to an archive for 90-day replay.

### EventBridge vs SNS vs Kafka

| | EventBridge | SNS | MSK (Kafka) |
|---|---|---|---|
| Strength | Rich content routing, many targets, SaaS/AWS events, replay | High-throughput simple fan-out, mobile/SMS/email | Ordered log, high throughput, long retention, stream processing |
| Latency | Typically sub-second (higher than SNS) | Very low | Very low |
| Ordering | No | FIFO topics | Per partition |

Use EventBridge for integration and routing between services/teams; SNS+SQS for high-volume fan-out; Kafka for event streaming.

## Q29. How would you design asynchronous event processing using AWS services?

### Reference design

```text
Producer service --(transactional outbox)--> publisher --> SNS topic / EventBridge bus
   --> SQS queue per consumer (with DLQ, redrive policy)
   --> consumer: ECS service with @SqsListener, or Lambda (event source mapping)
   --> idempotent processing (DynamoDB/DB idempotency table), side effects
Monitoring: queue depth, age of oldest message, DLQ count, consumer errors
Workflows with several steps: Step Functions
```

### Design decisions

**Reliable publishing.** Write the business change and an outbox row in the same DB transaction; a relay publishes outbox rows to SNS/EventBridge (avoids "DB committed but event lost").

**One queue per consumer.** Each consumer controls its own pace, retries and DLQ; filter policies or rules deliver only relevant events.

**Visibility timeout and retries.** Set the visibility timeout above the maximum processing time; failed messages reappear after the timeout; `maxReceiveCount` (e.g. 5) moves poison messages to the DLQ. For exponential backoff, change visibility per message or use delay queues.

**Idempotency.** SQS standard is at-least-once; store processed event IDs (`attribute_not_exists` conditional put in DynamoDB, or a unique constraint in the DB).

**Ordering.** Use FIFO queues with `MessageGroupId` = entity ID only where needed.

**Batching.** Receive up to 10 messages per call; Lambda batch sizes and **partial batch responses** (`ReportBatchItemFailures`) so one bad message doesn't retry the whole batch.

**Scaling.** ECS consumers scale on `ApproximateNumberOfMessagesVisible` per task; Lambda scales automatically (set maximum concurrency to protect the database).

**Large payloads.** Claim-check: store the payload in S3, send the key.

**Observability.** Correlation IDs in message attributes; tracing; alarms on age of oldest message and DLQ > 0; DLQ redrive tooling after fixes.

### Example consumer (Spring Cloud AWS)

```java
@SqsListener(value = "statement-requests", maxConcurrentMessages = "20")
void handle(StatementRequested event) {
    if (!idempotency.markProcessing(event.eventId())) return;   // duplicate
    byte[] pdf = generator.generate(event.accountId(), event.month());
    store.save(event.accountId(), event.month(), pdf);
    idempotency.markDone(event.eventId());
}                       // success -> message deleted; exception -> retried, then DLQ
```

## Q30. How would you configure logs, metrics, dashboards, and alarms for a Spring Boot application using CloudWatch?

### Logs

- Log **JSON to stdout** (Spring Boot structured logging: `logging.structured.format.console=ecs` or `logstash`), with trace ID, span ID and correlation IDs.
- ECS: `awslogs` driver or **FireLens** (Fluent Bit) to CloudWatch Logs (and optionally to OpenSearch/S3); EKS: Fluent Bit DaemonSet / CloudWatch Observability add-on.
- Log groups per service and environment; **retention** set (e.g. 30 days hot, export to S3 for long-term); KMS encryption.
- **Logs Insights** queries:

```text
fields @timestamp, level, message, traceId
| filter service = "payments" and level = "ERROR"
| stats count() by bin(5m)
```

### Metrics

Micrometer → CloudWatch with `micrometer-registry-cloudwatch2`, or OpenTelemetry → CloudWatch (Application Signals/ADOT collector), or **Embedded Metric Format** in logs.

```yaml
management:
  cloudwatch:
    metrics:
      export:
        namespace: bank/payments
        step: 1m
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true
```

Keep dimensions low-cardinality (service, endpoint pattern, status class; never user IDs). Add business metrics: `payments.completed`, `payments.failed{reason}`.

### Dashboards

One per service: traffic (requests/s), errors (5xx rate), latency (p50/p95/p99), saturation (CPU, memory, JVM heap, DB connections), dependencies (DB latency, SQS age), and business KPIs. A higher-level dashboard per product for on-call.

### Alarms

| Alarm | Condition | Action |
|---|---|---|
| High error rate | 5xx > 1% for 5 min | Page on-call (SNS → PagerDuty/Opsgenie) |
| Latency | p99 > 800 ms for 10 min | Page |
| SLO burn rate | Multi-window burn-rate alarms (Application Signals SLOs) | Page/ticket |
| Unhealthy tasks | Healthy host count < desired | Page |
| Consumer lag | SQS age of oldest message > 5 min | Ticket/page |
| DLQ | Messages visible > 0 | Ticket |
| Resource | DB CPU > 80% for 15 min | Ticket |

Use **composite alarms** to reduce noise (page only if errors and latency are both bad), anomaly detection for traffic drops, and link every alarm to a runbook. Define everything (log groups, metric filters, dashboards, alarms) in CDK/Terraform alongside the service.

# Part 3: Advanced and Scenario-Based Questions

Q31, Q32 and Q40 are design questions and follow the five-step design format. The others are troubleshooting and planning scenarios.

## Q31. How would you design an AWS-hosted application to meet a 99.9% availability target?

### Step 1: Clarify requirements

- **What 99.9% means**: at most **43.8 minutes** of unavailability per month (8.76 hours/year). Measured how? Define the **SLI**: percentage of successful requests (non-5xx, under 1 s) at the load balancer, per month.
- **Scope**: customer-facing banking APIs (balances, payments) for one region's customers; planned maintenance counts against the budget unless excluded by agreement.
- **Dependencies**: Aurora PostgreSQL, ElastiCache, SQS, Cognito, a third-party card network.
- **Out of scope here**: regional disaster recovery (that's Q32), though design choices should support it.

### Step 2: Estimate scale

- 3,000 requests/s peak; 30 services on ECS Fargate.
- Error budget: 0.1% of ~5 billion monthly requests = 5 million failed requests, or 43 minutes of full outage.
- A serial chain of dependencies multiplies availability: 5 components at 99.95% each → 0.9995^5 ≈ 99.75%, **below** the target.
- **What this tells us:** every component on the critical path must be redundant (multi-AZ) or removed from the synchronous path; deployments and changes (the most common cause of outages) must be safe and reversible; detection and recovery must take minutes, not hours.

### Step 3: High-level design

```text
Route 53 (health checks) --> CloudFront + WAF --> ALB (3 AZs)
   --> ECS Fargate services: min 2 tasks per AZ across 3 AZs, auto scaling,
       circuit-breaker deployments (or blue/green)
   --> Aurora PostgreSQL: writer + 2 readers in other AZs (failover < 30 s),
       RDS Proxy / AWS JDBC wrapper for fast reconnection
   --> ElastiCache (Valkey) cluster mode, Multi-AZ with automatic failover
   --> SQS/SNS/EventBridge (regional, multi-AZ by design) for async work
   --> external card network via bulkhead + circuit breaker + timeouts
Observability: CloudWatch SLO (Application Signals), synthetics canaries, alarms -> on-call
Infrastructure as code; automated rollbacks; runbooks; game days
```

### Step 4: Deep dive

**Eliminate single points of failure**

| Component | Redundancy |
|---|---|
| Compute | Tasks spread across 3 AZs; enough capacity that losing one AZ leaves ≥ 100% of peak capacity on the other two (or scale fast) |
| Load balancing | ALB in 3 AZs; health checks on readiness endpoint |
| Database | Aurora Multi-AZ with replicas in other AZs; automatic failover; app handles reconnection |
| Cache | ElastiCache replicas + automatic failover; app tolerates cache loss (falls back to DB with protection) |
| Messaging | SQS/SNS (managed, multi-AZ) |
| NAT | One NAT gateway per AZ (not a shared single NAT) |
| Secrets/config | Cached in the app at start-up; refresh failures don't break running tasks |

**Static stability**

Design so an AZ failure doesn't require control-plane actions to recover: pre-provision capacity across AZs instead of relying on scaling up during the event.

**Make changes safe** (deployments cause most incidents)

ECS deployment circuit breaker with automatic rollback, or CodeDeploy blue/green with canary traffic and CloudWatch alarm rollback; feature flags; database migrations backward compatible (expand/contract); infrastructure changes through reviewed pipelines.

**Graceful degradation**

Timeouts on every call, retries with backoff and jitter, circuit breakers, bulkheads per dependency; when the card network is down, accept payment instructions and queue them (async) instead of failing; serve cached balances with a "last updated" marker if the database is read-only during failover.

**Health checks done right**

Liveness checks only the process; readiness checks critical local dependencies; ALB removes unhealthy tasks; no deep health checks that fail everything when a shared dependency blips.

**Detection and response**

SLO burn-rate alarms page on-call within minutes; synthetic canaries test login and payment journeys; runbooks; regular game days (AWS Fault Injection Service: kill tasks, fail over Aurora, block an AZ).

**Maintenance without downtime**

Aurora minor upgrades with zero-downtime patching or blue/green deployments for databases; rolling ECS updates; maintenance windows in low-traffic hours.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| 3 AZs with headroom | Survives an AZ loss without degradation | ~50% extra compute capacity |
| Aurora instead of single-instance RDS | Failover in seconds | Higher database cost |
| Async processing for external dependencies | External outages don't break the user path | Eventual consistency, status UX |
| Blue/green + automated rollback | Bad deploys contained in minutes | Pipeline complexity |

**Bottlenecks**: the database writer (single writer; failover is the remaining risk), third-party dependencies with lower SLAs, human response time at night (automate rollback and failover).

### Before/after: how an answer sounds

**Before**

> "Deploy on AWS with auto scaling and a load balancer, and it will be highly available."

**After**

> "99.9% is 43 minutes a month, measured as successful requests at the ALB. Every critical component runs across three AZs with enough headroom to lose one: ECS tasks, ALB, Aurora with replicas and sub-30-second failover, ElastiCache with automatic failover, and NAT per AZ. Because deployments cause most outages, they use blue/green or circuit-breaker rollbacks with expand-and-contract migrations. External dependencies sit behind timeouts, circuit breakers and queues, so their failures degrade features instead of failing requests. SLO burn-rate alarms and canaries detect problems in minutes, and game days prove the recovery paths."

### Remember this

**Availability comes from removing single points of failure, making changes safe, and detecting and recovering fast, all measured against an explicit error budget.**

### Quick self-check

Five services call each other in sequence, each 99.95% available. Can the user-facing path meet 99.9%?

*(Answer: No. The combined availability is about 99.75%. You need redundancy within each step, fewer synchronous hops, or asynchronous processing so failures don't chain.)*

## Q32. How would you define and implement a disaster recovery strategy, including recovery time and acceptable data loss?

### Step 1: Clarify requirements

- **Disaster**: loss of a whole AWS region (or a region-wide service failure), large data corruption, ransomware, or account compromise, not just one AZ.
- **RTO** (Recovery Time Objective): how long until service is restored.
- **RPO** (Recovery Point Objective): how much data (time) can be lost.
- Business input per service (from a business impact analysis):

| Service | RTO | RPO |
|---|---|---|
| Payments, balances | 15 minutes | Near zero (seconds) |
| Customer onboarding | 4 hours | 15 minutes |
| Statements, analytics | 24 hours | 24 hours |

- Regulatory requirements (operational resilience rules for banks) and regular DR testing.

### Step 2: Estimate scale

- Aurora 5 TB; S3 200 TB documents; 30 services; DynamoDB tables 2 TB.
- Aurora Global Database replicates with typical lag under 1 second; restoring 5 TB from snapshots would take hours (incompatible with a 15-minute RTO).
- **What this tells us:** tier-1 services need **warm standby** with continuous replication; lower tiers can use backup-and-restore; one strategy for everything is either too expensive or too slow.

### Step 3: High-level design

```text
Primary region (eu-west-1)                     DR region (eu-central-1)
ECS services (full capacity)                   ECS services (warm: reduced capacity,
                                                scaled up on failover)
Aurora Global Database writer  ---async--->    Aurora secondary cluster (read-only)
DynamoDB Global Tables         <--multi-->     DynamoDB replica
S3 (versioning, Object Lock)   ---CRR----->    S3 replica bucket (separate account copy)
Secrets Manager (replicated secrets), ECR (replicated images), IaC for both regions
Route 53 / Application Recovery Controller: routing controls, readiness checks
AWS Backup: cross-region and cross-account vault copies (logically air-gapped vault)
```

### Step 4: Deep dive

**DR strategies (AWS's four patterns)**

| Strategy | How | RTO / RPO | Cost |
|---|---|---|---|
| **Backup and restore** | Backups copied to another region; rebuild with IaC when needed | Hours / hours | Lowest |
| **Pilot light** | Data replicated continuously; core infrastructure (DB) running, compute off | Tens of minutes / seconds-minutes | Low |
| **Warm standby** | Scaled-down but fully working copy running | Minutes / seconds | Medium |
| **Multi-site active/active** | Both regions serve traffic | Near zero / near zero (with conflict design) | Highest |

Payments use **warm standby**; onboarding uses **pilot light**; statements and analytics use **backup and restore**.

**Data replication**

- Aurora Global Database: storage-level replication; **managed switchover** (planned, no data loss) or **failover** (unplanned, loses up to the replication lag).
- DynamoDB Global Tables for idempotency keys and sessions.
- S3 Cross-Region Replication with Replication Time Control (15-minute SLA) for documents.
- Backups (AWS Backup) copied cross-region and to a separate, locked-down account to protect against corruption and ransomware (replication would copy the corruption too).

**Failover process**

1. Detect and decide: alarms plus a human decision for full-region failover (avoid flapping on partial failures).
2. Fence the primary: stop writes in the old region (routing controls, scale writers to zero) to prevent split brain.
3. Promote: Aurora global failover; scale DR services to full capacity.
4. Shift traffic: Route 53 ARC routing controls or DNS failover; clients reconnect.
5. Verify: synthetic tests, reconciliation of in-flight payments (outbox and acquirer status).
6. Fail back later with a planned switchover.

**Application readiness**

Region-agnostic configuration (endpoints from parameters), replicated secrets and images, idempotent processing to handle replays, no hardcoded region names, quotas pre-raised in the DR region.

**Testing**

Quarterly DR drills (real failover of tier-1 in a controlled window), restore tests of backups, runbooks with measured RTO/RPO, findings fed back into the design.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Tiered strategies per service | Spend matches business impact | More patterns to operate |
| Async cross-region replication | No latency penalty on writes | RPO of seconds on unplanned failover |
| Human-approved regional failover | Avoids false failovers | Adds minutes to RTO |
| Separate-account backups | Protection from ransomware/compromise | Extra accounts and processes |

**Bottlenecks**: scaling the DR region quickly (capacity reservations, pre-warmed minimums), DNS/client caching delaying traffic shift, data reconciliation after failover.

### Before/after: how an answer sounds

**Before**

> "We take daily backups and can restore them in another region if needed."

**After**

> "We set RTO and RPO per service from a business impact analysis. Payments need a 15-minute RTO and near-zero RPO, so they run warm standby with Aurora Global Database, DynamoDB Global Tables, replicated secrets and images, and a scaled-down service fleet. Onboarding uses pilot light, and statements use backup and restore. Failover fences the old region, promotes Aurora, scales up and shifts traffic with Route 53 ARC. Backups also go to an isolated account to protect against corruption and ransomware, and quarterly drills measure the real RTO and RPO."

### Remember this

**Disaster recovery starts with RTO and RPO per service; choose backup-restore, pilot light, warm standby or active-active to match, and prove it with drills.**

### Quick self-check

Why isn't cross-region replication enough protection against ransomware that encrypts the primary database?

*(Answer: Replication copies the damage to the replica. You need point-in-time backups in an isolated, immutable store, such as a separate account with a locked vault.)*

## Q33. A Spring Boot application on AWS suddenly becomes slow or starts failing. How would you investigate compute resources, database performance, networking, and dependencies?

### Approach: scope first, then follow the request path

**Step 1: Establish facts.** When did it start? All endpoints or some? All tasks/AZs or some? Error type (5xx, timeouts, 4xx)? What changed (deployment, config, traffic, AWS Health Dashboard events)?

**Step 2: Look at the user-facing symptoms.** ALB metrics: `TargetResponseTime`, `HTTPCode_Target_5XX_Count`, `HTTPCode_ELB_5XX_Count` (502/503/504 point to target problems), `RejectedConnectionCount`, healthy host count.

**Step 3: Compute (ECS/EC2).** CPU and memory per task (Container Insights), task restarts and stop reasons (OOM kills, failing health checks), CPU throttling, JVM metrics (heap, GC pauses, thread pool saturation, Hikari pending connections) via Micrometer.

**Step 4: Database.** RDS Performance Insights / Database Insights: top SQL by wait time, waits (locks, I/O, CPU), connection counts, replica lag, storage and IOPS (burst balance on gp2), Aurora failover events, long-running transactions, blocking locks.

**Step 5: Networking.** Security group/NACL changes (CloudTrail), DNS resolution issues, NAT gateway errors and port allocation (`ErrorPortAllocation`), VPC endpoint limits, cross-AZ latency, TLS handshake errors, connection resets.

**Step 6: Dependencies.** Traces (X-Ray/Application Signals) to find which span grew; downstream latency and error rates; third-party status; throttling from AWS APIs (`ThrottlingException` from DynamoDB, Secrets Manager, KMS); SQS backlog.

**Step 7: Logs.** Logs Insights: error spikes by exception type and time, correlation with deployments.

### Common causes and evidence

| Symptom | Likely cause | Evidence |
|---|---|---|
| Latency up, DB time up | Slow query after deploy, missing index, lock contention | Performance Insights top SQL; traces |
| Requests waiting, CPU low | Connection pool exhaustion | Hikari pending > 0, `connection timeout` logs |
| 502s after deploy | App not listening yet / shutdown not graceful | ALB target health, deregistration timing |
| Periodic stalls | Full GC pauses, heap too small vs container limit | GC logs, heap metrics |
| Errors only in one AZ | AZ impairment or one bad task | Per-AZ metrics, AWS Health |
| Timeouts to internet APIs | NAT gateway saturation or third-party slowness | NAT metrics, traces |
| Sudden 403/AccessDenied | IAM policy change, expired credentials | CloudTrail, logs |

### Mitigate first, then fix

Roll back a suspect deployment, scale out if CPU-bound, fail over or kill blocking queries, open circuit breakers to a failing dependency, shed non-critical load. Then fix the root cause and write a blameless post-incident review with action items (alarms that should have fired earlier, capacity tests).

## Q34. Traffic increases sharply, but adding application instances does not improve performance. How would you identify scaling limits and adjust the architecture?

### Why it happens

Adding instances only helps if the **application tier** is the bottleneck. If the limit is a **shared resource**, more instances add more pressure on it and can make things worse.

### Find the bottleneck

1. **Compare utilisation**: app CPU low but latency high → instances are waiting on something.
2. **Traces**: which span dominates (DB query, Redis, external API, lock)?
3. **Check shared resources**, using the table below.

| Shared resource | Signs | Fix |
|---|---|---|
| Database CPU/IO | DB CPU 90%+, rising query latency | Query/index tuning, caching, read replicas, Aurora scaling, sharding, moving workloads off |
| DB connections | `max_connections` reached; Hikari timeouts grow with instance count | Smaller pools, **RDS Proxy**, fewer instances with more threads, virtual threads with bounded pools |
| Row/table locks | Lock waits in Performance Insights | Shorter transactions, different update patterns (append instead of update a counter) |
| Hot cache key / Redis CPU | One shard at 100% | Key sharding, local caching, replicas |
| DynamoDB hot partition | Throttling on one key | Key redesign (Q35) |
| Downstream service/API rate limits | 429s, queueing | Caching, batching, async processing, negotiated limits |
| NAT gateway / network | Port allocation errors, bandwidth | VPC endpoints, more NAT gateways |
| AWS service quotas | Throttling from KMS, Secrets Manager, STS, API Gateway | Cache secrets/keys, request quota increases |
| Synchronised work | Locks in the app, single-threaded consumers | Partition work, parallel consumers |

Finally, **load test** with the same data shape to reproduce and confirm the limit; use the **Universal Scalability Law** idea: contention and coherence costs make throughput flatten or fall as nodes grow.

### Adjust the architecture

- **Reduce work per request**: caching (CloudFront, ElastiCache, Caffeine), fewer queries, smaller payloads.
- **Move work off the request path**: queues for non-essential steps.
- **Scale the data tier**: read replicas with read routing, partitioning/sharding, purpose-built stores (DynamoDB for key lookups, OpenSearch for search).
- **Protect shared resources**: connection limits, bulkheads, rate limiting, load shedding.
- **Auto scale on the right signal**, with a maximum that the database can support.

### Example

Payments latency rose from 120 ms to 2 s at a marketing peak; doubling ECS tasks from 20 to 40 made it worse. Performance Insights showed `LWLock` and connection waits: 40 tasks × 30 connections = 1,200 connections on an Aurora writer. Fix: RDS Proxy, pool size 10, two hot queries moved to read replicas with an index, and caching of account limits in Redis. Latency returned to 150 ms with 25 tasks.

## Q35. A DynamoDB workload develops hot partitions and throttling. How would you investigate and improve its key design and access patterns?

### Investigate

1. **CloudWatch metrics**: `ThrottledRequests`, `ReadThrottleEvents`/`WriteThrottleEvents` per table and per GSI; consumed vs provisioned capacity. Table-level consumption well below capacity while throttling = **hot key/partition**.
2. **CloudWatch Contributor Insights for DynamoDB**: shows the most accessed and most throttled **partition keys**: usually identifies the hot key immediately.
3. **Check GSIs**: a GSI with a low-cardinality key (e.g. `status`) throttles writes to the base table.
4. **Application logs**: `ProvisionedThroughputExceededException`, retries, request patterns (a batch job scanning, a popular merchant).
5. **Capacity mode**: provisioned with too-low capacity or auto scaling reacting too slowly; on-demand tables can also throttle when traffic jumps far above previous peaks or on a hot key.

### Common causes and fixes

| Cause | Fix |
|---|---|
| Low-cardinality PK (status, date, type) | Redesign key with entity ID; GSI with sharded key (`STATUS#PENDING#0..9`) |
| A single very popular item (celebrity merchant, config item) | Cache reads (DAX or ElastiCache, or in-process); write sharding with suffixes and aggregation |
| Time-based keys (all writes for "today") | Add random/hashed suffix; or PK on entity, time in SK |
| Large item collections read with `Query` repeatedly | Pagination, projection, caching, precomputed aggregates |
| Hot GSI | Better GSI key; sparse index; separate table for that access pattern |
| Bursty batch jobs | Rate limit the job (token bucket), spread over time, use exports to S3 for analytics instead of scans |
| Counters updated by many writers | Sharded counters summed on read, or aggregate in a stream (DynamoDB Streams → Lambda) |

### Write-sharding example

```java
int shard = ThreadLocalRandom.current().nextInt(10);
String pk = "MERCHANT#%s#%d".formatted(merchantId, shard);   // spread writes over 10 keys
// read: query all 10 shard keys in parallel and merge results
```

### Process

Re-list the access patterns with their request rates, model keys so the busiest patterns spread evenly, test with realistic skew, then migrate (dual-write or backfill via a new table/GSI, switch reads, remove old). Keep exponential backoff with jitter in the SDK (default retry strategy) but don't rely on retries to hide a design problem.

## Q36. How would you reduce AWS infrastructure costs while preserving required performance and availability?

### Approach: measure, then optimise the largest items first

**Step 1: Visibility.** Cost Explorer, Cost and Usage Reports (CUR) in Athena, mandatory **cost allocation tags** (service, team, environment), AWS Budgets with alerts, Compute Optimizer and Trusted Advisor recommendations. Know cost per service and per business unit (cost per transaction).

**Step 2: Find the big items** (typical order): compute, databases, data transfer (NAT, cross-AZ, internet egress), storage, logs/monitoring.

### Levers

| Area | Actions |
|---|---|
| **Rightsizing** | Reduce over-provisioned task CPU/memory, instance sizes, RDS instance classes using real utilisation (Compute Optimizer); JVM tuned to the container size |
| **Pricing models** | **Savings Plans** / Reserved Instances for steady baseline (often 30–60% cheaper); **Spot** for fault-tolerant workloads (batch, CI, async workers, Fargate Spot) |
| **Graviton (ARM)** | Java runs well on ARM: often ~20% better price-performance for EC2, Fargate, RDS, ElastiCache |
| **Elasticity** | Auto scaling with sensible minimums; schedule non-production environments off outside working hours; ephemeral test environments |
| **Serverless where idle** | Lambda/Aurora Serverless v2/DynamoDB on-demand for spiky or low-use workloads |
| **Storage** | S3 lifecycle and Intelligent-Tiering; delete old snapshots and unattached EBS volumes; gp2 → gp3 |
| **Data transfer** | **VPC endpoints** for S3/DynamoDB (gateway endpoints are free) instead of NAT; keep chatty services in the same AZ where possible; CloudFront for egress |
| **Logs and metrics** | Retention policies, lower log levels in prod, sample debug logs, drop high-cardinality custom metrics, Infrequent Access log class |
| **Databases** | Read replicas only where needed, Aurora I/O-Optimized vs Standard choice based on I/O share, stop idle dev databases |
| **Architecture** | Caching to reduce DB size; batch instead of per-item calls; remove unused resources |

### Preserving performance and availability

- Never reduce below the capacity needed to **lose one AZ at peak** (Q31).
- Change one thing at a time with before/after metrics (latency, errors).
- Keep Spot only for interruptible work, with on-demand fallback.
- Savings Plans for the baseline only; scale above it on demand.

### Example results

Moving ECS to Graviton Fargate, rightsizing tasks from 2 vCPU/4 GB to 1 vCPU/2 GB (after measuring), a Compute Savings Plan for the baseline, S3 gateway endpoints (NAT data charges dropped), log retention from "never expire" to 30 days plus S3 export, and nightly shutdown of dev/test environments: a 35–45% reduction with unchanged SLOs.

## Q37. How would you migrate an on-premises Java application to AWS, including data migration, cutover, and rollback?

### Plan

**Step 1: Assess.** Inventory applications, dependencies (databases, file shares, MQ, LDAP, batch jobs, partner connections), traffic and data volumes, compliance constraints. Choose a strategy per application (the "7 Rs"): rehost (lift and shift), replatform (e.g. to containers and RDS), refactor, repurchase, retire, retain, relocate.

**Step 2: Landing zone.** Multi-account setup (Control Tower/Organizations), networking (VPCs, Direct Connect or VPN to the data centre), IAM Identity Center, logging and security baselines, IaC.

**Step 3: Replatform the application.** Example: Java 8 WAR on WebLogic → Spring Boot (Java 21) container on ECS; externalised config; logs to stdout; secrets in Secrets Manager; files on S3 instead of NFS; sessions in ElastiCache.

**Step 4: Data migration.**

| Data | Method |
|---|---|
| Oracle/SQL Server/PostgreSQL DB | **AWS DMS**: full load + **CDC** (ongoing replication) to RDS/Aurora; schema conversion with **DMS Schema Conversion / SCT** if changing engines; or native tools (Data Pump, `pg_dump`, logical replication) |
| Large file stores | **DataSync** over Direct Connect; **Snowball** for hundreds of TB with limited bandwidth |
| Messages in flight | Drain queues before cutover, or bridge MQ during transition |

**Step 5: Test.** Performance tests in AWS at production scale, data validation (row counts, checksums, DMS validation), functional regression, DR test, security review.

**Step 6: Cutover** (planned window):

1. Freeze changes; keep CDC running until lag is near zero.
2. Stop writes on-premises (application to maintenance mode).
3. Wait for CDC to apply remaining changes; validate counts and checksums.
4. Switch DNS/load balancers to AWS; partners and batch jobs to new endpoints.
5. Smoke tests and monitoring; hypercare period.

**Step 7: Rollback plan.**

- Decide **go/no-go criteria** and a rollback deadline in advance.
- **Reverse replication**: after cutover, replicate AWS database changes back to on-premises (DMS CDC in reverse), so rollback doesn't lose new transactions.
- Keep on-premises infrastructure intact until the hypercare period ends.
- Rollback = stop writes in AWS, let reverse CDC catch up, switch DNS back.

### Reduce risk further

Migrate in waves (low-risk apps first); **strangler** pattern for large systems (route some functions to AWS gradually); low DNS TTLs before cutover; rehearse the cutover end to end at least once.

## Q38. How would you deploy and scale a Java microservice on GCP?

### Platform choices

| Service | Fit |
|---|---|
| **Cloud Run** | Containers, fully managed, scales to zero, per-request or instance-based billing: the default for stateless HTTP services and event consumers |
| **GKE** (Autopilot or Standard) | Kubernetes for larger platforms, service mesh, stateful workloads, fine-grained control |
| **Compute Engine** with Managed Instance Groups | VMs for legacy or special needs |
| **App Engine** | Older PaaS; Cloud Run is preferred for new services |

### Deploying to Cloud Run

```bash
# Build the image (Jib or buildpacks) and push to Artifact Registry
./mvnw compile jib:build \
  -Dimage=europe-west1-docker.pkg.dev/bank-prod/services/payments:4f2a9c1

gcloud run deploy payments \
  --image europe-west1-docker.pkg.dev/bank-prod/services/payments:4f2a9c1 \
  --region europe-west1 --service-account payments-sa@bank-prod.iam.gserviceaccount.com \
  --cpu 2 --memory 2Gi --concurrency 80 --min-instances 2 --max-instances 50 \
  --cpu-boost --set-secrets SPRING_DATASOURCE_PASSWORD=payments-db-password:latest \
  --add-cloudsql-instances bank-prod:europe-west1:payments-db \
  --no-allow-unauthenticated
```

### Runtime integration

- **Identity**: a dedicated service account per service (no key files); on GKE, **Workload Identity Federation for GKE** maps Kubernetes service accounts to IAM.
- **Database**: Cloud SQL (PostgreSQL) via the Cloud SQL Java connector or Auth Proxy, with IAM database authentication; Spanner for global scale; Firestore/Bigtable for NoSQL.
- **Secrets/config**: Secret Manager (Spring Framework on Google Cloud `sm@` property source or mounted secrets).
- **Messaging**: Pub/Sub (push subscriptions to Cloud Run, or pull with Spring integration).
- **Networking**: global external Application Load Balancer + Cloud Armor (WAF), Serverless VPC Access or Direct VPC egress for private resources.

### Scaling

- **Cloud Run**: autoscaling by concurrent requests per instance (`--concurrency`), CPU utilisation; `--min-instances` to avoid cold starts; **startup CPU boost** for faster JVM start; consider CDS/AOT cache or GraalVM native image for start-up time.
- **GKE**: HorizontalPodAutoscaler on CPU/custom metrics, cluster autoscaling (Autopilot handles nodes), PodDisruptionBudgets, readiness/liveness probes.
- Watch shared limits: Cloud SQL connections (use connection limits and pooling), Pub/Sub flow control.

### Deployment safety

Cloud Run revisions with **traffic splitting** (canary 5% → 100%, instant rollback to a previous revision); Cloud Deploy pipelines with approvals; GKE rolling updates or progressive delivery.

## Q39. How would you troubleshoot a production service running on GCP?

### Tools (Google Cloud Observability)

| Tool | Use |
|---|---|
| **Cloud Monitoring** | Metrics: request count, latency, error rate per Cloud Run revision/GKE workload, container CPU/memory, Cloud SQL metrics; dashboards, SLOs and alerting |
| **Cloud Logging** + Logs Explorer | Structured logs (JSON on stdout becomes structured entries), log-based metrics, Log Analytics (SQL over logs) |
| **Cloud Trace** | Distributed traces (OpenTelemetry) to find slow spans |
| **Error Reporting** | Groups exceptions, shows new error types after deploys |
| **Cloud Profiler** | Continuous CPU/heap profiling of Java services in production |
| **Cloud SQL Query Insights** | Slow queries, wait events, query plans |
| **Cloud Audit Logs** | Who changed what (IAM, config, deployments) |
| **Network Intelligence Center** | Connectivity tests, firewall insights, VPC flow logs |

### Process

**Step 1: Scope.** Which service/revision, since when, which errors (5xx, timeouts, 429s)? Correlate with deployments (new Cloud Run revision, GKE rollout) and config changes in Audit Logs; check Google Cloud Service Health.

**Step 2: Golden signals** in Cloud Monitoring: traffic, errors, latency, saturation (instances at max, CPU throttling, memory near limit, container restarts/OOM kills).

**Step 3: Traces** for slow requests → identify the slow dependency (Cloud SQL, Pub/Sub, external API).

**Step 4: Logs** filtered by trace ID, severity and revision; Error Reporting for new exception groups.

**Step 5: Dependencies**: Cloud SQL Query Insights (locks, slow queries, connection limits), Pub/Sub backlog and oldest unacked message age, quota errors.

**Step 6: Platform specifics**:

- **Cloud Run**: cold starts (startup latency metric; set min instances, CPU boost), request timeouts, concurrency too high for the JVM's thread/connection pools, instances hitting max-instances (429s), CPU throttled outside requests when request-based billing is used and the app does background work.
- **GKE**: `kubectl describe pod`/events (OOMKilled, failing probes, evictions), node pressure, HPA status, network policies.

### Mitigate

Roll back traffic to the previous Cloud Run revision (seconds), scale limits up, open circuit breakers, fail over Cloud SQL if needed; then root-cause analysis and a postmortem.

### Example

After a deploy, p99 latency of `payments` jumped. Error Reporting showed `HikariPool timeout` exceptions in the new revision; Cloud Monitoring showed Cloud SQL connections at the instance limit: the new revision had raised `--max-instances` from 20 to 60 with a pool of 10 each. Rolled back traffic to the previous revision, then reduced pool size, added the Cloud SQL connector's connection limit, and set max instances according to the database's connection budget.

## Q40. How would you design reliable cloud infrastructure for a banking application, covering availability, access control, auditability, and disaster recovery?

### Step 1: Clarify requirements

- **Functional**: digital banking platform: customer APIs (accounts, payments, cards), back-office tools, batch processing (statements, regulatory reports), integrations with payment networks and the core banking system.
- **Non-functional**:
  - Availability 99.95% for customer channels; payments RTO 15 min, RPO near zero.
  - Strict **access control** (least privilege, segregation of duties, no standing admin access).
  - **Auditability**: every infrastructure and data access action traceable for years; tamper-evident logs.
  - Encryption everywhere; data residency in the EU; compliance with banking regulations (operational resilience, outsourcing rules, PCI DSS for cards).

### Step 2: Estimate scale

- 5 million customers; 2,000 requests/s peak; 40 services; 20 TB of relational data; 300 TB of documents.
- Hundreds of engineers across 15 teams; dozens of AWS accounts.
- **What this tells us:** the infrastructure must be governed as a **platform** (multi-account, guardrails, automation), not as individual hand-built environments; controls must be preventive (can't be done) and detective (is noticed), not only procedural.

### Step 3: High-level design

```text
AWS Organizations (Control Tower landing zone)
 |- Security OU: log-archive account (immutable logs), security-tooling account
 |              (GuardDuty, Security Hub, Config aggregator, Detective)
 |- Infrastructure OU: network account (Transit Gateway, Direct Connect to core banking,
 |                     inspection VPC with Network Firewall), shared services (CI/CD, ECR)
 |- Workloads OU: per domain and environment accounts (payments-prod, payments-nonprod...)
 |- Backup OU: isolated backup account with locked vaults
SCPs (guardrails), IAM Identity Center (SSO + MFA), permission sets, just-in-time access
Per workload account (eu-west-1 primary, eu-central-1 DR):
  CloudFront + WAF + Shield Advanced -> ALB -> ECS/EKS across 3 AZs (private subnets)
  Aurora PostgreSQL Global Database, ElastiCache, SQS/SNS/EventBridge, S3 with Object Lock
  KMS customer-managed keys per data domain; CloudHSM for card/PIN keys if required
CI/CD: pipelines deploy IaC (CDK/Terraform) with policy checks; no manual console changes
```

### Step 4: Deep dive

**Availability**

Multi-AZ everything (Q31), static stability, blue/green deployments with automatic rollback, chaos testing (Fault Injection Service), SLOs with burn-rate alerting, capacity reservations for critical services.

**Access control**

- **Humans**: IAM Identity Center federated with the corporate IdP; MFA; permission sets per role (developer read-only in prod, operator, break-glass); **just-in-time elevated access** with approval and time limit; break-glass accounts monitored with alerts.
- **Workloads**: task roles per service with least privilege; IAM Access Analyzer to find unused or external access; permission boundaries for team-created roles.
- **Guardrails (SCPs)**: deny disabling CloudTrail/GuardDuty/Config, deny regions outside the EU, deny unencrypted storage, deny public S3, deny leaving the organisation.
- **Network**: private subnets, no direct internet ingress except via the edge stack; egress through inspection (Network Firewall) with allow-lists; VPC endpoints; segmentation between environments; PrivateLink for partner connectivity.
- **Data**: KMS keys per domain with key policies limiting which roles can decrypt; separation of duties (key administrators can't use keys; data users can't administer keys).

**Auditability**

- **CloudTrail** organisation trail (management + selected data events, e.g. S3 object access for sensitive buckets) to the log-archive account, with **S3 Object Lock** and log file integrity validation.
- **AWS Config** with conformance packs (e.g. for PCI DSS/CIS) recording configuration history; drift detection.
- Application audit logs (who viewed or changed customer data) streamed to the same immutable archive (File 22, Q29).
- **Security Hub** aggregates findings; **GuardDuty** for threat detection; alerts routed to the SOC; evidence collection with **Audit Manager** for regulators.
- Every infrastructure change goes through Git + pipeline: the commit, review and pipeline run form the audit trail.

**Disaster recovery**

Tiered RTO/RPO (Q32): warm standby in a second EU region for payments and accounts (Aurora Global Database, replicated secrets/images, IaC); backups in an isolated account (logically air-gapped vault, Object Lock); quarterly failover drills with evidence for regulators; exit strategy and documented dependency on the provider (regulatory requirement for outsourcing).

**Encryption and keys**

TLS 1.2+ everywhere (internal mTLS where required), encryption at rest with customer-managed KMS keys, automatic key rotation, CloudHSM or payment cryptography services for card and PIN keys under PCI rules.

**Operations**

Patch management (managed services, automated AMI/container base image updates), vulnerability scanning (Inspector, ECR scanning), incident response runbooks with automation (isolate compromised resources), regular access reviews.

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Multi-account with SCP guardrails | Blast-radius isolation, enforced controls | More accounts and networking to manage |
| Just-in-time access, no standing admin | Lower insider/credential risk | Slower emergency access (break-glass process) |
| Immutable central logging | Trustworthy audits | Storage cost, log volume management |
| Warm standby DR | Meets 15-min RTO | Extra cost of the standby region |
| IaC-only changes | Repeatable, reviewed, auditable | Requires mature pipelines and discipline |

**Bottlenecks**: central network account as a shared dependency (make it highly available), approval processes slowing delivery (automate policy checks), log volume and cost.

### Before/after: how an answer sounds

**Before**

> "We deploy in multiple AZs, use IAM roles, enable CloudTrail and take backups."

**After**

> "The platform is a Control Tower landing zone: separate accounts per domain and environment, a log-archive account with Object Lock, an isolated backup account, and SCPs that make disabling logging or leaving the EU impossible. People sign in through Identity Center with MFA and get just-in-time elevation, while services use least-privilege task roles and domain-specific KMS keys. Workloads run multi-AZ with blue/green deployments, and payments have warm standby in a second EU region with tested failover. CloudTrail, Config and application audit logs flow to immutable storage, and every change goes through IaC pipelines, so the audit trail is the Git history plus the logs."

### Remember this

**Reliable banking infrastructure is a governed platform: isolated accounts, enforced guardrails, least-privilege and just-in-time access, immutable audit logs, multi-AZ workloads and tested disaster recovery.**

### Quick self-check

An engineer with production admin rights tries to stop the CloudTrail trail to hide a change. What prevents it?

*(Answer: An organisation SCP denies stopping or deleting CloudTrail in member accounts, the trail's logs live in a separate log-archive account under Object Lock, and the attempt itself is recorded and alerted on.)*
