# Transaction CDC Streaming: Postgres → Debezium → Kafka

**Captures every insert and update on a transactions table as a full before/after event in Kafka, with an audit layer that records who changed which column and what it was before.**

## What I built on top of a standard Debezium setup

- **Full row images:** `REPLICA IDENTITY FULL` plus the `pgoutput` plugin, so every update event carries both the before and the after state
- **Column-level audit trail:** PL/pgSQL triggers stamp `modified_by` / `modified_at` and write a JSONB `change_info` diff (old → new per changed column), so downstream consumers get a self-describing change history
- **One-command stack:** Docker Compose with health checks and dependency ordering for Postgres, Kafka, Kafka Connect + Debezium, and Control Center; the connector is registered through the Kafka Connect REST API
- **Realistic load:** a Faker + psycopg2 generator for synthetic financial transactions

## Why it matters

CDC is how warehouses and lakehouses stay in sync with OLTP systems without nightly full loads. The same pattern (log-based capture, full row images, idempotent consumers) shows up in the MDM platform I run at work.

---

## Setup guide

* [Overview](#overview) 🌐
* [System Architecture](#system-architecture) 🏛️
* [Prerequisites](#prerequisites) 🛠️
* [Installation](#installation) 🚀
* [Docker Services](#docker-services) 🐳
    * [Zookeeper](#zookeeper) 🐘
    * [Kafka Broker](#kafka-broker) 🚀
    * [Debezium](#debezium) 🔄
    * [Debezium UI](#debezium-ui) 💻
    * [Postgres](#postgres) 🐘
* [Getting Started](#getting-started) 🚦
* [Customization](#customization) 🛠️
* [References](#references) 📖


## Overview
This project demonstrates the implementation of a Change Data Capture (CDC) system using Debezium, Kafka, Postgres, and Docker. The system generates simulated financial transactions using a Python script and inserts them into a PostgreSQL database. It is particularly useful for setting up a test environment for CDC with Debezium. The script uses the faker library to create realistic yet fictitious transaction data.

## System Architecture
![System Architecture](image/architecture.png)

## Prerequisites
Before running this script, make sure you have the following installed:
- Python 3.9+
- The `psycopg2` library for Python
- The `faker` library for Python
- A locally running or remotely accessible PostgreSQL server
- Docker and Docker Compose

## Installation
### Install Required Python Libraries
You can install the required libraries using pip:

```
pip install -r requirements.txt
```
### Docker Services
The Docker Compose file included in this repository sets up the following services:

#### Zookeeper: 
A centralized service for maintaining configuration information, naming, providing distributed synchronization, and providing group services.
#### Kafka Broker: 
A distributed streaming platform used for handling real-time data feeds.
Confluent Control Center: A web-based tool for managing and monitoring Apache Kafka.
#### Debezium: 
An open-source distributed platform for change data capture.
#### Debezium UI: 
A user interface for managing and monitoring Debezium connectors.
#### Postgres: 
An open-source relational database.
## Getting Started
Clone the Repository: If this Docker Compose file is not already on your local system, clone the repository to your machine.
Navigate to the Directory: Open a terminal and navigate to the directory containing the Docker Compose file.
Run Docker Compose: Execute the following command to start all services defined in the Docker Compose file:
bash
```
docker-compose up -d
```

This command will download the necessary Docker images, create containers, and start the services in detached mode.

Verify the Services: Check if all the services are up and running:

```
docker-compose ps
```
You should see all services listed as 'running'.

### Accessing the Services:
   - Kafka Control Center is accessible at `http://localhost:9021`.
   - Debezium UI is accessible at `http://localhost:8080`.
   - Postgres is accessible on the default port `5432`.

### Shutting Down
To stop and remove the containers, networks, and volumes, run:


```
docker-compose down
```
## Customization
You can modify the Docker Compose file to suit your needs. For example, you might want to persist data in Postgres by adding a volume for the Postgres service.

⚠️ Note This setup is intended for development and testing purposes. For production environments, consider additional factors like security, scalability, and data persistence.

## References
- [Debezium Documentation](https://debezium.io/documentation/reference/stable/index.html)
- [Kafka Documentation](https://kafka.apache.org/documentation/)
- [Python Faker](https://faker.readthedocs.io/en/master/)
