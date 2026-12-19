# Scalability for Dummies Series

System design study notes covering the four-part *Scalability for Dummies* series on building horizontally scalable web applications—from stateless application clones and database scaling to in-memory caching and asynchronous processing.

## Contents

| Part | File | Core Topics |
| --- | --- | --- |
| Part 1: Clones | [1. Clones.md](./1.%20Clones.md) | Load balancing, stateless servers, centralized session stores (Redis), deployment automation, machine images (AMI) |
| Part 2: Database | [2.Database.md](./2.Database.md) | Master-slave replication, sharding, denormalization, SQL tuning, NoSQL trade-offs (MySQL vs. MongoDB/CouchDB) |
| Part 3: Cache | [3.  Cache.md](./3.%20%20Cache.md) | In-memory caching (Redis, Memcached), cached database queries vs. cached objects, cache invalidation |
| Part 4: Asynchronism | [4. Asynchronism.md](./4.%20Asynchronism.md) | Pre-rendering & CDN caching, job queues (RabbitMQ, ActiveMQ, Redis lists), background worker architecture |

## Series Overview

### 1. [Clones](./1.%20Clones.md)
- Place application servers behind a **load balancer** to distribute traffic evenly.
- Keep servers **stateless**: every server runs the identical codebase and stores no local user-specific state.
- Store sessions in a **centralized data store** (such as an external database or persistent in-memory cache like Redis).
- Use automated deployment and machine images (e.g., AWS AMI) to spin up identical server clones quickly.

### 2. [Database](./2.Database.md)
- Horizontal server scaling eventually shifts the bottleneck to the database layer.
- **Path #1 (Scale Relational DB)**: Add read replicas (master-slave replication), scale up master RAM, and apply sharding, denormalization, and SQL tuning.
- **Path #2 (Denormalize Early)**: Avoid joins in database queries (via NoSQL like MongoDB/CouchDB or join-free MySQL) and perform joins in application code before introducing a caching layer.

### 3. [Cache](./3.%20%20Cache.md)
- Place an **in-memory key-value cache** (Redis or Memcached) between the application and primary database; avoid file-based local caching.
- **Cached Database Queries**: Cache query results keyed by hashed queries (simple, but complex expiration/invalidation).
- **Cached Objects** *(recommended)*: Assemble complete domain objects/datasets and store them in cache for simpler invalidation and asynchronous worker pre-assembly.

### 4. [Asynchronism](./4.%20Asynchronism.md)
- **Pre-computing / Pre-rendering (Async #1)**: Generate expensive content ahead of time (e.g., static HTML via scheduled jobs) and serve via CDN (e.g., AWS S3 + CloudFront).
- **Job Queues & Workers (Async #2)**: Offload long-running tasks to background workers via message brokers/queues (RabbitMQ, ActiveMQ, or Redis lists) and notify clients once complete.
