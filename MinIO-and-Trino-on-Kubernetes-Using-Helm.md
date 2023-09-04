## Setting up Minio and Trino on Kubernetes

## Table of Contents

- [Setting up Minio and Trino on Kubernetes](#setting-up-minio-and-trino-on-kubernetes)
  - [Prerequisites](#prerequisites)
  - [Initial Setup](#initial-setup)
  - [Components Overview](#components-overview)
    - [Minio](#minio)
    - [Hive Metastore](#hive-metastore)
    - [PostgreSQL for Hive Metastore](#postgresql-for-hive-metastore)
    - [Redis](#redis)
    - [Trino](#trino)
  - [Step-by-Step Guide](#step-by-step-guide)
    - [Create the Kubernetes Namespace](#create-the-kubernetes-namespace)
    - [Create a Secret for Redis Table Definition](#create-a-secret-for-redis-table-definition)
    - [Add Helm Repositories](#add-helm-repositories)
    - [Deploy Minio](#deploy-minio)
    - [Set Up Hive Metastore with PostgreSQL](#set-up-hive-metastore-with-postgresql)
    - [Deploy Redis](#deploy-redis)
    - [Deploy Trino](#deploy-trino)
    - [Verify Your Deployments](#verify-your-deployments)
  - [Testing the Connection Between Minio and Trino](#testing-the-connection-between-minio-and-trino)
  - [Common Issues](#common-issues)


In this tutorial, we'll deploy a cohesive system that allow distributed SQL querying across large datasets store in Minio, with Trino leveraging metadata from Hive Metastore and table schemas from Redis.

### Prerequisites:
- `kubectl`: Kubernetes command-line tool.
- `helm`: Helm package manager for Kubernetes.

### Initial setup
```bash
git clone https://github.com/r-scheele/trino-on-kubernetes.git
cd trino-on-kubernetes
```

if you don't want to go through or understand a long set of instructions, simply run:
```bash
bash scripts/up.sh
```

Here's the content of `up.sh`

```bash
set -euo pipefail

BASE_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
REPO_DIR="${BASE_DIR}/.."
(
cd ${REPO_DIR}
kubectl create namespace trino --dry-run=client -o yaml | kubectl apply -f -
kubectl create secret generic redis-table-definition --from-file=redis/test.json -n trino || true

# Adding Helm repos and ignoring errors if the repo already exists
helm repo add bitnami https://charts.bitnami.com/bitnami || true
helm repo add trino https://trinodb.github.io/charts/ || true


helm upgrade --install my-minio bitnami/minio -n trino -f minio/values.yaml
helm upgrade --install hive-metastore-postgresql bitnami/postgresql -n trino -f hive-metastore-postgresql/values.yaml
helm upgrade --install my-hive-metastore -n trino -f hive-metastore/values.yaml ./charts/hive-metastore
helm upgrade --install my-redis bitnami/redis -n trino -f redis/values.yaml
helm upgrade --install my-trino trino/trino --version 0.7.0 --namespace trino -f trino/values.yaml
)

```

### Components Overview:

1. **Minio**: 
   
   - **Purpose**: Minio is an open-source, high-performance object storage service. It is designed to be compatible with Amazon's S3 storage service. Minio can be used to store large datasets, like the ones typically analyzed by Trino.

2. **Hive Metastore**:

   - **Purpose**: Hive Metastore is a service that stores metadata for Hive tables (like table schema). Trino can use Hive Metastore to determine the schema of tables when querying datasets.

3. **PostgreSQL for Hive Metastore**:

   - **Purpose**: This is the database backend for the Hive Metastore. It's where the metadata is actually stored.

4. **Redis**:

   - **Purpose**: In this setup, Redis for storing table schemas for Trino.  

5. **Trino**:

   - **Purpose**: Trino (formerly known as Presto) is a high-performance, distributed SQL query engine. It allows querying data across various data sources like SQL databases, NoSQL databases, and even object storage like Minio.

### Step-by-Step Guide:

1. **Create the Kubernetes Namespace**:
   ```bash
   kubectl create namespace trino --dry-run=client -o yaml | kubectl apply -f -
   ```
2. **Create a Secret for Redis Table Definition**:
   Store table schemas for Trino:
   ```bash
   kubectl create secret generic redis-table-definition --from-file=redis/test.json -n trino || true
   ```
3. **Add helm repositories**:
   ```bash
   helm repo add bitnami https://charts.bitnami.com/bitnami || true
   helm repo add trino https://trinodb.github.io/charts/ || true
   ```
4. **Deploy Minio**:
   Store large datasets for querying with Trino:
   ```bash
   helm upgrade --install my-minio bitnami/minio -n trino -f minio/values.yaml
   ```
5. **Set Up Hive Metastore with PostgreSQL**:
   Store metadata for Hive tables, which Trino uses to determine table schema:
   ```bash
   helm upgrade --install hive-metastore-postgresql bitnami/postgresql -n trino -f hive-metastore-postgresql/values.yaml
   ```
   Deploy Hive Metastore:
   ```bash
   helm upgrade --install my-hive-metastore -n trino -f hive-metastore/values.yaml ./charts/hive-metastore
   ```
6. **Deploy Redis**:
   Redis will store table schemas for Trino in this setup:
   ```bash
   helm upgrade --install my-redis bitnami/redis -n trino -f redis/values.yaml
   ```
7. **Deploy Trino**:
   Deploy the distributed SQL query engine:
   ```bash
   helm upgrade --install my-trino trino/trino --version 0.7.0 --namespace trino -f trino/values.yaml
   ```
8. **Verify Your Deployments**:
   ```bash
   kubectl get pods -n trino
   ```
Ensure to review and adjust configurations as needed, especially from a security standpoint.


### Testing the connection between Minio and Trino

Let's run the trino shell
```bash
kubectl exec -it deploy/my-trino-coordinator -n trino -- trino
```

```bash
SHOW CATALOGS;
```

```bash
SHOW SCHEMAS IN minio;
```

```bash
       Schema
--------------------
 default
 information_schema
```

```bash
CREATE SCHEMA minio.tiny
WITH (location = 's3a://tiny/');
```

```bash
CREATE TABLE minio.tiny.customer
WITH (
    format = 'ORC',
    external_location = 's3a://tiny/customer/'
) 
AS SELECT * FROM tpch.tiny.customer;
```

```bash
SELECT * FROM minio.tiny.customer LIMIT 50;
```

```bash
SHOW SCHEMAS IN minio;
```

```bash
       Schema
--------------------
 default
 information_schema
 tiny
(3 rows)
```

Run the following command to bring down the pods:
```bash
bash scripts/down.sh
```
Here's the content of `down.sh`

```bash
#!/bin/sh
# This file is autogenerated - DO NOT EDIT!

set -euo pipefail

BASE_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
REPO_DIR="${BASE_DIR}/.."
(
cd ${REPO_DIR}
helm uninstall my-trino -n trino
helm uninstall my-redis -n trino
helm uninstall my-hive-metastore -n trino
helm uninstall hive-metastore-postgresql -n trino
helm uninstall my-minio -n trino
kubectl delete pod my-hive-metastore-0 -n trino
kubectl delete pvc --all -n trino
kubectl delete namespace trino
)

```

### Common Issues
1. Pod Failures: If any pods are in a failing state after deployment, check their logs using `kubectl logs <POD_NAME> -n trino`.

2. Helm Issues: Ensure that you have the correct versions of `Helm` and `kubectl` and that the helm repositories are accessible and not deprecated.

3. Configuration Changes: If you encounter issues related to configurations, especially for security, review the respective `values.yaml` files for each component.
