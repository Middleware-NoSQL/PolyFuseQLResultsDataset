# PolyFuseQL: A Unified Middleware for Polyglot Persistence
This repository contains the benchmarking datasets for the research paper "PolyFuseQL: A Unified Middleware for Polyglot Persistence Using the Strategy Design Pattern and Apache Spark Federation."

# Overview

PolyFuseQL is a smart routing layer that acts as a universal SQL translator for heterogeneous database systems, including PostgreSQL, Redis, Neo4j, MongoDB, and Cassandra. It allows developers to perform transparent queries using standard SQL, eliminating the need for database-specific NoSQL implementation logic.

# Data Availability

The performance datasets used to produce the reported results, are publicly available in this repository.

# Dataset Description

The performance dataset includes the following metrics:

| Column Name   | Description   | Unit          |
| ------------- | ------------- | ------------- | 
| scale | TPC-H Scale Factor. | Dimensionless |
| backend | Target database system (e.g., neo4j, redis). | String | 
| variant | Storage model/connector type (e.g., hash, json).| String | 
| query | TPC-H query identifier (e.g., Q1, Q6). | String |
| latency_s | Total PolyFuseQL response time. | Seconds |
| valid | Semantic verification against baseline. | Boolean
| rows | Number of returned records. | Integer
| ground_truth_latency_s | Execution time for the PostgreSQL baseline. | Seconds
| cpu_physical | Physical CPU cores available. | Count
| cpu_logical | Logical CPU threads available. | Count
| ram_gb | System RAM allocated. | GB
| os | Operating system environment. | String |
