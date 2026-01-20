# Multi-Cloud Distributed Database Benchmarking

**Technologies:** AWS RDS PostgreSQL · Apache Cassandra · Google Cloud Spanner · YCSB · AWS EC2 · GCP Compute Engine

## Overview
This project benchmarks and compares the performance, scalability, and cost characteristics of three distributed database systems across multiple cloud platforms using the Yahoo! Cloud Serving Benchmark (YCSB).

The goal was to evaluate how different database architectures behave under identical workloads, dataset sizes, and concurrency levels, enabling a fair, apples-to-apples comparison.

## Systems Evaluated
- **PostgreSQL (AWS RDS)** – Traditional relational database with strong consistency and vertical scaling.
- **Apache Cassandra (AWS EC2)** – Distributed NoSQL database optimized for high availability and horizontal scalability.
- **Google Cloud Spanner (GCP)** – Globally distributed, strongly consistent SQL database.

## Benchmarking Methodology
- **Dataset size:** 1,000,000 records  
- **Operations per run:** 5,000,000  
- **Workloads:**  
  - Workload A: 50% reads / 50% updates  
  - Workload B: Read-mostly  
  - Workload C: Read-only  
- **Concurrency levels:** 100, 200, 400, 600, 800 threads  
- **Runs per configuration:** 3  
- **Metrics collected:**  
  - Throughput (ops/sec)  
  - Average latency  
  - p95 and p99 latency  
  - Error rates  

## Key Engineering Challenges
- Ensuring identical YCSB workloads across heterogeneous database architectures.
- Diagnosing and resolving Cloud Spanner client-side session pool bottlenecks at high concurrency.
- Normalizing performance and cost metrics across AWS and GCP pricing models.

## Repository Structure
```text
architecture/ → System architecture diagrams
benchmarking/ → YCSB workloads and execution commands
results/ → Raw benchmark data and graphs
analysis/ → Performance and cost analysis
docs/ → Full project report and setup documentation
```

## Author
**Ananyaa Tanwar**  
MS in Information Management, University of Illinois Urbana-Champaign
