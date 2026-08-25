# Cassandra-Essential

A comprehensive, hands-on learning repository for **Apache Cassandra** — covering core concepts, CQL (Cassandra Query Language), data modeling patterns, and practical exercises for beginners and intermediate developers.

---

## Table of Contents

- [Overview](#overview)
- [What is Apache Cassandra?](#what-is-apache-cassandra)
- [Why Use Cassandra?](#why-use-cassandra)
- [Core Concepts](#core-concepts)
- [Architecture](#architecture)
- [Data Modeling](#data-modeling)
- [CQL Quick Reference](#cql-quick-reference)
- [Hands-On Practice](#hands-on-practice)
- [Best Practices](#best-practices)
- [Common Pitfalls](#common-pitfalls)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Resources](#resources)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

**Cassandra-Essential** is designed to be a structured reference and practice guide for anyone learning Apache Cassandra — from first-time NoSQL users to developers preparing for production workloads.

This repository will grow to include:

- Conceptual explanations with real-world analogies
- Copy-paste-ready CQL examples
- Data modeling walkthroughs (query-first design)
- Hands-on exercises with solutions
- Anti-patterns and how to avoid them

---

## What is Apache Cassandra?

**Apache Cassandra** is a free, open-source, distributed **NoSQL wide-column database** designed to handle massive amounts of data across many commodity servers, providing **high availability** with **no single point of failure**.

Originally developed at Facebook and later donated to the Apache Software Foundation, Cassandra is built for:

- **Write-heavy workloads** at global scale
- **Always-on** applications (no downtime for maintenance)
- **Geographic distribution** (multi-datacenter replication)
- **Linear scalability** (add nodes → add capacity)

### Key Characteristics

| Characteristic | Description |
|----------------|-------------|
| **Distributed** | Data is spread across a cluster of nodes |
| **Decentralized** | No master node; every node is equal (peer-to-peer) |
| **Eventually Consistent** | Tunable consistency levels per read/write |
| **Schema-flexible** | Columns can vary per row (within a table) |
| **Partition-oriented** | Data is organized and accessed by partition key |

---

## Why Use Cassandra?

### Ideal Use Cases

- **Time-series data** — IoT sensors, metrics, logs, event streams
- **User activity tracking** — clicks, views, sessions, feeds
- **Messaging & chat** — high-throughput message storage
- **Product catalogs** — large catalogs with flexible attributes
- **Recommendation engines** — fast writes, denormalized reads
- **Global applications** — multi-region active-active deployments

### When NOT to Use Cassandra

- Heavy **JOIN**-based relational queries
- Complex **ACID transactions** across multiple rows/tables
- Workloads dominated by **ad-hoc analytics** (use Spark + Cassandra instead)
- Small datasets that fit comfortably in a single PostgreSQL/MySQL instance

---

## Core Concepts

### 1. Cluster & Nodes

A **cluster** is a collection of **nodes** (servers). Each node stores a portion of the data and participates in reads and writes. There is no central coordinator — any node can serve as a coordinator for client requests.

```
┌─────────┐   ┌─────────┐   ┌─────────┐
│ Node 1  │───│ Node 2  │───│ Node 3  │
└─────────┘   └─────────┘   └─────────┘
       \         |         /
        \        |        /
         \       |       /
          ┌─────────────┐
          │   Client    │
          └─────────────┘
```

### 2. Keyspace

A **keyspace** is the top-level namespace in Cassandra — similar to a **database** in relational systems. It defines:

- Replication strategy (how many copies of data exist)
- Replication factor (number of replicas per partition)

```cql
CREATE KEYSPACE my_keyspace
  WITH replication = {
    'class': 'NetworkTopologyStrategy',
    'datacenter1': 3
  }
  AND durable_writes = true;
```

### 3. Table

A **table** stores rows of data. Unlike relational databases, Cassandra tables are optimized around **access patterns** (queries), not normalized entity relationships.

### 4. Partition Key

The **partition key** determines which node(s) store a row. All rows with the same partition key live on the same node(s). Choosing the right partition key is the **most critical** design decision.

```cql
CREATE TABLE users_by_country (
    country TEXT,
    user_id UUID,
    name TEXT,
    email TEXT,
    PRIMARY KEY (country, user_id)
);
-- Partition key: country
-- Clustering key: user_id (orders rows within a partition)
```

### 5. Clustering Key

**Clustering columns** define the sort order of rows **within** a partition. They enable range queries within a single partition.

```cql
-- Query all users in 'US', ordered by user_id
SELECT * FROM users_by_country WHERE country = 'US';
```

### 6. Primary Key

The **PRIMARY KEY** consists of:

- **Partition key** (required) — determines data distribution
- **Clustering key(s)** (optional) — determines row ordering within partition

| Primary Key Type | Example | Use Case |
|------------------|---------|----------|
| Simple | `PRIMARY KEY (user_id)` | One partition key only |
| Compound | `PRIMARY KEY (country, user_id)` | Partition + one clustering column |
| Composite | `PRIMARY KEY ((country, state), user_id)` | Multi-column partition key |

### 7. Replication & Consistency

**Replication** copies data across nodes for fault tolerance.

| Strategy | Description |
|----------|-------------|
| `SimpleStrategy` | Single datacenter only; not for production |
| `NetworkTopologyStrategy` | Multi-datacenter; production recommended |

**Consistency Level** controls how many replicas must acknowledge a read or write:

| Level | Description |
|-------|-------------|
| `ONE` | Fastest; lowest consistency |
| `QUORUM` | Majority of replicas (common default) |
| `LOCAL_QUORUM` | Quorum in local datacenter only |
| `ALL` | All replicas; highest consistency, slowest |

### 8. Tunable Consistency

Cassandra trades **CAP theorem** flexibility: you tune consistency per operation rather than globally. For many apps, `LOCAL_QUORUM` writes + `LOCAL_QUORUM` reads provide a strong balance.

---

## Architecture

### Write Path

1. Client sends write to any node (coordinator)
2. Coordinator determines partition owner(s) via partitioner
3. Data written to **commit log** (durability)
4. Data stored in **memtable** (in-memory)
5. When memtable is full → flushed to **SSTable** (on disk, immutable)
6. Replicas updated based on replication factor

### Read Path

1. Client sends read to coordinator
2. Coordinator checks **memtable** + **SSTables** (with bloom filters)
3. Data merged if multiple versions exist
4. Response returned at requested consistency level

### Compaction

Over time, multiple SSTables are **compacted** into fewer files to improve read performance and reclaim disk space.

| Compaction Strategy | Best For |
|---------------------|----------|
| SizeTieredCompactionStrategy (STCS) | Write-heavy, time-series |
| LeveledCompactionStrategy (LCS) | Read-heavy workloads |
| TimeWindowCompactionStrategy (TWCS) | TTL-based time-series data |

---

## Data Modeling

> **Golden Rule:** Design tables around your **queries**, not your entities.

### Query-First Design Process

1. **List all queries** your application needs
2. **Design one table per query** (denormalization is expected)
3. **Choose partition keys** that distribute load evenly
4. **Avoid hot partitions** (one key receiving disproportionate traffic)
5. **Use clustering keys** for sorting and range filters within partitions

### Example: Social Media "Posts by User"

**Query:** Get the latest 20 posts for a user.

```cql
CREATE TABLE posts_by_user (
    user_id UUID,
    posted_at TIMESTAMP,
    post_id UUID,
    content TEXT,
    likes COUNTER,
    PRIMARY KEY (user_id, posted_at, post_id)
) WITH CLUSTERING ORDER BY (posted_at DESC);
```

```cql
-- Efficient: single partition read
SELECT * FROM posts_by_user
WHERE user_id = ?
LIMIT 20;
```

### Denormalization Example

If you also need posts by hashtag, create a **second table**:

```cql
CREATE TABLE posts_by_hashtag (
    hashtag TEXT,
    posted_at TIMESTAMP,
    post_id UUID,
    user_id UUID,
    content TEXT,
    PRIMARY KEY (hashtag, posted_at, post_id)
) WITH CLUSTERING ORDER BY (posted_at DESC);
```

Same data, duplicated — this is **by design** in Cassandra.

### Collections

Cassandra supports embedded collections for simple one-to-many within a row:

```cql
CREATE TABLE users (
    user_id UUID PRIMARY KEY,
    name TEXT,
    emails SET<TEXT>,
    phone_numbers MAP<TEXT, TEXT>,
    addresses LIST<TEXT>
);
```

> ⚠️ Keep collections small (hundreds of items max). Large collections hurt performance.

### User-Defined Types (UDTs)

```cql
CREATE TYPE address (
    street TEXT,
    city TEXT,
    zip TEXT
);

CREATE TABLE customers (
    id UUID PRIMARY KEY,
    name TEXT,
    home_address address,
    work_address address
);
```

---

## CQL Quick Reference

### DDL — Data Definition Language

```cql
-- Create keyspace
CREATE KEYSPACE IF NOT EXISTS ecommerce
  WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 3};

USE ecommerce;

-- Create table
CREATE TABLE IF NOT EXISTS products (
    product_id UUID,
    category TEXT,
    name TEXT,
    price DECIMAL,
    created_at TIMESTAMP,
    PRIMARY KEY (category, created_at, product_id)
) WITH CLUSTERING ORDER BY (created_at DESC);

-- Alter table
ALTER TABLE products ADD description TEXT;

-- Create index (use sparingly — not for high-cardinality columns)
CREATE INDEX ON products (name);

-- Drop table
DROP TABLE IF EXISTS products;
```

### DML — Data Manipulation Language

```cql
-- Insert (upsert — inserts or updates)
INSERT INTO products (category, created_at, product_id, name, price)
VALUES ('electronics', toTimestamp(now()), uuid(), 'Laptop', 999.99);

-- Update
UPDATE products SET price = 899.99
WHERE category = 'electronics' AND created_at = ? AND product_id = ?;

-- Delete
DELETE FROM products
WHERE category = 'electronics' AND created_at = ? AND product_id = ?;

-- Select
SELECT * FROM products WHERE category = 'electronics' LIMIT 10;

-- Allow filtering (avoid in production — scans all nodes)
SELECT * FROM products WHERE name = 'Laptop' ALLOW FILTERING;
```

### Useful Functions

```cql
-- UUIDs
SELECT uuid() FROM system.local;

-- Timestamps
SELECT toTimestamp(now()) FROM system.local;
SELECT now() FROM system.local;

-- TTL (Time To Live)
INSERT INTO sessions (session_id, data) VALUES (?, ?) USING TTL 3600;

-- Lightweight transactions (compare-and-set)
INSERT INTO accounts (id, balance) VALUES (?, 100)
IF NOT EXISTS;

UPDATE accounts SET balance = 150 WHERE id = ? IF balance = 100;
```

---

## Hands-On Practice

> 🚧 **Coming soon** — exercises will be added to this repository.

### Planned Modules

| Module | Topics |
|--------|--------|
| **01 — Setup** | Install Cassandra, cqlsh, Docker setup |
| **02 — CQL Basics** | CRUD operations, keyspaces, tables |
| **03 — Data Modeling** | Partition keys, clustering, denormalization |
| **04 — Time Series** | TTL, TWCS, querying by time ranges |
| **05 — Consistency** | Replication, consistency levels, LWT |
| **06 — Advanced** | UDTs, counters, materialized views |

### Quick Start with Docker

```bash
# Pull and run Cassandra
docker run --name cassandra -p 9042:9042 -d cassandra:latest

# Connect with cqlsh
docker exec -it cassandra cqlsh

# Verify connection
cqlsh> DESCRIBE CLUSTER;
```

### Sample Exercise: Create Your First Keyspace

```cql
CREATE KEYSPACE learning
  WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 1};

USE learning;

CREATE TABLE students (
    department TEXT,
    student_id UUID,
    name TEXT,
    gpa DECIMAL,
    PRIMARY KEY (department, student_id)
);

INSERT INTO students (department, student_id, name, gpa)
VALUES ('CS', uuid(), 'Alice', 3.8);

INSERT INTO students (department, student_id, name, gpa)
VALUES ('CS', uuid(), 'Bob', 3.5);

SELECT * FROM students WHERE department = 'CS';
```

---

## Best Practices

### Partition Key Design

- ✅ Choose keys with **high cardinality** (many unique values)
- ✅ Ensure even **data distribution** across nodes
- ❌ Avoid monotonically increasing keys (e.g., timestamp-only) — causes hot spots
- ✅ Use **compound partition keys** when needed: `((tenant_id, date), event_id)`

### Query Design

- ✅ Always include **full partition key** in WHERE clause
- ✅ Use **clustering key ranges** for time-based queries
- ❌ Avoid `ALLOW FILTERING` in production
- ❌ Avoid secondary indexes on high-cardinality columns

### Operations

- ✅ Set **TTL** on ephemeral data (sessions, cache, logs)
- ✅ Monitor **compaction** and disk usage
- ✅ Use **NetworkTopologyStrategy** in production
- ✅ Run regular **nodetool repair** for consistency
- ✅ Test with realistic data volumes before production

### Data Modeling

- ✅ **Denormalize** — duplicate data across tables for different queries
- ✅ Keep partitions **under ~100 MB** (ideally much smaller)
- ✅ Limit rows per partition (rule of thumb: < 100,000 rows)
- ❌ Don't treat Cassandra like PostgreSQL

---

## Common Pitfalls

| Pitfall | Problem | Solution |
|---------|---------|----------|
| **Hot partitions** | One key gets all traffic | Salt partition key, use compound keys |
| **Wide partitions** | Millions of rows in one partition | Split by time bucket or sub-key |
| **ALLOW FILTERING** | Full cluster scan | Redesign table for query |
| **Secondary indexes** | Slow, not distributed | Create query-specific table instead |
| **Large collections** | Slow reads/writes | Normalize into separate table |
| **No ORDER BY support** | Can't sort arbitrary columns | Use clustering key order at table creation |
| **Cross-partition consistency** | No multi-row transactions | Design for single-partition operations |

---

## Repository Structure

```
Cassandra-Essential/
├── README.md                 # This file
├── concepts/                   # (planned) Deep-dive concept guides
│   ├── architecture.md
│   ├── consistency.md
│   └── replication.md
├── cql/                        # (planned) CQL examples by topic
│   ├── ddl-examples.cql
│   ├── dml-examples.cql
│   └── advanced.cql
├── data-modeling/              # (planned) Modeling walkthroughs
│   ├── ecommerce/
│   ├── time-series/
│   └── social-media/
├── exercises/                  # (planned) Hands-on exercises
│   ├── 01-setup/
│   ├── 02-cql-basics/
│   └── solutions/
└── docker/                     # (planned) Docker compose for local dev
    └── docker-compose.yml
```

---

## Getting Started

### Prerequisites

- Java 11+ (for running Cassandra locally)
- Docker (recommended for quick setup)
- Basic understanding of databases and SQL-like syntax

### Installation Options

| Method | Command / Link |
|--------|----------------|
| **Docker** | `docker run -p 9042:9042 cassandra:latest` |
| **Official docs** | [cassandra.apache.org/doc](https://cassandra.apache.org/doc/latest/) |
| **DataStax Astra** | Free cloud Cassandra — [astra.datastax.com](https://astra.datastax.com) |

### Connect with cqlsh

```bash
cqlsh localhost 9042
```

---

## Resources

### Official Documentation

- [Apache Cassandra Documentation](https://cassandra.apache.org/doc/latest/)
- [CQL Reference](https://cassandra.apache.org/doc/latest/cassandra/developing/cql/)
- [Data Modeling Guide](https://cassandra.apache.org/doc/latest/cassandra/developing/data_modeling/)

### Books

- *Cassandra: The Definitive Guide* — Eben Hewitt & Jeff Carpenter
- *Learning Apache Cassandra* — Mat Brown

### Tools

| Tool | Purpose |
|------|---------|
| **cqlsh** | Interactive CQL shell |
| **nodetool** | Cluster administration |
| **DataStax Studio** | Visual query and modeling |
| **Medusa** | Backup and restore |
| **Reaper** | Repair management |

---

## Contributing

Contributions are welcome! If you'd like to add examples, exercises, or fix documentation:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/add-cql-examples`)
3. Commit your changes (`git commit -m 'Add CQL examples for time-series'`)
4. Push to the branch (`git push origin feature/add-cql-examples`)
5. Open a Pull Request

---

## License

This project is open source and available for educational purposes. See the repository for license details.

---

<p align="center">
  <strong>Built with ❤️ for the Cassandra community</strong><br>
  <sub>Star ⭐ this repo if you find it helpful!</sub>
</p>
